# Terminus iPad Pro M2 适配

## 设备信息
- iPad Pro 11-inch 4th gen (iPad14,3, M2)
- iPadOS 27.0.1 (build 24A446)

## 问题
Terminus 原版用 `host_statistics64` 做内核读取，但 M2 内核每次调用都从 per-CPU 计数器重新计算 vm_statistics，覆盖了 ANE DMA 写入的数据，导致读取完全失效。

## 解决方案：sysctl oid_arg1 重定向
绕过 `host_statistics64`，改用 `kern.ngroups` sysctl 的 `oid_arg1` 字段做读原语：

1. ANE DMA 写目标内核地址到 `oid_arg1`（`__DATA_CONST` 段，CPU 只读但 DMA 绕过 MMU）
2. 调用 `sysctlbyname("kern.ngroups")` → `sysctl_handle_int` 解引用 `*(int*)arg1` 返回 4 字节
3. 恢复 `oid_arg1` 为 NULL
4. 两次 4 字节读拼成 8 字节读

### 关键地址（静态，未加 KASLR slide）
- kern.ngroups sysctl OID: `0xfffffe0007e38e28`
- oid_arg1 字段: `0xfffffe0007e38e40`（OID + 0x18）
- sysctl_handle_int handler: `0xfffffe000b02e204`

## 修改的文件

### target_profile.h
- 在 `KRWTargetProfile` 结构体末尾添加 `uint64_t sysctlOidArg1Base` 字段

### target_profile.m
- iPad14,3-24A446 profile 中设置 `.sysctlOidArg1Base = 0xfffffe0007e38e40ULL`

### krw.m
- 添加 `_useSysctlRead` ivar
- 添加 `sysctlRead32AtAddress:value:error:` 方法（单次 4 字节读）
- 添加 `sysctlRead64AtAddress:value:error:` 方法（组合 8 字节读）
- 在 `bootstrapRead64AtAddress:` 开头拦截，当 `_useSysctlRead` 为 YES 时走 sysctl 路径
- 初始化时根据 `_profile->sysctlOidArg1Base != 0` 自动启用

## 构建命令
```bash
cd /tmp/Terminus && xcodebuild -project Terminus.xcodeproj -scheme Terminus \
  -configuration Release -sdk iphoneos -arch arm64 -derivedDataPath build \
  -allowProvisioningUpdates DEVELOPMENT_TEAM=2HL5K2JCV5 \
  CODE_SIGN_STYLE=Automatic PRODUCT_BUNDLE_IDENTIFIER=com.owen.terminus
```

## 测试结果
- 写: 82/82 PASS
- 读: SYSCTL_KREAD64 PASS (~145ms/8字节)
- Proof: KRW PROOF PASS mode=read-only total_ms=305
- capabilities: 0xbbf（含 ArbitraryMappedRead）

完成日期: 2026-12-26
