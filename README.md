<p align="center">
  <img src="assets/happyvpn.png" width="88" height="88" alt="HappyVPN 应用图标">
</p>

<h1 align="center">HappyVPN</h1>

<p align="center">鸿蒙原生 VPN 与代理客户端。导入已有订阅，比较节点延迟，决定哪些连接直连、哪些走代理。</p>

<p align="center">
  <strong><a href="https://fanxu1218.github.io/appShow/apps/happyvpn/#beta">申请加入内测</a></strong> ·
  <a href="https://fanxu1218.github.io/appShow/apps/happyvpn/#protocols">查看 31 种协议与连接类型</a> ·
  <a href="https://github.com/fanxu1218/HappVpnOpen/issues">问题反馈</a>
</p>

## 界面预览

| 首页 · 连接与节点 | 导入 · 订阅与文件 | 设置 · 网络与规则 |
| :---: | :---: | :---: |
| [![HappyVPN 首页，显示连接开关、上下行速率、节点与策略组](assets/screenshots/home.jpg)](assets/screenshots/home.jpg) | [![导入页，可扫码、粘贴订阅链接或选择本地配置文件](assets/screenshots/import.jpg)](assets/screenshots/import.jpg) | [![设置页，可调整路由与运行模式、分流规则和应用访问策略](assets/screenshots/settings.jpg)](assets/screenshots/settings.jpg) |

## 主要功能

- **导入已有配置。** 支持 Clash / Mihomo YAML、sing-box JSON、Surge / Shadowrocket 配置和节点链接。可以扫码、粘贴或打开本地文件，也可以保存订阅地址，按设定周期自动更新。
- **选择节点。** 通过延迟测试比较节点，在策略组中切换出口。首页可以直接查看连接状态和实时上下行速率。
- **按规则分流。** 支持规则、全局和直连模式。可以按域名指定出口，也可以选择哪些应用使用 VPN。在数据页查看活动连接和流量统计，核对实际走向。
- **连接不同类型的网络。** 除了 Shadowsocks、VLESS、Trojan 和 Hysteria 2 等代理协议，还可以导入 OpenVPN 配置，或使用 WireGuard 和 Tailscale 接入自己的网络。

## 如何体验

HappyVPN 目前开放内测。通过官网发送申请，附上设备型号和 HarmonyOS 版本。收到资格确认后，用申请时填写的华为帐号打开页面上的应用市场邀请即可加入。[前往内测申请页](https://fanxu1218.github.io/appShow/apps/happyvpn/#beta)

首次使用时，在首页点「导入」，添加自己的订阅或配置文件。启用配置后，返回首页选择节点并打开连接开关。

HappyVPN 是闭源软件，本仓库用于产品介绍和使用反馈。反馈连接问题时，请附上设备型号、系统版本和复现步骤，并隐去订阅地址与凭据。[提交反馈](https://github.com/fanxu1218/HappVpnOpen/issues) · [隐私政策](https://agreement-drcn.hispace.dbankcloud.cn/index.html?lang=zh&agreementId=2092769435386434816)
