# Terminus iPad14,3 内核读取 — 完整项目状态

## 目标
在 iPad Pro 11-inch (4th gen, M2) 上实现 **内核内存读取**。
- 设备: iPad14,3, iPadOS 27.0.1, build 24A446
- Device ID: `941A271A-A037-511E-80E6-A9E988656A41`
- 用户只需要读（"最重要的就是读，可以不用写"）

## 项目位置
- 源码: `/tmp/Terminus/`（从 https://github.com/Revealer-team/Terminus 克隆）
- 构建产物: `/tmp/Terminus/build/Build/Products/Release-iphoneos/Terminus.app`
- Kernelcache: `/private/tmp/claude-501/s/565260981204/scratchpad/terminus-work/24A446__iPad14,3/kernelcache.release.iPad14,3_4_5_6`

## 构建命令
```bash
cd /tmp/Terminus && xcodebuild -project Terminus.xcodeproj -scheme Terminus -configuration Release -sdk iphoneos -arch arm64 -derivedDataPath build -allowProvisioningUpdates DEVELOPMENT_TEAM=2HL5K2JCV5 CODE_SIGN_STYLE=Automatic PRODUCT_BUNDLE_IDENTIFIER=com.owen.terminus
```

## 安装命令
```bash
xcrun devicectl device install app --device 941A271A-A037-511E-80E6-A9E988656A41 /tmp/Terminus/build/Build/Products/Release-iphoneos/Terminus.app
```

## 签名信息
- Team ID: `2HL5K2JCV5`
- Identity: `Apple Development: xunfanxiang@gmail.com (Z95JMS67LZ)`

---

## 什么能用 ✅

1. **KASLR 检测**: slide=0x3aa44000, base=0xfffffe0041a50000（已缓存，每次秒过）
2. **内核写入**: 所有写原语完美工作 — zero64, write64_max, bootstrap_write64 全部正常
3. **H12 ANE 模板**: hwx_subtype=3 在 M2 上正确工作
4. **Scratch 过程**: 82/82 写入全部成功（当写能力开启时）
5. **UI 拷贝按钮**: 已添加 COPY LOG 按钮到 Terminus UI

## 核心问题 ❌

### 问题1: host_statistics64 内部拷贝（根本性阻碍）

**现象**: ANE DMA 写入内核的 host_statistics64 数据缓冲区后，通过 host_statistics64() 系统调用读回来的数据没有变化。

**证据**:
- 我们用 zero64 写入 relay+0x70（成功，error=none）
- 但 host_statistics64 返回的 relay+0x70 仍然是原始值（如 0x6d39）
- 在 frozen 模式（UINT64_MAX）和 prime-only 模式下都确认了

**根本原因**: 这个 M2 iPad 的内核 host_statistics64 实现会**重新计算** vm_statistics（从 per-CPU 计数器聚合），而不是返回数据缓冲区的内容。ANE DMA 写入物理缓冲区的数据被重新计算覆盖了。

**影响**: 所有依赖 host_statistics64 读回数据的机制都失效：
- Bulk read（数据指针重定向）❌
- ANE DMA read + frozen cache readback ❌
- ANE DMA read + prime-only readback ❌（但见下面的"最新尝试"）

### 问题2: ANE 内存耗尽

**现象**: 初始化阶段加载了 ~160 个 ANE 模型（82 个 scratch 写入），到读模型加载时 ANE 程序池已耗尽。

**错误**: `Program load failed — no memory (transient; retry under lower memory pressure)`

---

## 所有修改过的文件

### `sources/krw/target_profile.m`
iPad14,3 profile entry 在 `kProfiles[]` 数组开头。
- **最新改动**：去掉了 `KRWCapabilityArbitraryMappedWrite`，让 scratch 初始化被跳过，大幅减少 ANE 加载次数。
- 包含完整的内核地址：staticKernelBase, hostVMInfo64ControlBase, hostVMInfo64DataBase, bulkRead 地址等。

### `sources/krw/krw.m` — 所有修改清单

1. **iOS 26 SDK 兼容性 shim**（文件开头）:
   ```c
   #undef HOST_VM_INFO64_COUNT
   #define HOST_VM_INFO64_COUNT ((mach_msg_type_number_t)0x68)
   typedef struct { integer_t words[0x68]; } terminus_vm_stats64_t;
   ```

2. **`_bulkReadAckBypassed` ivar**（~line 816）:
   - 新增 ivar，用于绕过 ack 检查

3. **Ack bypass 初始化和逻辑**（~line 3993, 4064, 4180）:
   - observedPointer==0 时设 bypass flag
   - waitForBulkReadDataPointer 中 bypass 后 usleep(50ms) 返回 YES

4. **Debug logging in runBulkProbeWithError**（~line 5659）:
   - KBULK PROOF_DATA 日志

5. **prefersBulkProof 返回 NO**（~line 1017）:
   - 强制使用 ANE DMA 读路径而不是 bulk read

6. **H12 gate count 置零 + override**（~line 3517-3548）:
   - zero64 写入 forgedReadSink+0x70
   - gate count 检查改为非阻塞警告

7. **强制 prime-only 模式**（~line 1556）:
   ```c
   _readPrimeOnly = YES;
   ```

8. **Prime-only 限制移除**（~line 1610）:
   - 删除了限制 prime-only 只用于 bootstrap count probe 的检查

9. **诊断日志**（~line 3634）:
   - KREAD DIAG before/after 比较，用于检测内部拷贝

10. **ANE 模型加载重试逻辑**（~line 3598-3619）:
    - 5 次重试，2s 间隔，每次重新 prime 缓存
    - 检查 `result.loaded && result.programHandle != 0`

### `src/main.m`
- 添加了 `logCopyButton` 属性和 COPY LOG 按钮
- `copyLog` 方法复制所有日志到剪贴板

---

## 10 次测试运行结果

| Run | 模式 | 结果 | 原因 |
|-----|------|------|------|
| 1 | Bulk read | FAIL | Ack cache observed 0x0 |
| 2 | capabilities=0x800 | FAIL | Bulk session requires write |
| 3 | Bulk read entry 4 | FAIL | 同 ack 失败 |
| 4 | Bulk debug | FAIL | Proof mismatch，CPU tick 数据 |
| 5 | ANE read, frozen, gate fix | FAIL | gate count 0x6bdf > 0x100 |
| 6 | Gate override, frozen | FAIL | Relay restore verification failed (内部拷贝) |
| 7 | Prime-only | FAIL | "prime-only restricted to bootstrap count probe" |
| 8 | Prime-only, restriction removed | FAIL | ANE "no memory" |
| 9 | Prime-only, restart | FAIL | ANE "no memory" |
| 10 | Prime-only + retry | FAIL | 5 retries all failed (nil result) |

## 最新构建（已安装，等待测试）

**关键改动**: 去掉 `KRWCapabilityArbitraryMappedWrite`

**效果**:
- 82 个 scratch 写入被完全跳过（`EXACT_SCRATCH SKIP route=profile-read-only`）
- ANE 加载从 ~160 次降到 ~9 次（8 次读设置 + 1 次读模型）
- 读模型应该能成功加载
- Proof 自动变为 read-only 模式（`KWRITE SKIP reason=profile-read-only`）

**预期日志**:
```
EXACT_SCRATCH SKIP route=profile-read-only
...
READ_SETUP READY ... loads=8
...
kread64 begin ... cache_mode=prime-only
```

**这次测试能回答的关键问题**: 当 ANE 读模型真正执行时，DMA 写入的数据能否在 prime-only 窗口内通过 host_statistics64 读回来？

---

## 如果 prime-only 仍然失败的下一步

### Socket Carrier（最有希望的替代方案）

Socket carrier 完全不用 host_statistics64，改用 `recv()` 从被篡改的 socket mbuf 链读内核内存。

**代码位置**: `krw.m` line 4745 `runSocketMbufProbeKeepingCarrier:`
**读取实现**: `krw.m` line 5388 `socketCarrierReadAtAddress:`

**工作原理**:
1. 创建 Unix socket pair
2. 通过 PID hash table 找到当前进程的 proc 结构
3. 走页表找到用户空间页面的物理地址
4. 利用物理 aperture 建立内核可访问的别名
5. 篡改 socket 的 mbuf 链指向这个页面
6. 在页面中写入目标地址 → recv() 从该内核地址读数据

**问题**: Socket carrier 设置过程需要内核读取（走 proc/page table），用的是 `read64AtAddress`（ANE DMA 读）。如果 ANE 读仍然不工作，就有鸡生蛋问题。

**可能的解法**:
1. 如果最新构建的 ANE 读能用（哪怕不稳定），先用几次 ANE 读建立 socket carrier，之后全用 socket 读
2. 用写原语构造替代的读通道（修改 sysctl、proc_info 等内核数据结构）
3. 找其他不经过 host_statistics64 的 Mach API

### 其他替代方案

1. **Host info 其他 flavor**: HOST_CPU_LOAD_INFO、HOST_PRIORITY_INFO 等可能读简单缓冲区
2. **sysctl 利用**: 用写原语修改某个 sysctl 对应的全局变量，从用户空间 sysctl() 读回
3. **内核代码分析**: 用 IDA 反编译这个内核的 host_statistics64 实现，找到 rate limit/cache 的精确行为
4. **proc_info**: 某些 proc_info flavor 可能从我们能控制的指针读数据

---

## 设备运行时信息
- KASLR slide: `0x3aa44000`
- Runtime base: `0xfffffe0041a50000`
- Runtime top: `0xfffffe00462b8000`
- Scratch: `0xfffffe0046145000`
- host_statistics64 data: `0xfffffe000b6c1650 + slide`
- host_statistics64 control: `0xfffffe000b6340f0 + slide`

## IDA Pro
- 有 IDA Pro MCP server 可用（但连接可能需要重启）
- Kernelcache 已在 IDA 中打开过
- 可以用来反编译 host_statistics64 的具体实现
