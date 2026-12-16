# MeduzaVPN · English

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/en.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [How do I keep one IP for work?](https://www.meduzavpn.com/personal#work-ip)

With MeduzaVPN PERSONAL, your employer can allow the dedicated public IP of a managed VPN server. You do not have to maintain Linux. Check the exit IP on the work route before adding it. Moving the server to another country changes the IP, so update the allowlist.

## [How can two sites see different countries at once?](https://www.meduzavpn.com/split-tunneling#two-countries)

In MeduzaVPN ULTRA, connect to Germany and route the work domain through the Netherlands. Keep Germany as the default exit. Both locations must be active. A local site can go Direct outside the VPN without a third server. Put specific rules first, save and reconnect.

## [How can I share a VPN without sharing my password?](https://www.meduzavpn.com/sharing#guest-access)

Send a single-use invitation for one MeduzaVPN server. A family member has 24 hours to accept in their own account. Revoking access disconnects their ULTRA devices within minutes. If they saved a profile with a shared key, change the server IP to invalidate it. Update any IP allowlists too.

## [Which OpenWrt package fits my router?](https://www.meduzavpn.com/devices/router#openwrt)

For OpenWrt 24.10 with opkg, match the target and package architecture. The sizes below include the full MeduzaVPN client with ULTRA and the LuCI panel. Dependencies and an upgrade need extra room. The Lite daemon lacks ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Source](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Installed size 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Installed size 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Installed size 46.0 MiB

For a headless Linux machine, use the CLI. Apple TV has its own tvOS app. [Linux CLI](https://www.meduzavpn.com/devices/linux) · [Apple TV](https://www.meduzavpn.com/devices/apple-tv)

## [Protocol comparison](https://www.meduzavpn.com/benchmarks)

In this Linux test, WireGuard had the shortest median time to first reply. ULTRA v1 had the highest median speed for a 1 MiB download and the shortest median recovery time. At 2% loss, one WireGuard attempt exceeded the 10 s first-reply limit. The 95% intervals for median download speed overlap for ULTRA and MeduzaVPN at this loss level. A consistent lead between them remains uncertain. This first-party lab test covers short transfers. Mobile networks, changing Wi-Fi, peak speeds and long downloads can give different results. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/personal)

In a typical VPN, dozens or hundreds of strangers share the same server and IP address. With PERSONAL, we automatically deploy a dedicated server with its own IP just for your service — with speeds up to 400 Mbps, 13 protocols and full server control.

## [SHARED](https://www.meduzavpn.com/shared)

Share a server, keep your own access. SHARED is a separate VPN plan for everyday browsing and apps, with ULTRA and up to 10 customers on one server.

## [FREE](https://www.meduzavpn.com/free)

FREE is a separate MeduzaVPN plan: up to 10 Mbps, no traffic limit and the ULTRA protocol. You share the channel and IP address with other customers. · 1 month (30 days) · 1 active device

## [BUSINESS](https://www.meduzavpn.com/business)

Centralized team workspace: groups, split tunneling, speed limits & per-device keys

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/protocols/meduza-ultra)

ULTRA uses a separate key for each device and reconnects automatically. On PERSONAL, MeduzaVPN is a separate mode with a WireGuard core, additional header protection and per-server parameters. SHARED and FREE use ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/protocols/meduza)

MeduzaVPN is our own connection mode, developed by us rather than adopted from elsewhere. It runs on a WireGuard core, encrypts packet headers and is designed to stay stable, including on unstable and congested networks.

## [Do I need technical skills or Linux commands to set up the server?](https://www.meduzavpn.com/personal)

No. Server deployment, configuration and maintenance happen automatically. You use the MeduzaVPN app just like any consumer VPN — simply press Connect.

## [Do I need more than one VPN?](https://www.meduzavpn.com/split-tunneling)

To send traffic out of different countries, yes — a route can only point at a location you already own, so you need at least two. With a single VPN you can still use split tunneling to send chosen traffic Direct, past the VPN, which is what people usually want for banking or work systems that reject foreign addresses.

## [One entry, many exits](https://www.meduzavpn.com/split-tunneling)

One country plus Direct needs one VPN. Two VPN countries at once need two active locations. Direct traffic goes outside the VPN.

## [How do I revoke access, and what happens then?](https://www.meduzavpn.com/sharing)

An invitation is one-time and lasts 24 hours. It can only be accepted in a MeduzaVPN account, and not in your own — you cannot share with yourself. Press Revoke in the same list of shares. On MeduzaVPN ULTRA the guest's devices are revoked at once and lose access to the server within a few minutes. Other protocols share one key per server, so a configuration your guest already saved keeps working until you change the IP — and the interface offers exactly that if you need the access closed for certain.

## [Does “up to 10” mean ten of my devices?](https://www.meduzavpn.com/shared)

No. This describes customer places on one shared server, not a ten-device limit on your account. ULTRA has no device-count limit; each device gets its own profile.

## [Open internet starts with FREE](https://www.meduzavpn.com/free)

All websites and services of the selected country open directly over your regular connection by IP-prefix preset, without VPN.

## [VPN for teams and companies](https://www.meduzavpn.com/business)

Centralized team workspace: groups, split tunneling, speed limits & per-device keys

## [OpenWrt](https://www.meduzavpn.com/devices/router)

The full daemon: every protocol, MeduzaVPN ULTRA included. Plus a page in the router's web interface to set it all from.

## [Choose your plan](https://www.meduzavpn.com/pricing)

Base price for the full term, before discounts. Check current offers and availability at checkout.

**PERSONAL** · 1 month — USD 5.99 · 3 months — USD 16.99 · 6 months — USD 31.99 · 12 months — USD 54.99

**SHARED** · 1 month — USD 1.99 · 3 months — USD 5.59 · 6 months — USD 10.49 · 12 months — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/protocols/vless) · [V2Ray](https://www.meduzavpn.com/protocols/v2ray) · [Xray](https://www.meduzavpn.com/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/protocols/outline) · [Hysteria](https://www.meduzavpn.com/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/protocols/softether)
