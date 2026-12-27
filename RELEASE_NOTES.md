## IOSLocation v1.1.0

纯 iPhone 本地 GPS 模拟定位 App（支持 **iOS 17.4 – iOS 27+**，免越狱，完成一次性配对后无需连接电脑）。

### 本版本亮点
- **内置回环 VPN（`PlugIns/LoopbackTunnel.appex`）**：使用付费开发者账号 / 带 `NetworkExtension` 权限的付费 P12 证书 / TrollStore 签名安装时，App 内部自带 0% 外网流量的 `10.7.0.1` 回环隧道，开启模拟定位或点「一键体检」时自动拉起，**无需额外安装 LocalDevVPN**。
- **自动识别签名权限 + 外部回环提醒**：若当前签名不支持 `packet-tunnel-provider` 权限（例如免费 Apple ID 7 天自签），App 会自动检测并在启动前弹窗提醒开启外部回环软件（支持一键跳转 **LocalDevVPN / StosVPN**，并附带 **Surge / Stash** 10.7.0.1 回环规则指引）。
- **iOS 26/27+ 全面适配**：集成 RPPairing (`49152`) 与传统 Lockdown (`62078`) 双协议自动切换、iOS 27 `UIScene` 生命周期、剪贴板导入配对文件及一键体检向导。
- **双安装包发布**：同时提供内置 VPN 完整版与不含扩展的精简版（兼容拒签 `.appex` 或限制 3 个 App ID 的免费自签工具）。

### 安装包说明

| 文件 | 大小 | 适用场景 | SHA-256 |
| --- | --- | --- | --- |
| `IOSLocation-v1.1.0-unsigned.ipa` | 2.7M (2794044 bytes) | **推荐**：内置 `LoopbackTunnel.appex`，支持权限自动识别与外部回环提醒 | `6a4d2565ba3f4b9fc47a279d826bedc8a71aba2153bf53ca75b4d5ecd5353aa6` |
| `IOSLocation-v1.1.0-lite-unsigned.ipa` | 2.7M (2786943 bytes) | **轻量无扩展版**：适合免费 Apple ID 工具拒签 `.appex` 或节省 App ID 名额时使用 | `a08fdbf214d1e3540aadae2412ef6031f72e0e99044ae5d1cf68f6b4f3ddf7a7` |

### 构建信息
- 源码仓库：`https://github.com/lwllvyb/ioslocation` (`fd0f52cdd4472832c09d437f1a5a123e213aff1f`)
- 最低系统版本：`iOS 17.4+`（自动适配 iOS 17.4–26.3 Personalized DDI 与 iOS 26.4+/27+ Cryptex DDI）
- 构建工具链：`simbox` (`x86sim` no-Xcode + Apple IPSW sysroot + `ld64.lld`)

### 快速使用
1. iPhone 打开 **设置 → 隐私与安全性 → 开发者模式** 并重启。
2. 下载 `IOSLocation-v1.1.0-unsigned.ipa` 签名安装（如免费自签工具拒签扩展，改用 `IOSLocation-v1.1.0-lite-unsigned.ipa`）。
3. 电脑插线信任一次，用 `idevice_pair` / `JitterbugPair` 生成配对文件并在 App 右上角「配置」导入。
4. 点击「开始模拟定位」：若证书支持内置 VPN 会自动拉起；若不支持会自动提醒开启 **LocalDevVPN / StosVPN** 或 **Surge / Stash** 的 `10.7.0.1` 回环。
