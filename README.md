<p align="center">
  <img src="assets/happyvpn.png" width="88" height="88" alt="HappyVPN 应用图标">
</p>

<h1 align="center">HappyVPN</h1>

<p align="center">鸿蒙原生 VPN 与代理客户端。导入已有订阅，比较节点延迟，决定哪些连接直连、哪些走代理。</p>

<p align="center">
  <strong><a href="https://appgallery.huawei.com/app/detail?id=com.taoying.happyrocket">华为应用市场免费下载</a></strong> ·
  <a href="https://fanxu1218.github.io/appShow/apps/happyvpn/">中文官网</a> ·
  <a href="https://fanxu1218.github.io/appShow/apps/happyvpn/en/">English website</a>
</p>

<p align="center">
  <a href="https://t.me/HappyVPN_HarmonyOS">Telegram 官方频道</a> ·
  <a href="https://t.me/+H_LrZd5-z5RkZDQ9">Telegram 交流群</a> ·
  <a href="https://github.com/fanxu1218/HappVpnOpen/issues">问题反馈</a>
</p>

## 下载与使用

HappyVPN 正式版已在华为应用市场上架，**目前仅在中国大陆以外的地区提供下载**。请自备订阅、节点或服务器配置，HappyVPN 不提供节点服务。

1. 在兼容的鸿蒙设备上打开华为应用市场，搜索 **HappyVPN** 并安装。也可以用鸿蒙设备扫描[官网的下载二维码](https://fanxu1218.github.io/appShow/apps/happyvpn/#download)。
2. 在首页点「导入订阅或配置文件」，扫码、粘贴订阅链接或打开本地配置文件。
3. 选好节点，打开连接开关。首次连接时按系统提示授权 VPN。

### 鸿蒙 PC / 2in1

**[下载 ARM64 安装包（.app，56.17 MiB）](https://raw.githubusercontent.com/fanxu1218/HappVpnOpen/main/HappyVPN-PC-arm64.app)** · 2.1.0（1000310） · [SHA-256 校验值](SHA256SUMS.txt)

适用于支持 Developer ID 本地安装的 ARM64 鸿蒙电脑。下载后双击 `HappyVPN-PC-arm64.app`，按系统提示安装，无需解压或自行签名。

需要 x86_64 支持时，请下载 [双架构安装版（ZIP）](https://github.com/fanxu1218/HappVpnOpen/releases/latest)，解压后双击 `.app`。两种安装包均使用同一 Developer ID 签名，支持应用内更新。

如需自行签名，按设备架构下载 **2.1.0（1000310）未签名 HAP**，签名前请核对 [SHA-256 校验值](SHA256SUMS.txt)。

| 设备架构 | 自签包 |
| --- | --- |
| ARM64 | [HappyVPN-PC-arm64-v8a-unsigned.hap](https://raw.githubusercontent.com/fanxu1218/HappVpnOpen/main/HappyVPN-PC-arm64-v8a-unsigned.hap) |
| x86_64 | [HappyVPN-PC-x86_64-unsigned.hap](https://raw.githubusercontent.com/fanxu1218/HappVpnOpen/main/HappyVPN-PC-x86_64-unsigned.hap) |

自签时请保留包名 `com.taoying.happyrocket`，使用适用于该包名和目标设备的证书及 Profile。自签版需手动更新，请沿用原签名。不同签名通常无法覆盖安装，切换版本前请先备份配置。

## 界面预览

| 首页 · 连接与节点 | 导入 · 订阅与文件 | 设置 · 网络与规则 |
| :---: | :---: | :---: |
| [![HappyVPN 首页，显示连接开关、上下行速率、节点与策略组](assets/screenshots/home.jpg)](assets/screenshots/home.jpg) | [![导入页，可扫码、粘贴订阅链接或选择本地配置文件](assets/screenshots/import.jpg)](assets/screenshots/import.jpg) | [![设置页，可调整路由与运行模式、分流规则和应用访问策略](assets/screenshots/settings.jpg)](assets/screenshots/settings.jpg) |

## 主要功能

- **导入已有配置。** 支持 Clash / Mihomo YAML、sing-box JSON、Surge / Shadowrocket 配置和节点链接。可以扫码、粘贴或打开本地文件，也可以保存订阅地址，按设定周期自动更新。
- **选择节点。** 通过延迟测试比较节点，在策略组中切换出口。首页可以直接查看连接状态和实时上下行速率。
- **按规则分流。** 支持规则、全局和直连模式。可以按域名指定出口，也可以选择哪些应用使用 VPN。在数据页查看活动连接和流量统计，核对实际走向。
- **连接不同类型的网络。** 除了 Shadowsocks、VLESS、Trojan 和 Hysteria 2 等代理协议，还可以导入 OpenVPN 配置，或使用 WireGuard 和 Tailscale 接入自己的网络。

[查看全部 31 种协议与连接类型](https://fanxu1218.github.io/appShow/apps/happyvpn/#protocols)

## 社区与反馈

- [Telegram 官方频道](https://t.me/HappyVPN_HarmonyOS) · 获取版本更新、公告和使用教程。
- [Telegram 交流群](https://t.me/+H_LrZd5-z5RkZDQ9) · 交流使用经验、提问和分享建议。
- [GitHub Issues](https://github.com/fanxu1218/HappVpnOpen/issues) · 报告问题时，请附上设备型号、HarmonyOS 版本、HappyVPN 版本和复现步骤。请勿公开订阅链接、账号密码、私钥或未脱敏的日志。

HappyVPN 是闭源软件，本仓库提供产品介绍、鸿蒙 PC 安装包下载和使用反馈入口。[隐私政策](https://agreement-drcn.hispace.dbankcloud.cn/index.html?lang=zh&agreementId=2092769435386434816) · [第三方开源声明](https://fanxu1218.github.io/appShow/apps/happyvpn/open-source/)
