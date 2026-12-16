# MeduzaVPN · 中文

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/cn.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [如何为办公系统保留一个专用 IP？](https://www.meduzavpn.com/cn/personal#work-ip)

使用 MeduzaVPN PERSONAL 时，管理员可以将托管 VPN 服务器的专用公网 IP 加入白名单。您无需自行维护 Linux。请先确认工作流量实际使用的出口 IP。将服务器迁移到其他国家后，IP 会改变，需要更新白名单。

## [如何让两个网站同时看到不同国家的 IP？](https://www.meduzavpn.com/cn/split-tunneling#two-countries)

在 MeduzaVPN ULTRA 中连接德国，将工作域名的流量经荷兰出口发送，其余流量默认走德国。两个节点都必须处于启用状态。本地网站可通过 Direct 直连，无需第三台服务器。将具体规则排在前面，保存后重新连接。

## [如何与家人共享 VPN 而无需提供密码？](https://www.meduzavpn.com/cn/sharing#guest-access)

为一台 MeduzaVPN 服务器发送一次性邀请。家人须在 24 小时内用自己的账号接受。撤销后，访客的 ULTRA 设备将在几分钟内断开。如果访客保存了使用共享密钥的配置，请更改服务器 IP 使其失效，并更新 IP 白名单。

## [我的路由器适合哪个 OpenWrt 软件包？](https://www.meduzavpn.com/cn/devices/router#openwrt)

对于使用 opkg 的 OpenWrt 24.10，请核对目标平台和软件包架构。下方大小包含支持 ULTRA 的完整版 MeduzaVPN 客户端和 LuCI 面板。依赖项和升级还需额外空间。Lite 版不支持 ULTRA。

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [来源](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · 安装后大小 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · 安装后大小 40.0 MiB
- ramips/mt7621 · mipsel_24kc · 安装后大小 46.0 MiB

无图形界面的 Linux 可使用 CLI。Apple TV 有独立的 tvOS 应用。 [Linux CLI](https://www.meduzavpn.com/cn/devices/linux) · [Apple TV](https://www.meduzavpn.com/cn/devices/apple-tv)

## [协议对比](https://www.meduzavpn.com/cn/benchmarks)

在本次 Linux 测试中，WireGuard 的首次响应时间中位数最短。ULTRA v1 下载 1 MiB 数据的速度中位数最高，恢复时间中位数最短。 丢包率为 2% 时，WireGuard 有一次未在 10 秒内响应。此时 ULTRA 和 MeduzaVPN 下载速度中位数的 95% 区间重叠，尚不能确定两者中哪一个具有稳定优势。 这是我们对短时传输的实验室测试。移动网络、切换 Wi-Fi 和长时间下载的结果可能不同。本测试未测量峰值速度。 [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/cn/personal)

在普通 VPN 中，数十甚至数百名陌生人共用同一台服务器与 IP 地址。选择 PERSONAL，我们会为您的服务自动部署带独立 IP 的专属服务器——最高 400 Mbps、支持 13 种协议并可在账户中全面掌控。

## [SHARED](https://www.meduzavpn.com/cn/shared)

共享服务器，访问权限依然专属于您。SHARED 是一个独立的 VPN 方案，适合日常浏览和使用应用：支持 ULTRA，每台服务器最多 10 位用户。

## [FREE](https://www.meduzavpn.com/cn/free)

FREE 是 MeduzaVPN 的独立套餐：速度最高 10 Mbps，不限制流量，采用 ULTRA 协议。您与其他客户共享通道和 IP 地址。 · 1 个月（30 天） · 1 台活跃设备

## [BUSINESS](https://www.meduzavpn.com/cn/business)

统一团队工作台：成员分组、分流规则、速率限制与每设备独立密钥

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/cn/protocols/meduza-ultra)

ULTRA 为每台设备分配单独的密钥，并可自动重连。PERSONAL 还提供基于 WireGuard 的 MeduzaVPN 模式，额外保护数据包头，并为每台服务器单独配置参数。SHARED 和 FREE 使用 ULTRA。

## [MeduzaVPN](https://www.meduzavpn.com/cn/protocols/meduza)

MeduzaVPN 是我们自主开发的连接模式，而非借用他人的方案。它运行在 WireGuard 内核上，对报文头进行加密，设计目标是保持稳定，包括在不稳定和拥塞的网络中。

## [需要自己懂技术或输入 Linux 命令来配置服务器吗？](https://www.meduzavpn.com/cn/personal)

不需要。服务器的创建、配置与维护完全自动完成。您只需打开 MeduzaVPN 应用点击“连接”即可使用。

## [我需要不止一个 VPN 吗？](https://www.meduzavpn.com/cn/split-tunneling)

若要让流量从不同国家出去，是的 — 路由只能指向您已拥有的位置，因此至少需要两个。只有一个 VPN 时分流隧道仍然有用：可以让选定流量走 Direct，不经过 VPN，这正是银行或不接受境外地址的办公系统通常需要的。

## [一个入口，多个出口](https://www.meduzavpn.com/cn/split-tunneling)

一个 VPN 即可实现单一国家出口和直连。同时使用两个国家的 VPN 出口需要两个有效节点。直连流量不经过 VPN。

## [如何撤销访问权限，撤销后会发生什么？](https://www.meduzavpn.com/cn/sharing)

邀请为一次性，有效期 24 小时。只能在 MeduzaVPN 账户中接受，且不能是您自己的账户——无法分享给自己。 在同一份共享列表中点击「撤销」。在 MeduzaVPN ULTRA 上，对方的设备会立即被撤销，并在几分钟内失去对服务器的访问。其他协议的密钥在整台服务器上共用，因此对方此前保存的配置会继续可用，直到您更换 IP——如果需要彻底关闭访问，界面会直接建议您这样做。

## [“最多 10 位”是指我的十台设备吗？](https://www.meduzavpn.com/cn/shared)

不是。这指的是一台共享服务器上的用户名额，而不是您账户的十台设备上限。ULTRA 不限设备数量，每台设备都有自己的配置文件。

## [更自由的互联网，从 FREE 开始](https://www.meduzavpn.com/cn/free)

档案所属国家由您自行选择。其公开名单中的网站通过您的常规连接打开，不受 VPN 保护。保存前可以查看该名单。

## [面向团队与企业的专属 VPN](https://www.meduzavpn.com/cn/business)

统一团队工作台：成员分组、分流规则、速率限制与每设备独立密钥

## [OpenWrt](https://www.meduzavpn.com/cn/devices/router)

完整守护进程：支持全部协议，包括 MeduzaVPN ULTRA。另有路由器网页界面页面，可从中完成全部设置。

## [选择您的套餐](https://www.meduzavpn.com/cn/pricing)

整个周期的基础价格，未计折扣。优惠和节点可用性以结算页面为准。

**PERSONAL** · 1 个月 — USD 5.99 · 3 个月 — USD 16.99 · 6 个月 — USD 31.99 · 12 个月 — USD 54.99

**SHARED** · 1 个月 — USD 1.99 · 3 个月 — USD 5.59 · 6 个月 — USD 10.49 · 12 个月 — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/cn/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/cn/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/cn/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/cn/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/cn/protocols/vless) · [V2Ray](https://www.meduzavpn.com/cn/protocols/v2ray) · [Xray](https://www.meduzavpn.com/cn/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/cn/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/cn/protocols/outline) · [Hysteria](https://www.meduzavpn.com/cn/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/cn/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/cn/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/cn/protocols/softether)
