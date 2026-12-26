## IOSLocation v1.0.0

纯 iPhone 本地 GPS 模拟定位 App（支持 **iOS 17.4 – iOS 27+**，免越狱，完成一次性配对后无需连接电脑）。

### 核心特性
- 基于 `jkcoxson/idevice` v0.1.68（`CoreDeviceProxy` + 用户态 TCP/IP 协议栈 + `RSD` + `DVT LocationSimulation`）
- 自动挂载开发者镜像（DDI）：支持 **iOS 17.4–26.3 (`Personalized`)** 与 **iOS 26.4+ / iOS 27+ (`Cryptex`)**
- 三种模式：**定点模拟**（选点 / 地名搜索 / 经纬度输入 / 城市预设与收藏）、**虚拟摇杆漫游**、**多点路线回放**
- 内置中国大陆 **GCJ-02 ↔ WGS-84** 精准迭代纠偏开关
- 后台低功耗定位 + `.mixWithOthers` 静音音频会话 + Heartbeat 保活 + 断线自动重连
- 内置 `10.7.0.1:62078` 连通性探测、一键导出零外网流量 WireGuard 回环配置与实时引擎日志

### 构建信息
- 源码仓库：`https://github.com/lwllvyb/ioslocation` (`36f0dccfd8c6933a82e44614d5d8c1068b7a128a`)
- 编译工具链：`simbox 0.5.0` (`x86sim 0.18.0` no-Xcode 模式 + Apple iOS 27.3.1 IPSW sysroot + `ld64.lld`)
- 架构与系统要求：`arm64`，`MinOS: 17.4`
- `IOSLocation-v1.0.0-unsigned.ipa` SHA-256：`bf112f4ac84985941030163f31a3f17b5876ce3ad7b885f53c8962a2c8327829`

### 安装使用（4 步）
1. iPhone 打开 **设置 → 隐私与安全性 → 开发者模式** 并重启。
2. 下载本 Release 中的 `IOSLocation-v1.0.0-unsigned.ipa`，使用 **SideStore / AltStore / Sideloadly / 开发者证书 / TrollStore** 签名安装。
3. 电脑插线信任一次，用 [JitterbugPair](https://github.com/osy/Jitterbug/releases) 或 `pymobiledevice3 lockdown pair` 生成 `pairingFile.plist`，在 App 右上角「配置」导入。
4. 开启 **LocalDevVPN / StosVPN**（或在 App「配置」中导出 WireGuard 回环配置并开启，仅回环 `10.7.0.1`，不走外网流量），即可在地图选点开始模拟定位。
