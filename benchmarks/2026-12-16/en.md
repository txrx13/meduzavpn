# Protocol comparison · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Protocol comparison](https://www.meduzavpn.com/benchmarks) · [JSON](summary.json) · [Trials](trials.json)

In this Linux test, WireGuard had the shortest median time to first reply. ULTRA v1 had the highest median speed for a 1 MiB download and the shortest median recovery time.

At 2% loss, one WireGuard attempt exceeded the 10 s first-reply limit. The 95% intervals for median download speed overlap for ULTRA and MeduzaVPN at this loss level. A consistent lead between them remains uncertain. This first-party lab test covers short transfers. Mobile networks, changing Wi-Fi, peak speeds and long downloads can give different results.

Values are medians for successful stages. Brackets show the middle 50% of download rates. Recovery also shows p95. Deadlines were 10, 15 and 8 seconds respectively.

## Packet loss 0%

| Mode | Completed | First reply (ms) | Download (Mbps) | Recovery (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Packet loss 0.5%

| Mode | Completed | First reply (ms) | Download (Mbps) | Recovery (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Packet loss 2%

| Mode | Completed | First reply (ms) | Download (Mbps) | Recovery (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Method

On a single Linux host we tested each mode 30 times per loss level in random order. The path added 10 ms each way, with a 100 Mbps cap and independent packet loss in both directions.

First reply includes starting a fresh tunnel and receiving a TCP echo. Download measures a verified 1 MiB transfer on that stream. Recovery starts when outbound traffic resumes after a 500 ms interruption and ends when both probes return on the same stream.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

## How much does a 100 ms difference matter?

We looked at the [same 270 Linux trials](trials.json) using two criteria together. The 1 MiB transfer must reach 35 Mbps and recovery on the same connection must complete within the time shown. Each cell includes all 30 attempts, including timeouts. Recovery starts when traffic resumes after the simulated interruption.

| Loss in each direction | ULTRA v1 | MeduzaVPN | WireGuard |
|---|---:|---:|---:|
| | **500 ms → 600 ms** | **500 ms → 600 ms** | **500 ms → 600 ms** |
| 0% | 30 → 30 | 14 → 30 | 18 → 30 |
| 0.5% | 30 → 30 | 15 → 30 | 16 → 23 |
| 2% | 27 → 28 | 15 → 27 | 13 → 15 |

At 2% loss the gap between ULTRA v1 and MeduzaVPN shrinks from 12 trials to one when the recovery limit changes by 100 ms. At 600 ms their respective 95% Wilson intervals are 78.7–98.2% and 74.4–96.5%. These are exploratory thresholds chosen after data collection. The same trials contribute to multiple rows. The [Wilson intervals](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm) describe each proportion under an independent-trial assumption. Shared host conditions could increase uncertainty. These are short transfers on one host and cannot predict uptime on a phone or router.

[All 108 combinations as CSV](thresholds.csv) · Minimum download rates of 25, 35 and 45 Mbps, recovery limits of 400, 500, 600 and 1000 ms. Filter by mode and loss. Count completed attempts with download at or above the minimum and recovery at or below the maximum. Divide by 30.

## Which Linux package matches the CPU architecture?

We checked the six Linux and router tar archives in [release 1.2.95 (382)](../../releases/1.2.95-382.md). All six SHA-256 values matched the published list. All 16 ELF files matched their archive labels.

| Package | ELF files | Class | Byte order | e_machine |
|---|---:|---:|---|---:|
| Linux amd64 | 2 | 64 | Little | 62 |
| Linux arm64 | 2 | 64 | Little | 183 |
| Router arm | 3 | 32 | Little | 40 |
| Router arm64 | 3 | 64 | Little | 183 |
| Router mips | 3 | 32 | Big | 8 |
| Router mipsle | 3 | 32 | Little | 8 |

Both MIPS archives use machine code 8. Check the byte order as well as the CPU family when selecting the package. To reproduce, compare the SHA-256 for each versioned archive and read EI_CLASS, EI_DATA and e_machine from the [ELF header](https://gabi.xinuos.com/elf/02-eheader.html) of every ELF file inside. [File-level evidence and hashes](architectures.json).

This static check covers packaging only. Firmware, instruction set extensions, kernel support, installation, memory requirements and successful connections on physical devices remain untested.
