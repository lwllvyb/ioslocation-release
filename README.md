# ioslocation-release

**[IOSLocation](https://github.com/lwllvyb/ioslocation)** 纯 iPhone 本地 GPS 模拟定位 App 的预编译 IPA 发布仓库（基于 [Simbox](https://github.com/anshpay/simbox) + `x86sim` no-Xcode 工具链在 Linux 交叉编译生成）。

## 最新版本：`v1.0.0`

- **直链下载 IPA**：https://github.com/lwllvyb/ioslocation-release/raw/main/IOSLocation-v1.0.0-unsigned.ipa
- **SHA-256 校验文件**：https://github.com/lwllvyb/ioslocation-release/raw/main/SHA256SUMS.txt

| 项目 | 详情 |
| --- | --- |
| IPA 文件 | `IOSLocation-v1.0.0-unsigned.ipa`（2.5 MB，2,555,224 bytes，未签名 `arm64`） |
| 源码仓库 & Commit | `https://github.com/lwllvyb/ioslocation` (`36f0dccfd8c6933a82e44614d5d8c1068b7a128a`) |
| 最低系统版本 | `iOS 17.4+`（已支持至 `iOS 27+`） |
| 底层引擎 | `jkcoxson/idevice` v0.1.68 (`CoreDeviceProxy` + 用户态 TCP + `RSD` + `DVT LocationSimulation`) |
| DDI 自动挂载 | iOS 17.4–26.3 (`Personalized`) + iOS 26.4+/27+ (`Cryptex`) |
| 构建工具链 | `simbox 0.5.0` (`x86sim 0.18.0` no-Xcode + Apple iOS 27.3.1 IPSW sysroot + `ld64.lld`) |
| SHA-256 | `bf112f4ac84985941030163f31a3f17b5876ce3ad7b885f53c8962a2c8327829` |

## 安装与使用（4 步）

1. **开启开发者模式**：iPhone 进入 `设置 → 隐私与安全性 → 开发者模式` 并重启。
2. **侧载安装 IPA**：下载 `IOSLocation-v1.0.0-unsigned.ipa`，使用 **SideStore / AltStore / Sideloadly / 开发者证书 / TrollStore** 签名安装。
3. **导入配对文件（仅首次）**：电脑插线信任后，用 [JitterbugPair](https://github.com/osy/Jitterbug/releases) 或 `pymobiledevice3 lockdown pair` 生成 `pairingFile.plist`，在 App 右上角「配置」→「导入配对文件」导入。
4. **开启 `10.7.0.1` 本地回环隧道**：打开 **LocalDevVPN** / **StosVPN**（或在 App「配置」中导出零外网流量 WireGuard 回环配置），返回地图选点即可一键模拟定位、摇杆漫游或路线回放。
