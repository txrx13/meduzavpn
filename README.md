<p align="center">
  <img src="banner.svg" alt="MeduzaVPN — personal VPN on your own server, or a shared one for less" width="100%">
</p>

<p align="center">
  <a href="https://meduzavpn.com"><img alt="meduzavpn.com" src="https://img.shields.io/badge/meduzavpn.com-C37BD9?style=for-the-badge&labelColor=0A0E19"></a>
  <a href="#downloads"><img alt="Release 1.2.99 (386)" src="https://img.shields.io/badge/release-1.2.99%20(386)-8199D6?style=for-the-badge&labelColor=0A0E19"></a>
  <a href="#downloads"><img alt="Downloads" src="https://img.shields.io/badge/downloads-apps%20%26%20CLI-5A7AB7?style=for-the-badge&labelColor=0A0E19"></a>
  <img alt="No source" src="https://img.shields.io/badge/builds%20only-no%20source-8199D6?style=for-the-badge&labelColor=0A0E19">
</p>

<h3 align="center">One account. Your devices. A choice of VPN protocols.</h3>

<p align="center">
  Official MeduzaVPN applications and command-line tools.<br>
  Choose a VPN location and protocol, manage your services, and connect from your devices.
</p>

<p align="center">
  <b>This repository distributes compiled releases and documentation.</b><br>
  <sub>The application source code is maintained separately and is not published here.</sub>
</p>

---

## Choose a MeduzaVPN setup

**[MeduzaVPN PERSONAL](https://www.meduzavpn.com/personal?utm_source=github&utm_medium=referral&utm_campaign=setup_v1&utm_content=personal)** provisions a managed VPS with your own dedicated IP. On supported builds, **[ULTRA](https://www.meduzavpn.com/protocols/meduza-ultra)** gives each device a key, recovers connections automatically and supports routing to multiple exits. **[MeduzaVPN mode](https://www.meduzavpn.com/protocols/meduza)** is a separate WireGuard-based option.

| What do you need? | How it works |
|---|---|
| Two VPN countries at once | [One entry, two active locations](https://www.meduzavpn.com/split-tunneling?utm_source=github&utm_medium=referral&utm_campaign=setup_v1&utm_content=routes). For one VPN plus Direct, one location is enough. Direct bypasses the VPN. |
| Share access with family | [Invite a guest under their own account](https://www.meduzavpn.com/sharing?utm_source=github&utm_medium=referral&utm_campaign=setup_v1&utm_content=sharing). Check the revocation limits for saved profiles. |
| An IP for a work allowlist | [Check the exit IP](https://www.meduzavpn.com/personal#work-ip) on the route used by the work service. Moving the server to another country changes its address. |
| OpenWrt with LuCI | [Check package architecture and free space](https://www.meduzavpn.com/devices/router#openwrt) for OpenWrt 24.10. The full daemon includes ULTRA. Lite omits it. |
| Compare costs | [See plans and billing terms](https://www.meduzavpn.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=setup_v1&utm_content=pricing). SHARED and FREE use shared IPs. |

[Configuration examples · 12 languages](reference/README.md) · [Примеры на русском](reference/ru.md) · [Product data (JSON)](reference/index.json) · [Downloads](#downloads)

**[ULTRA v1, MeduzaVPN and WireGuard in the lab](benchmarks/2026-12-16/)** · [12 languages](benchmarks/2026-12-16/) · [270 trials](benchmarks/2026-12-16/trials.json) · [Report on MeduzaVPN](https://www.meduzavpn.com/benchmarks?utm_source=github&utm_medium=referral&utm_campaign=protocol_lab_20261216)

In this Linux test, WireGuard had the shortest median time to first reply. ULTRA v1 had the highest median speed for a 1 MiB download and the shortest median recovery time. At 2% loss, one WireGuard attempt exceeded the 10 s first-reply limit. The 95% intervals for median download speed overlap for ULTRA and MeduzaVPN at this loss level. A consistent lead between them remains uncertain. This first-party lab test covers short transfers. Mobile networks, changing Wi-Fi, peak speeds and long downloads can give different results.

## Current release: [MeduzaVPN 1.2.99 (386)](releases/1.2.99-386.md)

**Build 386 (`1.2.99`) is live across every direct download, signed APT/DNF Linux repository, OpenWrt feed, and GitHub Release: Android (website APK), Windows (installer and CLI), macOS (direct DMG and CLI), Linux (packages, archives, apt/dnf) and routers/OpenWrt.** App Store builds for **iPhone/iPad (`22a0bcf8`)**, **Mac App Store (`b944a20b`)**, and **Apple TV (`16f9fd80`)** are submitted for review (`WAITING_FOR_REVIEW`), and **Google Play `production` (`versionCode 386`, 14 locales)** is published (`completed`).

### What changed

- **Smoother macOS updates without respawn storms.** Handles `NEProviderStopReason.appUpdate` with a 15 s grace window (without setting `user_stopped` or disabling On Demand) and adds sliding 60 s restart pacing (`3 s → 6 s → 9 s`) to avoid fast-fail flicker during `installcoordinationd` updates.
- **Self-renewed ULTRA profile and grant sync.** Syncs renewed profiles and optional feature grants back into `NETunnelProviderProtocol` preferences on Apple platforms so restarted extensions stay current.
- **Fewer redundant `loadAllFromPreferences()` calls.** Extends the found `statusManagerCache` TTL (`10 s → 300 s`), coalesces read-only manager checks, fixes `NopayTunnelBridge.clearOnDemandOnTest()`, and merges duplicate `UltraVpnBridge` `deinit` cleanup.
- **Cleaner `ultra_renew_failed` telemetry.** Adds `isBenignSupersededError` so harmless `ULTRA_STATUS_SUPERSEDED` cancellations and superseded request/account switches no longer masquerade as renewal failures while real prepare/network errors remain loud.
- **All 1.2.98 guest trial & connection fixes included.** Carries forward fast `network_changed` / `busy` retries, App Attest `key_unknown` renewal, macOS Store DeviceCheck fallback, 15 s Android start cap, TCP :443 probe fallback, and `carrier_rehome` telemetry fixes.
- **Full desktop, mobile, TV, Linux repository, router, and OpenWrt refresh.** Signed APT and DNF Linux repositories, standalone Linux archives, notarized macOS Developer ID DMG and universal CLI, Authenticode-signed Windows installer and CLI, Android APK/AAB, router tarballs (`arm`, `arm64`, `mips`, `mipsle`), and OpenWrt/LuCI (`luci-app-meduzavpn` `1.2.99-r386`) are all built and signed from `6af1a3682423`.

[Windows download](https://meduzavpn.com/download/windows) · [Android APK](https://meduzavpn.com/download/android) · [macOS DMG](https://meduzavpn.com/download/macos) · [All downloads](#downloads) · [Release notes, source revision and checksums](releases/1.2.99-386.md)

Earlier releases:

| Release | Highlights |
|---|---|
| **[385 — steadier guest trials, faster retries, and cleaner telemetry](releases/1.2.98-385.md)** | All direct downloads from one revision. Fast `network_changed` / `busy` retries, iOS App Attest `key_unknown` renewal, macOS Store DeviceCheck fallback, Android 15 s start cap, TCP :443 fallback, and `carrier_rehome` telemetry fix. |
| **[384 — faster reconnects, Hybrid ULTRA rollout, shared key rotation, and stability diagnostics](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.97-384)** | All direct downloads from one revision. Faster cold starts and reconnects with cached profiles, hedged slow starts, shorter reconnect waits, bounded token refreshes, improved ULTRA key rotation after revoked keys in shared enrollments, tunnel stability diagnostics, and Hybrid ULTRA rollout. |
| **[382 — holiday annual campaigns, sticky regional checkout over VPN, annual savings preview, and token refresh hardening](releases/1.2.95-382.md)** | All direct downloads from one revision. `NY35` and `2IPNY` annual promo support, 3-VPN Family Pack bundles, sticky regional gateway checkout while connected over VPN, adaptive annual upgrade banner, and synchronized token refresh. |
| **[381 — annual gateway checkout defaults, regional T-Pay & PayPal ordering, web order continuation, and sealed service cache](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.94-381)** | All direct downloads from one revision. Server-driven 12-month default plan selection and automatic promo seeding, regional T-Pay and PayPal payment ordering, one-tap web order continuation when store billing is unavailable, cryptographically sealed local service cache (`CacheSealer`), and macOS Connect On Demand tray stability. |
| **[380 — signed dynamic mirror domain configuration, meduzacr.com checkout & link support, renewal promo preservation, and ULTRA split-routing FakeIP DNS](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.93-380)** | All direct downloads from one revision. Cryptographically signed dynamic domain configuration with meduzacr.com support, renewal deeplink term and promo code preservation, explicit local_dns FakeIP synthesis with split routing in ULTRA, and refined Autofix paired-route lookup. |
| **[379 — Windows ULTRA physical socket & DNS resolution, Android Play update APK fallback & Quick Settings tile fix, FREE cross-city fallback, and animated MIA Orbit avatar](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.92-379)** | All direct downloads from one revision. Windows ULTRA physical IPv4 socket binding and UDP/localNet DNS resolution, Android direct APK update fallback and Quick Settings tile coexistence, FREE cross-city fallback and expired lease reallocation, per-platform app route presets, multi-endpoint Happy-Eyeballs connection racing, and 30 FPS animated MIA Orbit avatar. |
| **[377 — Windows ULTRA Direct split-tunneling hot-reload, Android Quick Settings tile third-party VPN coexistence, Ask Mia FREE session Autofix, and OpenWrt default-route replacement](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.90-377)** | All direct downloads from one revision. Fixed Windows ULTRA Direct split tunneling for Russia, custom domains, and single-host /32 IP rules with hot-reload of updated route rules, fixed Android Quick Settings tile third-party VPN coexistence, Ask Mia one-tap connect and Autofix for saved FREE sessions, and OpenWrt default-route replacement. |
| **[376 — One-click SHARED Autofix, paired-route & per-device Split Tunneling, Windows ULTRA carrier-port ladder, and Linux CLI/OpenWrt mirror failover](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.89-376)** | All direct downloads from one revision. One-click Autofix on paid SHARED VPN subscriptions with automatic seat migration, updated round Ask Mia (Juna) avatar, paired-route automatic start and per-device Split Tunneling sync to ULTRA, Windows carrier-port fallback ladder, Linux CLI and OpenWrt Russian API mirror failover, and one-tap Personal/Shared plan switching. |
| **[375 — one-click SHARED Autofix, paired-route & per-device Split Tunneling, Windows ULTRA carrier-port ladder, Linux CLI & OpenWrt mirror failover, and one-tap Personal/Shared plan switching](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.88-375)** | All direct downloads from one revision. One-click Autofix on paid SHARED VPN subscriptions, updated Ask Mia (Juna) avatar, automatic paired-route startup and per-device Split Tunneling ULTRA sync, Windows carrier-port fallback ladder, and Linux CLI & OpenWrt Russian API mirror failover. |
| **[374 — Multi-Route x2 and Happ profile integration, one-tap SHARED checkout card, RU SBP one-time default, and Company VPN protocol diagnostics](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.87-374)** | All direct downloads from one revision. Native Multi-Route x2 and Happ subscription profile page with QR code import and HWID device slots, one-tap SHARED plan checkout card, Russian SBP one-time payment default, and Company VPN protocol diagnostics. |
| **[373 — docked Home VPN sheet, FREE plan upgrade actions, multi-VPN Split tunneling, steadier ULTRA connections and regional checkout](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.86-373)** | All direct downloads from one revision. Docked Home VPN sheet and full-size connect ring on first FREE connection, one-tap Switch to PERSONAL and Switch to SHARED actions, multi-VPN Split tunneling auto-reconnect, steadier ULTRA tunnel-health checks, and regional payment method ordering. |
| **[369 — three-position VPN sheet, paired VPNs back as two rows, clearer Split tunneling and steadier Windows connections](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.83-369)** | All direct downloads from one revision. Three-position pull-up VPN sheet on Home, paired VPNs shown as two separate rows again, country flags in Split tunneling across 12 languages, steadier Windows ULTRA carrier timeouts, kept checkout promo codes, and all 1.2.82 (367) improvements. |
| **[360 — Android TV rendering & cold-start transition, Windows update loop cooldown and IPv6 route cleanup](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.80-360)** | All direct downloads from one revision. Android TV TextureView rendering and 2.4 s splash fade, Windows update comparison & 6-hour installer cooldown, full-tunnel IPv6 route cleanup, and instant Android resume reconnect. |
| **[358 — instant Keep plan sheet, transit route auto-pairing, and Windows multi-NIC DNS recovery](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.78-358)** | All direct downloads from one revision. Pre-warmed Keep plan sheet, automatic transit route pairing, and Windows multi-NIC DNS recovery. |
| **[357 — Windows DNS isolation across protocols, macOS Universal Links & update handoff, controlled installer downloads and transit route pairing](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.77-357)** | All direct downloads from one revision. Windows DNS isolation across protocols, automatic ULTRA adapter cleanup, user-initiated desktop update downloads, and macOS Universal Links handoff. |
| **[356 — one-tap trial route retention after +1h bonus, fast SBP payment alternatives, Windows ULTRA multi-port rotation and router protocol guidance](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.76-356)** | All direct downloads from one revision. Immediate Keep sheet after the +1h sign-in bonus, fast SBP and MIR checkout alternatives, Windows ULTRA fallback port rotation, and router protocol guidance. |
| **[355 — per-app split-tunneling hero card, 1-click app modes, Keenetic router DNS handoff and ULTRA port controls](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.75-355)** | All direct downloads from one revision. Per-app routing hero card and 1-click app modes, Keenetic Entware runtime directory fallback, and iOS Connect On Demand switch persistence. |
| **[354 — steadfast ULTRA tunnel startup, macOS sleep/wake path handoff, split-routing stability and instant trial carryover](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.74-354)** | All direct downloads from one revision. Immediate ULTRA startup from the verified local profile when the API is slow, automatic recovery of stuck system VPN sessions on iOS and macOS, seamless macOS sleep/wake handoff, and preserved guest trial timer. |
| **[353 — checkout fallback, per-device routing presets, and automatic Mia action cards](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.73-353)** | Checkout automatically falls back across payment rails, routing includes ready service presets and per-device mode, and Mia action cards confirm completion automatically. |
| **[352 — checkout fallback, per-device routing presets, and automatic Mia action cards](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.72-352)** | Checkout automatically falls back across payment rails, routing includes ready service presets and per-device mode, and Mia action cards confirm completion automatically. |
| **[351 — checkout fallback, per-device routing presets, and automatic Mia action cards](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.71-351)** | Checkout automatically falls back across payment rails, routing includes ready service presets and per-device mode, and Mia action cards confirm completion automatically. |
| **[350 — checkout fallback, per-device routing presets, and automatic Mia action cards](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.70-350)** | Checkout automatically falls back across payment rails, routing includes ready service presets and per-device mode, and Mia action cards confirm completion automatically. |
| **[349 — local currency approximate pricing, instant RU pair fallback, and self-healing ULTRA sessions](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.69-349)** | Checkout shows approximate prices in the customer's local currency, NoPay prioritizes fast pair routes in Russia, and ULTRA sessions recover automatically. |
| **[348 — instant ULTRA profile reconnect, faster location picker & checkout, and macOS sleep/wake handover](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.68-348)** | ULTRA connects directly from the verified local profile when the API is unreachable, location lists and checkout load faster, and macOS sleep/wake and Wi-Fi changes hand over without dropping the tunnel. |
| **[347 — payment-method-aware checkout, inline currency conversion and ULTRA tunnel stability](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.67-347)** | Checkout automatically aligns with the selected payment method, displays inline local currency conversion for RUB/UAH/BYN, and hardens ULTRA carrier keepalive across all platforms. |
| **[340 — faster instant guest trial connection, streamlined subscription checkout and ULTRA port controls](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.65-340)** | All direct downloads from one revision. Faster instant guest trial connection and automatic candidate failover, streamlined trial-to-subscription checkout flow, configurable ULTRA port distribution and Port 22 only mode, and continuous tunnel health watchdog. |
| **[339 — MeduzaVPN ULTRA port selection, automatic connection repair and smoother payments](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.64-339)** | All direct downloads from one revision. Manual ULTRA port selection in Protocol and ports, automatic fallback port probing during connection repair, prioritized SBP and exact ruble checkout, and FREE mode improvements. |
| **[338 — MeduzaVPN ULTRA port selection, automatic connection repair and smoother payments](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.63-338)** | All direct downloads from one revision. Manual ULTRA port selection in Protocol and ports, automatic fallback port probing during connection repair, prioritized SBP and exact ruble checkout, and FREE mode improvements. |
| **[337 — MeduzaVPN ULTRA port selection, automatic connection repair and smoother payments](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.62-337)** | All direct downloads from one revision. Manual ULTRA port selection in Protocol and ports, automatic fallback port probing during connection repair, prioritized SBP and exact ruble checkout, and FREE mode improvements. |
| **[336 — home screen VPN ON/OFF switch, calmer payments and Apple TV ULTRA core](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.61-336)** | All direct downloads from one revision. VPN ON/OFF switch under the settings gear, payment outcome checks against orders, SHARED welcome price, Connect On Demand and Android 17 Always-on VPN fixes, Windows startup without child processes, and Apple TV ULTRA core. |
| **[323 — compact screen controls, ULTRA recovery and payment order checks](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.58-323)** | Home and Connect controls on compact screens, localized and RTL traffic labels, ULTRA connection recovery across engine restarts, payment outcome verification against orders, SHARED welcome price and adaptive Apple layouts. |
| **[322 — home screen VPN ON/OFF switch, calmer payments and Apple TV ULTRA core](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.57-322)** | All direct downloads from one revision. VPN ON/OFF switch under the settings gear, payment outcome checks against orders, Connect On Demand and Android 17 Always-on VPN fixes, Windows startup without child processes, and Apple TV ULTRA core. |
| **[318 — redesigned Settings, external VPN import by QR or link, unified plan switcher and faster Windows networking](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.56-318)** | All direct downloads from one revision. Bento Settings screen, import an external VPN by QR code or link, unified plan switcher, in-process Win32/IP Helper networking on Windows, Universal Links stay in the app, Apple TV App Store QR sign-in. |
| **[316 — redesigned Settings, external VPN import by QR or link, unified plan switcher and faster Windows networking](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.56-316)** | All direct downloads from one revision. Bento Settings screen, import an external VPN by QR code or link, unified plan switcher, in-process Win32/IP Helper networking on Windows, Universal Links stay in the app, Apple TV App Store QR sign-in. |
| **[313 — sign in from another device, e-mail change in the app, referral rewards from 30%](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.55-313)** | Approve sign-in on another of your devices or with a QR code; change your account e-mail in the app; referral rewards from 30% of the first payment; steadier ULTRA on macOS, iOS and Windows; program routing on Windows; in-app desktop updates; restore a store subscription. |
| **[305 — local network on Windows, one-time plans in Subscriptions](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.54-305)** | All direct downloads from one revision. Windows: home/office network devices by name and address while ULTRA is connected; one-time plans in Settings > Subscriptions; free test without an account on Windows, Linux and the website macOS app; no hang on "Disconnecting…". |
| **[304 — response times in every location list, apps through another VPN on Android](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.53-304)** | All direct downloads from one revision. Measured response time in every country and city list, "Find the best location" remembers measurements, Android apps through another VPN, Windows tray-notification crash fixed, SberPay first where available. |
| **[293 — company accounts and speed limits (store build)](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.52-293)** | All direct downloads from one revision. Company accounts with invitations, speed limits for share guests and company devices (ULTRA), support request status, ULTRA stability. |
| **[290 — company accounts and speed limits (fixes)](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.52-290)** | All direct downloads from one revision. Company accounts with invitations, speed limits for share guests and company devices (ULTRA), support request status, ULTRA stability. |
| **[286 — company accounts and speed limits](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.52-286)** | All direct downloads from one revision. Company accounts with invitations, speed limits for share guests and company devices (ULTRA), support request status, ULTRA stability. |
| **[265 — trial dates, your own ports, ULTRA/2 battery saver, "Fix connection"](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.46-265)** | All direct downloads from one revision. The trial explained with dates, custom protocol ports, ULTRA/2 battery saver, "Fix connection" checks around the VPN, deleting Google/Apple sign-in accounts. |
| **[263 — faster ULTRA on Windows, named connect errors, Restart VPN](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.45-263)** | All direct downloads except the macOS CLI, from one revision. ULTRA on Windows connects in 6–7 s, ULTRA for x86_64 Android, backup DNS resolvers, "Update available" banner, Android "Apps without VPN". |
| **[256 — faster ULTRA, split downloads that no longer freeze](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.44-256)** | All direct downloads and apt/dnf packages from one revision. ULTRA pipelined SSH authentication and standby carriers, split-tunnelling OTHERS fix, cached ULTRA profiles. |
| **[250 — Windows: responsive ULTRA startup](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.43-250)** | Windows only. ULTRA startup keeps the connection status responsive when the server is slow or unreachable; a pending connection can be canceled promptly. |
| **[249 — application, CLI and router updates](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.43-249)** | All direct downloads and apt/dnf packages from one revision. See the release notes for platform-specific validation and store submission status. |
| **[247 — Windows: uninstall without an error box](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.43-247)** | Windows only. Removing the app no longer stops at "The specified service does not exist as an installed service"; a silent uninstall no longer waits forever. The release was checked end to end on a clean Windows 11 machine: all five protocols connect, split tunneling and DNS inside the tunnel work. |
| **[246 — Windows: an honest button during outages, DNS only through the VPN](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.43-246)** | Windows only. While the connection to the server is being restored the button shows "Connecting…" instead of "connected". Name lookups go only through the tunnel, also while it reconnects, so the provider's resolver is never asked and split rules by domain keep working. |
| **[245 — Windows: split "direct" works, a dropped tunnel comes back](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.43-245)** | Windows only, on top of 244. Split tunneling "direct" connections are bound to the real network instead of looping into the tunnel. A tunnel whose connections to the server dropped shows "connecting" and reconnects by itself with all traffic kept inside the VPN. The profile renewed in the background is applied, so a session outlives a day. |
| **[243 — Windows: ULTRA captures all traffic, and a leak is reported](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.42-243)** | Windows only. The ULTRA tunnel takes the system's traffic with two half-routes, which win over any provider route. It proves the capture before it says "connected", and refuses with a plain explanation when another program holds the routes. The connection check compares the exit address and reports `leak` and `routes`. The Windows ULTRA engine is rebuilt from the current core. |
| **[219 — notifications in the bell, one unread number, a steady launch screen](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.34-219)** | Notifications the service sends now live in the app's bell as well as the operating system's, and the number on the icon, the number on the bell and the count inside it are one number, counted from the notices the app is holding — so a notice read on one device cannot leave a number on another device's icon with nothing unread to take it off. The launch logo no longer changes size between the system screen and the app's own. A tunnel that goes quiet is rebuilt rather than left looking connected; where a store will not take payment, the app takes it with every method the website has; television sign-in screens keep clear of the cut-off edge. |
| **[209 — a refused VPN configuration says so](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.34-209)** | When the operating system refuses to save a VPN configuration — the alert that asks the customer to allow it was dismissed or declined — the app now names that instead of blaming the network, and the MeduzaVPN ULTRA bridge passes the system's own reason back rather than discarding it. A configuration write that lost a race against the app's kill-switch housekeeping is retried once. Version 1.2.34. |
| **[207 — when the store says no, sign-in language, e-mail already registered](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.33-207)** | On the Play and App Store builds a refused purchase sheet now gets an explanation: payment through the store is not available in the region, the website takes the same account, these methods work there, one button to the sign-in form (only when the refusal is the store's doing); the server mails the same story once a week at most. Google and Apple sign-ins from the phone carry the phone's language, so letters and pushes stop defaulting to English. Signing up with a registered e-mail says so and offers to sign in. |
| **[204 — the week without payment in every app](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.33-204)** | The offer Apple and Google customers already knew is now made from our own billing wherever there is no store: macOS from the site, the site APK, Windows, Linux and the account page on meduzavpn.com show one welcome window — the week, the price that follows, the exact first-charge date, one button that links a card, SBP or a Payssion mandate and starts the VPN at once. The day before the first charge a letter and a push explain the charge and how to cancel. Russian wording «без оплаты» throughout. Version 1.2.33. |
| **[203 — every payment method in the site APK, a free week on website subscriptions](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.32-203)** | The Android build from meduzavpn.com pays like the macOS app: all methods on the order page with Google Pay as one tile where Play can charge, Russian methods first for Russian-language customers, and a plain message when Play closes its sheet without taking the payment. Website subscriptions start with seven free days: the card or mandate is linked at once, the first charge comes a week later, one trial per account. The Google Play build is unchanged. |
| **[202 — Android TV, sign-in confirmation, routers, a VPN list that stays put](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.32-202)** | The Android app runs on televisions and set-top boxes, entirely from the remote: visible focus everywhere, the VPN list clear of the overscan area, a protocol picker that fits 720p and 1080p; ULTRA, MeduzaVPN and WireGuard connect and disconnect on a live service. A TV or a router shows a code and a QR; the phone app confirms the sign-in. The device list names devices instead of showing raw headers. OpenWrt packages (x86/64, Filogic, MT7621) with a LuCI page and static daemons for four processor families, ULTRA built in; two daemon fixes from the router laboratory (`--state-dir` reaches the engines; `/etc/resolv.conf` is rewritten in place under bind mounts). iOS and macOS request the APNs token from the AppDelegate; tapping a push or a reminder opens its text. The VPN list is on screen the moment the app opens, from a cache that now really persists, and it no longer jumps on a token refresh or a return to the app; the very first frame of the home screen is already the list, also for accounts with several VPNs. |
| **[191 — Referral programme, and screens that stop flickering](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.28-191)** | Invite people with a link or a QR code and earn a share of every payment they make — the first one and every one after it, 5%, 10% or 15% depending on how many of your invitees have paid. Rewards wait out the refund window, then land on a balance you can spend on MeduzaVPN or withdraw. The list of invitees is anonymised. The invitation icon and the bell appear as soon as you sign in instead of after a restart; the server list stays on screen while it refreshes; the tariff, notification and subscription screens no longer slide under the title bar. |
| **[189 — Announcements, and the country your VPN is in](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.26-189)** | Announcements arrive in the app: a bell with an unread badge, the list, the full text, and a popup for the ones that earn it. Each VPN is labelled with a flag, the country and the city in your language, not with the server's internal name. macOS, Windows and Linux show the launch logo rather than a black window. Re-opening the app no longer disconnects a working tunnel, and the retry the app makes after a network change is supervised. |
| **[188 — Notifications from the server, ULTRA on Windows](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.26-188)** | Reminders about services, orders, trials and one-time purchases are sent by the server, in your quiet hours and time zone, once each, and only for the reminders you left switched on. MeduzaVPN ULTRA works as a packet engine in the Windows app. A one-time purchase is offered next to the subscription. The connect button is legible in daylight and no longer spins forever after a network change. |
| **[185 — Every protocol connects](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.25-185)** | Linux: ULTRA, MeduzaVPN, WireGuard, OpenVPN, Xray and V2Ray all connect, where six of thirteen failed before — pinned ULTRA signing keys, AmneziaWG 3 profile fields, the WireGuard handshake check, tunnel addressing and self-signed exit certificates. The Linux desktop app connects the ULTRA it offers. Android builds Hysteria 2 for 32-bit ARM. |
| **[180 — Recent VPNs and DNS reliability](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.24-180)** | Recently connected locations appear first. Selection alone and failed connections do not update history. ULTRA DNS uses pipelined TCP requests, full TCP replies and bounded resource cleanup. |
| **[178 — Backup API and safer recovery](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.24-178)** | The app and CLI select a backup API if the primary is unavailable. Read requests can recover without automatically repeating payments, orders or settings changes. Updated domain routing and ULTRA networking. |
| **[175 — ULTRA by default and a choice at checkout](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.24-175)** | New VPNs prefer ULTRA; saved manual protocol choices remain. Google Play checkout keeps both trial and paid base-plan offers. Updated app, CLI packages and screenshots. |
| **[173 — Edit presets and keep your location](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.24-173)** | Edit preset names, networks and domains without rebuilding routes. Saving routing settings reconnects an affected active VPN and preserves the selected location. Updated macOS TestFlight packaging and shared data access for VPN extensions. |
| **[172 — Location Split tunneling](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.24-172)** | One entry VPN, country and region presets, custom networks and domains, VPN/Direct destinations and an OTHERS fallback. ULTRA tunnels between your servers. Improved Devices spacing and Linux GUI runtime dependencies. |

**Release channels:** every direct download (Android APK, Windows installer and CLI, macOS DMG and CLI, Linux direct and apt/dnf, routers and OpenWrt) is **1.2.99 (386)**. App Store and Google Play have independent review and rollout schedules (`1.2.98 (385)` live on iOS & Apple TV, `1.2.97 (384)` on macOS; `1.2.99 (386)` submitted to iOS/macOS/tvOS App Store Review and committed to Google Play `production` with 14 localized release notes). See [release 386](releases/1.2.99-386.md) for the scope, verification results and limits.

## Split tunneling, per location

Connect to one entry location and choose where different traffic goes. Split tunneling is configured in **each location's settings**, rather than in the global Settings menu. One location is selected as the entry VPN; its badge identifies it in the VPN list.

- **Country and territory presets:** IPv4/IPv6 network-prefix lists, including Russia, the United States, China and individual European countries.
- **Region presets:** Europe, Americas, Asia, Africa and Oceania combine country presets.
- **Custom presets:** create a named collection of CIDR networks and/or domains. In 173, edit its name and contents while keeping its existing route assignments. Saved presets without a route can also be edited from the Custom presets list.
- **Choose a destination:** send each preset through one of the VPN servers on your account, or select **Direct** to bypass the VPN.
- **OTHERS:** choose a destination for everything that did not match an earlier rule.
- **Ordered rules:** rules are evaluated from top to bottom; the first match wins. Put specific rules before broader regions. Europe includes Russia, so a separate RU rule belongs above Europe.

### Example policy

| Traffic preset | Destination |
|---|---|
| RU | Your Russia VPN |
| Europe | Your Frankfurt VPN |
| US | Your US VPN |
| OTHERS | Another selected VPN, or one of the same exit servers |

With Novosibirsk selected as the entry, this traffic enters through Novosibirsk, where routing sends it to the selected exit. If you configure Direct rules instead, their matching traffic bypasses the VPN on the client. The entry VPS establishes **ULTRA-only tunnels** to the configured exit servers.

```mermaid
flowchart LR
    device[Your device] -. Optional Direct rules .-> direct[Internet via your provider]
    device -->|VPN traffic| entry[Entry VPN]
    entry -->|ULTRA: RU| ru[Your Russia VPN]
    entry -->|ULTRA: Europe| eu[Your Frankfurt VPN]
    entry -->|ULTRA: US| us[Your US VPN]
    entry -->|ULTRA: OTHERS| other[Your chosen exit VPN]
```

### Set it up

1. Open a location's settings and turn on **Split tunneling**.
2. Select the entry VPN, add country/region presets or create a Custom preset, and assign a destination to each rule.
3. Arrange the rules and choose the **OTHERS** destination, then save.
4. Connect to the entry location. In 173, updating routing for an affected active connection automatically reconnects it using fresh settings and keeps the selected location. A failed reconnect shows an error; an already disconnected VPN stays disconnected.
5. To disable the feature, select **Off · no entry VPN**.

Large Apple-client policies containing Direct rules can exceed the OS VPN configuration size limit. Keep such policies small; the country-to-VPN example above keeps prefix routing on the entry VPS.

Country presets describe network registrations, which can differ from a website's physical location. Connecting to a Split tunneling entry uses ULTRA; graphical ULTRA connections are supported on **iOS, Android, macOS and Windows**, and on Linux through the `meduzavpnd` service. See [Protocols](#protocols) for the details.

## More in the app

| Feature | What you can do |
|---|---|
| **Subscription choice** | Start a free trial when eligible or choose **Pay now** to begin a paid subscription immediately. |
| **Devices** | See where your account is signed in, identify the current device, inspect IP and activity details, and sign out another device or all other devices. |
| **Connect On Demand** | Keep the VPN connected and reconnect automatically where supported. On Android, system-level blocking of connections without VPN is configured in Android's VPN settings. |
| **Company accounts** | A company manages employees and their devices from meduzavpn.com; employees join with an invitation link and use the company VPN in the app. |
| **Speed limits** | Cap download/upload speed for share guests, their devices, or company employees and devices. MeduzaVPN ULTRA only. |
| **Referral programme** | Invite friends with a personal link or QR code: 30% of a friend's first payment, then 10–20% of every payment after it. The app offers the link right after you pay. Details on [meduzavpn.com/partners](https://meduzavpn.com/partners). |
| **Program routing on computers** | In split tunneling, Windows (with ULTRA) sends a chosen program "Direct" or through a VPN you pick; Linux sends a program "Direct" on any protocol. |
| **Interrupted payment** | An unfinished order can be completed from the app without a second charge. |
| **Yearly plan** | The yearly plan shows the monthly price and your saving and is marked "Best value". |
| **Free test without an account** | "Minimize" hides the VPN search while it goes on; after you sign in, "Continue the test" adds the bonus minutes. |
| **Reviews** | Leave a review on Trustpilot from About the app or the website. |
| **Ask Mia** | Use the in-app Meduza assistant for help. |
| **Notifications** | Since 188, reminders about services ending, suspended services, unfinished orders, unstarted trials and one-time purchases are sent from the server, so they arrive without opening the app. They follow your quiet hours and time zone, each reminder is sent once, and switching a reminder off in Settings stops it being sent at all. Signing out unregisters the device. iOS, Android and macOS. |
| **Location settings** | Manage supported IPv4/IPv6 options, share connection configurations as files or QR codes, and see when an IP address can next be changed. |
| **QR sign-in and desktop CLI** | Sign in to the command line with a QR code, list your VPNs, connect, check status and disconnect. On macOS/Windows the CLI controls the installed app. |
| **Backup API access** | Automatically use the backup API when the primary address is unavailable. Your session is retained. An uncertain payment or order is not automatically submitted a second time. |
| **ULTRA network recovery** | iOS and Android recover ULTRA when the physical network changes or returns after going offline. |

Feature availability depends on the platform, installed build, service configuration and account access.

### ULTRA validation

Earlier ULTRA releases were checked with repeated downloads, DNS requests under flow pressure, TCP/UDP tests and platform lifecycle tests. A controlled 200 Mbps fixture completed ten rounds at approximately 188–189 Mbps without HTTPS errors. This is a laboratory result, not a guarantee of a particular speed on a phone or mobile network. See the [170 release notes](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.24-170) for that validation's scope and limitations.

## <a id="routers"></a>Routers and televisions

A router with MeduzaVPN on it puts everything behind it into the tunnel — including televisions and set-top boxes that cannot run a VPN client of their own. The daemon is the same `meduzavpnd` that the Linux packages carry, with ULTRA built in and the production signing roots pinned.

### OpenWrt packages (24.10, `.ipk`)

| Target | Architecture | Download |
|---|---|---|
| x86/64 (a PC, a VM, a mini-PC router) | `x86_64` | [meduzavpn-x86-64.ipk](https://www.meduzavpn.com/download/openwrt-x86-64) |
| MediaTek Filogic (modern Wi-Fi 6 routers) | `aarch64_cortex-a53` | [meduzavpn-mediatek-filogic.ipk](https://www.meduzavpn.com/download/openwrt-filogic) |
| MT7621 (most inexpensive routers) | `mipsel_24kc` | [meduzavpn-ramips-mt7621.ipk](https://www.meduzavpn.com/download/openwrt-mt7621) |
| LuCI page, any target | `all` | [luci-app-meduzavpn.ipk](https://www.meduzavpn.com/download/openwrt-luci) |

```sh
scp meduzavpn-*.ipk luci-app-meduzavpn.ipk root@router:/tmp/
ssh root@router 'opkg update && opkg install /tmp/meduzavpn-*.ipk /tmp/luci-app-meduzavpn.ipk'
```

Then open **VPN → MeduzaVPN** in LuCI, scan the QR code with the phone app to sign in, pick a country and a protocol. Or from the shell: `meduzavpn login --qr`. Dependencies: `kmod-tun`, `ip-full`, `ca-bundle`; the LuCI page needs `luci-base`, `rpcd`, `ucode` and `uclient-fetch`.

> [!IMPORTANT]
> [OpenWrt 24.10 package sizes](https://www.meduzavpn.com/devices/router#openwrt) for version 1.2.95-r382, checked 2026-12-16. The full client plus LuCI uses **42.9 MiB on x86/64**, **40.0 MiB on Filogic** and **46.0 MiB on MT7621**, rounded up to 0.1 MiB from the [package index](https://www.meduzavpn.com/download/openwrt/Packages). Leave extra space for dependencies and updates. It fits an x86 box, a router with extroot, USB or NAND storage — not a 16 MB flash. Routers without room for it can still run a static daemon from a USB stick or an extroot.

### Static daemons (any Linux router, no opkg needed)

| Processor | Download |
|---|---|
| arm64 (aarch64) | [meduzavpn-router-arm64.tar.gz](https://www.meduzavpn.com/download/router-arm64) |
| armv7 | [meduzavpn-router-arm.tar.gz](https://www.meduzavpn.com/download/router-arm) |
| mips (big-endian, softfloat) | [meduzavpn-router-mips.tar.gz](https://www.meduzavpn.com/download/router-mips) |
| mipsel (little-endian, softfloat) | [meduzavpn-router-mipsle.tar.gz](https://www.meduzavpn.com/download/router-mipsle) |

Each archive holds `meduzavpnd` (the daemon with every engine), `meduzavpn` (the command line) and `meduzavpnd-lite` (the same daemon without the ULTRA, Xray and Hysteria cores, for boards where 35 MB is too much — it says so when asked for those protocols). Checksums for all router files are in [`routers-SHA256SUMS`](https://meduzavpn-builds.fra1.digitaloceanspaces.com/latest/routers-SHA256SUMS).

### Televisions

| Device | How |
|---|---|
| Android TV, Google TV, Fire TV | The Android app, from [Google Play](https://play.google.com/store/apps/details?id=app.meduzavpn) or the [APK](https://meduzavpn.com/download/android). Every screen works with the remote; sign in with the on-screen keyboard or confirm from your phone. |
| Apple TV | 1.2.98 (385) live · 1.2.99 (386) submitted to App Store review |
| Any television, via the router | Install MeduzaVPN on the router above; the television needs nothing. |

## Protocols

MeduzaVPN clients offer protocols supported by the selected platform and service, including **MeduzaVPN**, **MeduzaVPN ULTRA**, **WireGuard**, **OpenVPN**, **VLESS**, **VLESS 2.0 (XHTTP + REALITY)**, **Hysteria 2**, **Xray/V2Ray**, **Shadowsocks**, **Outline**, **SOCKS5**, and **SoftEther**. System IKEv2/IPsec support depends on the operating system.

New VPN selections prefer **MeduzaVPN ULTRA** when the platform and service support it; an explicitly saved choice is preserved.

ULTRA's graphical client integration is available on **iOS, Android, macOS and, since 188, Windows** when enabled in the release. A build does not gain ULTRA merely by sharing the application version. The Linux desktop app offers ULTRA through the `meduzavpnd` service, which carries the engine and the pinned signing keys; it requires the corresponding release configuration and device enrollment. A CLI on macOS or Windows controls the installed application rather than supplying a separate VPN engine.

---

## Install on Linux

### Install from our apt / dnf repository (recommended)

**Repository snapshot checked 30 December 2026: 1.2.99-386.** The GUI is available for x86-64; the CLI and service are available for x86-64 and ARM64. Both apt/dnf repositories and [direct packages](#downloads) are current.

The apt/dnf repositories resolve dependencies and integrate with system updates. Repository metadata is signed; RPM packages are also signed individually. Install the signing key before adding a repository.

<details open>
<summary><b>Debian · Ubuntu</b></summary>

```bash
curl -fsSL https://meduzavpn-builds.fra1.digitaloceanspaces.com/repo/meduzavpn-archive-keyring.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/meduzavpn.gpg

echo "deb [signed-by=/usr/share/keyrings/meduzavpn.gpg] https://meduzavpn-builds.fra1.digitaloceanspaces.com/repo/deb stable main" \
  | sudo tee /etc/apt/sources.list.d/meduzavpn.list

sudo apt update
sudo apt install meduzavpn-desktop   # GUI with the service included
sudo apt install meduzavpn           # a server: command line and service only

# Already installed? Update the packages you use:
sudo apt install --only-upgrade meduzavpn-desktop  # GUI with its service
# CLI/service only: sudo apt install --only-upgrade meduzavpn
```
</details>

<details open>
<summary><b>Fedora · CentOS · RHEL</b></summary>

```bash
sudo rpm --import https://meduzavpn-builds.fra1.digitaloceanspaces.com/repo/meduzavpn-archive-keyring.asc

sudo tee /etc/yum.repos.d/meduzavpn.repo >/dev/null <<'REPO'
[meduzavpn]
name=MeduzaVPN
baseurl=https://meduzavpn-builds.fra1.digitaloceanspaces.com/repo/rpm
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://meduzavpn-builds.fra1.digitaloceanspaces.com/repo/meduzavpn-archive-keyring.asc
REPO

# RHEL / CentOS Stream / Rocky / Alma 9: no EPEL needed (since 1.2.54-305);
# with EPEL enabled the app also gets its tray icon library
sudo dnf install meduzavpn-desktop   # the app (GUI)
sudo dnf install meduzavpn           # command line and service only

# Already installed? Update the packages you use:
sudo dnf upgrade --refresh meduzavpn-desktop      # GUI with its service
# CLI/service only: sudo dnf upgrade --refresh meduzavpn
```
</details>

<details>
<summary><b>Anything else</b> — Arch, openSUSE, NixOS, Alpine, a container</summary>

```bash
curl -fsSLO https://meduzavpn-builds.fra1.digitaloceanspaces.com/latest/meduzavpn-linux-amd64.tar.gz
mkdir meduzavpn-install
tar xzf meduzavpn-linux-amd64.tar.gz -C meduzavpn-install --strip-components=1
cd meduzavpn-install
sudo ./install.sh        # and ./uninstall.sh when you want it gone
```

The tarball carries compiled binaries, a systemd unit, an installer and an uninstaller — **not
source code**.
</details>

> [!NOTE]
> The desktop package enables its daemon so the GUI can communicate with it; a VPN connection still requires account setup and a connection request. The headless `meduzavpn` package leaves the service disabled. For headless use, start it when ready: `sudo systemctl enable --now meduzavpnd`. Choose either the desktop or headless package; installing headless core explicitly replaces the standalone desktop package.

---

## <a id="downloads"></a>Downloads

Everything below is also on **[meduzavpn.com](https://meduzavpn.com)**.

**Channel status checked 30 December 2026:** Direct website downloads, signed APT/DNF Linux repositories, OpenWrt feeds, and GitHub Releases serve **1.2.99 (386)**; iOS, macOS, and Apple TV **1.2.99 (386)** are submitted to App Store Review (`WAITING_FOR_REVIEW`; `1.2.98 (385)` live on iOS & Apple TV, `1.2.97 (384)` on macOS); Android **1.2.99 (386)** is live via direct APK and committed to Google Play `production` (14 localized release notes).

### Applications and testing

| Platform / channel | Current release | Download |
|---|---|---|
| iOS public store | 1.2.98 (385) live · 1.2.99 (386) in App Store review | [App Store](https://apps.apple.com/us/app/meduzavpn/id6755959724) |
| macOS public store | 1.2.97 (384) live · 1.2.99 (386) via direct DMG & CLI and in Mac App Store review | [Mac App Store](https://apps.apple.com/app/meduzavpn/id6755959724) |
| iOS beta | 1.2.95 (382), available in TestFlight | App Store / direct download |
| macOS beta | 1.2.95 (382), available in TestFlight and direct DMG & CLI | App Store / direct download |
| Android public store | 1.2.99 (386) committed to production (14 locales) & live via direct APK | [Google Play](https://play.google.com/store/apps/details?id=app.meduzavpn) |
| Apple TV | 1.2.98 (385) live · 1.2.99 (386) submitted to App Store review | TestFlight / App Store |
| macOS direct installer | 1.2.99 (386) | [Signed, notarized DMG](https://meduzavpn.com/download/macos) |
| Android direct installer | 1.2.99 (386); also Android TV and Fire TV | [Release-signed APK](https://meduzavpn.com/download/android) |
| Windows graphical app | 1.2.99 (386) | [Windows installer](https://meduzavpn.com/download/windows) |
| Linux graphical app | 1.2.99-386, x86-64 | [DEB](https://meduzavpn.com/download/linux-desktop-deb) · [RPM](https://meduzavpn.com/download/linux-desktop-rpm) |

### Command line and Linux service

| Platform | Current release | Download |
|---|---|---|
| Linux CLI + daemon | 1.2.99-386 | [DEB](https://meduzavpn.com/download/linux-deb) · [RPM](https://meduzavpn.com/download/linux-rpm) · [tar.gz](https://meduzavpn.com/download/linux-tar) |
| macOS CLI | 1.2.99-386 | [Universal archive](https://meduzavpn.com/download/cli-macos) |
| Windows CLI | 1.2.99-386 | [Windows archive](https://meduzavpn.com/download/cli-windows) |

Versioned files and signed SHA-256 checksums are listed in the [release manifest](https://meduzavpn-builds.fra1.digitaloceanspaces.com/builds/1.2.99-386/release.json). Downloads are hosted in DigitalOcean Spaces. Website download links stay stable between releases.

> [!IMPORTANT]
> The Linux graphical `meduzavpn-desktop` package is standalone and includes its daemon. Install it on a desktop, or choose `meduzavpn` for a headless CLI/service installation.

---

## The command line

The same `meduzavpn` binary on all three desktop systems. One invocation brings up any VPN on
your account, with no configuration file needed:

```bash
meduzavpn login --qr                          # scan the code with the phone app
meduzavpn list                                # your VPNs, the protocols, the settings in force
meduzavpn connect --protocol vless2 --wait
meduzavpn status
meduzavpn disconnect
```

Every setting resolves **flag → environment → config file → what the server's profile says**,
`--json` works everywhere for scripts, and the exit codes tell *not signed in* apart from *no
daemon* from *the server refused*.

On Linux the tunnel belongs to the `meduzavpnd` service. On macOS and Windows it belongs to the
application, and the command line drives it over a local socket — turn the command-line
interface on in the app's settings first.

---

## Verifying what you downloaded

The [release manifest](https://meduzavpn-builds.fra1.digitaloceanspaces.com/builds/1.2.99-386/release.json) records each installer, CLI and router package with its source revision, size and SHA-256 digest. Verify the signed checksum file before checking a download:

```bash
curl -fsSL https://meduzavpn-builds.fra1.digitaloceanspaces.com/repo/meduzavpn-archive-keyring.asc | gpg --import
curl -fsSLO https://meduzavpn-builds.fra1.digitaloceanspaces.com/builds/1.2.99-386/SHA256SUMS
curl -fsSLO https://meduzavpn-builds.fra1.digitaloceanspaces.com/builds/1.2.99-386/SHA256SUMS.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

Packages in the repositories are covered by a signature chain rooted in our key, and each RPM
is signed individually as well:

```
MeduzaVPN Package Signing <packages@meduzavpn.com>
B53E 4BF4 D6EF A6F0 E2B7  EF7B 4843 39BB 9BE9 9052
```

---

## Documentation, Protocols & Platform Guides

### VPN Protocols Supported
- **[MeduzaVPN ULTRA](https://www.meduzavpn.com/protocols/meduza-ultra)** — Automatic recovery, per-device credentials and multi-exit routing on supported clients
- **[MeduzaVPN mode](https://www.meduzavpn.com/protocols/meduza)** — WireGuard core with additional header protection
- **[VLESS](https://www.meduzavpn.com/protocols/vless)** (`VLESS` & `VLESS-2` Reality) · **[Hysteria 2](https://www.meduzavpn.com/protocols/hysteria)** (`QUIC` / `UDP`) · **[WireGuard](https://www.meduzavpn.com/protocols/wireguard)**
- **[OpenVPN](https://www.meduzavpn.com/protocols/openvpn)** (`UDP` / `TCP`) · **[IKEv2 / IPsec](https://www.meduzavpn.com/protocols/ikev2)** · **[Shadowsocks](https://www.meduzavpn.com/protocols/shadowsocks)** · **[Xray](https://www.meduzavpn.com/protocols/xray)** · **[V2Ray](https://www.meduzavpn.com/protocols/v2ray)** · **[SOCKS5](https://www.meduzavpn.com/protocols/socks5)**

### Platforms & Devices
- **Desktop:** [Windows](https://www.meduzavpn.com/devices/windows) · [macOS](https://www.meduzavpn.com/devices/mac) · [Linux (GUI & CLI, apt/dnf)](https://www.meduzavpn.com/devices/linux)
- **Mobile:** [iPhone](https://www.meduzavpn.com/devices/iphone) · [iPad](https://www.meduzavpn.com/devices/ipad) · [Android](https://www.meduzavpn.com/devices/android)
- **Routers & Smart TV:** [OpenWrt / LuCI & MikroTik Routers](https://www.meduzavpn.com/devices/router) · [Android TV & Google TV](https://www.meduzavpn.com/devices/android-tv) · [Fire TV](https://www.meduzavpn.com/devices/fire-tv) · [Apple TV (tvOS)](https://www.meduzavpn.com/devices/apple-tv)

### Plans & Core Features
- **[PERSONAL VPN](https://www.meduzavpn.com/personal)** (Dedicated personal VPN server & static IP) · **[SHARED VPN](https://www.meduzavpn.com/shared)** · **[FREE VPN](https://www.meduzavpn.com/free)** · **[MeduzaVPN Business & OpenAPI](https://www.meduzavpn.com/business)**
- **[Available locations](https://www.meduzavpn.com/servers)** · **[Reverse VPN (Russia IP)](https://www.meduzavpn.com/reverse-vpn)** · **[Split Tunneling](https://www.meduzavpn.com/split-tunneling)** · **[Guides & Knowledge Base](https://www.meduzavpn.com/guides)**
- **Languages:** [English](https://www.meduzavpn.com/) · [Русский](https://www.meduzavpn.com/ru) · [中文](https://www.meduzavpn.com/cn) · [Deutsch](https://www.meduzavpn.com/de) · [Español](https://www.meduzavpn.com/es) · [Français](https://www.meduzavpn.com/fr) · [Italiano](https://www.meduzavpn.com/it) · [Português](https://www.meduzavpn.com/pt) · [العربية](https://www.meduzavpn.com/ar) · [Türkçe](https://www.meduzavpn.com/tr) · [Bahasa Indonesia](https://www.meduzavpn.com/id) · [اردو](https://www.meduzavpn.com/ur)

---

<p align="center">
  <sub>
    MeduzaVPN is operated by IPFB LLC · <a href="https://meduzavpn.com">meduzavpn.com</a> ·
    <a href="https://meduzavpn.com/support">Support</a><br>
    This repository contains compiled builds only — no source code is published here.
  </sub>
</p>
