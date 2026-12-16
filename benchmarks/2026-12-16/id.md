# Perbandingan protokol · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Perbandingan protokol](https://www.meduzavpn.com/id/benchmarks) · [JSON](summary.json) · [Pengukuran](trials.json)

Dalam pengujian Linux ini, WireGuard mencatat median waktu respons pertama paling singkat. ULTRA v1 mencatat median kecepatan unduhan 1 MiB tertinggi dan median waktu pemulihan paling singkat.

Pada kehilangan 2%, satu percobaan WireGuard melampaui batas 10 detik. Interval 95% untuk median kecepatan ULTRA dan MeduzaVPN tumpang tindih pada kondisi ini. Keunggulan yang konsisten di antara keduanya belum terbukti. Uji internal di laboratorium ini menggunakan transfer singkat. Hasil dapat berbeda pada jaringan seluler, saat berpindah Wi-Fi, dan pada unduhan panjang. Kecepatan puncak tidak diukur.

Angka menunjukkan median tahap yang berhasil. Tanda kurung siku memuat 50% nilai kecepatan di bagian tengah. Pemulihan juga menampilkan p95. Batas waktu tiap tahap adalah 10, 15, dan 8 detik.

## Kehilangan paket 0%

| Mode | Selesai | Respons pertama (ms) | Unduhan (Mbps) | Pemulihan (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Kehilangan paket 0.5%

| Mode | Selesai | Respons pertama (ms) | Unduhan (Mbps) | Pemulihan (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Kehilangan paket 2%

| Mode | Selesai | Respons pertama (ms) | Unduhan (Mbps) | Pemulihan (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Metode

Kami menguji setiap mode 30 kali pada tiap tingkat kehilangan paket dalam urutan acak di satu host Linux. Tiap arah diberi tambahan jeda 10 ms, batas 100 Mbps, dan kehilangan paket yang independen.

Respons pertama mencakup waktu memulai terowongan baru hingga menerima balasan TCP. Setiap bita unduhan 1 MiB diverifikasi. Setelah lalu lintas keluar dihentikan selama 500 ms, waktu dihitung sejak dibuka kembali hingga kedua balasan tiba di koneksi yang sama.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

[Pemulihan setelah terputus · CSV](thresholds.csv) · [Linux · ARM · MIPS · x86-64 · JSON](architectures.json)
