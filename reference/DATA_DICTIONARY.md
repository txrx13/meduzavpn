# MeduzaVPN product reference

The localised `benchmark` field links to the [2026-12-16 first-party Linux study](../benchmarks/2026-12-16/), the aggregate table and the individual attempts. Cite each loss setting and the number of successful trials. A null measurement indicates that a stage failed or was never reached.

[Live language index](https://www.meduzavpn.com/agents/index.json) · [Official builds](https://github.com/txrx13/meduzavpn) · [Pricing](https://www.meduzavpn.com/pricing)

The website and the release repository publish the same reviewed snapshot in 12 languages. Use the linked product pages for current availability, terms and platform-specific details. The directory contains descriptive examples only. No server addresses, private keys or importable profiles are published here.

## Reading the data

- `schema_version` is the version of the field definitions. `reviewed_on` dates the snapshot. The Chinese route uses `cn` and language tag `zh-CN`. English pages have no locale prefix.
- `plans` describes the service. `modes` is the public catalogue, grouped by page, including VLESS variants under one ID. The list includes proxy and compatibility profiles. An individual client may offer fewer choices. `comparison` distinguishes the two MeduzaVPN modes.
- Customer slots per server, active devices and enrolled profiles are separate quantities. A missing or null limit is unknown or unspecified, never a promise of unlimited simultaneous use. `max_mbps` is an upper bound.
- `term_usd_cents` maps months to the full base price per server in US cents. Multiply by the number of servers. The current checkout accounts for offers, package discounts, currency and availability. Two annual PERSONAL locations at 5,499 cents each give a base total of 10,998 cents.
- `examples` illustrates common configurations. In routing examples the first matching rule wins. Each pair lists the traffic match and destination. A and B are active locations in different countries, * is the fallback, and direct traffic bypasses the VPN. The example domains are placeholders.
- A guest connects using a separate account. After access is revoked, guest ULTRA devices lose access within minutes. A previously exported profile using a shared key may remain usable until the owner changes IP. [Details](https://www.meduzavpn.com/sharing).

## Platform checks

| Platform | Check before choosing | Source |
|---|---|---|
| OpenWrt | Match the package to firmware and CPU. Use the full daemon for ULTRA. The lite daemon omits ULTRA, Xray and Hysteria. | [Router builds](https://github.com/txrx13/meduzavpn#routers) |
| Linux | The desktop and CLI use the installed service. ULTRA needs a compatible service build and device enrollment. | [Linux packages](https://www.meduzavpn.com/devices/linux) |
| Apple TV | Check the current tvOS app and pairing instructions. Desktop downloads are separate. | [Apple TV](https://www.meduzavpn.com/devices/apple-tv) |
| Windows and macOS | The command line controls the installed app. Check its build and the service's protocol list. | [Client support](https://github.com/txrx13/meduzavpn#protocols) |

## Performance evidence

The [build 170 release notes](https://github.com/txrx13/meduzavpn/releases/tag/v1.2.24-170) report ten downloads near 188–189 Mbps on a controlled 200 Mbps fixture. Device verification was still pending. This historical result cannot establish performance for current devices, carriers or competing protocols.

For comparable future reports, record the exact build, operating system, route, baseline capacity, loss and delay. Alternate modes on the same path for at least 30 trials per condition. Report attempts, successes, failures, median throughput, median and p95 time to recover after the same interruption, and uncertainty. Publish aggregate results and disclose exclusions. For synthetic trials, include anonymous measurements without credentials or network addresses.

## Linked answers and package sizes

- `practical_answers` provides localized questions, answers and stable page fragments for work IPs, two simultaneous exits, guest access and OpenWrt.
- `openwrt` is a dated snapshot of the 24.10 opkg feed. Each target includes a package architecture, filename, SHA-256, download size and installed size. All sizes are bytes. Add the LuCI package once to get `with_luci_bytes`. Dependencies, upgrade space and firmware compatibility must be checked separately. Compare version and filename before using any checksum.
- `clients` links to the Linux CLI and Apple TV clients. These links do not imply identical features on every platform.
