# Protokol karşılaştırması · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Protokol karşılaştırması](https://www.meduzavpn.com/tr/benchmarks) · [JSON](summary.json) · [Ölçümler](trials.json)

Bu Linux testinde ilk yanıta kadar geçen sürenin medyanı WireGuard’da en düşüktü. ULTRA v1, 1 MiB indirmede en yüksek medyan hıza ve en kısa medyan toparlanma süresine ulaştı.

%2 kayıpta WireGuard bir kez 10 saniye içinde yanıt vermedi. Bu koşulda ULTRA ve MeduzaVPN’in medyan hızları için %95 aralıkları örtüşüyor. İkisinden birinin sürekli üstün olduğu gösterilemedi. Kısa aktarımları kendi laboratuvarımızda test ettik. Mobil ağlarda, Wi-Fi değişimlerinde ve uzun indirmelerde sonuçlar değişebilir. En yüksek hızı ölçmedik.

Başarılı aşamaların medyanları gösterilir. Köşeli parantezler hızların ortadaki %50’sini kapsar. Toparlanma için p95 de verilir. Süre sınırları sırasıyla 10, 15 ve 8 saniyeydi.

## Paket kaybı 0%

| Mod | Tamamlanan | İlk yanıt (ms) | İndirme (Mbps) | Toparlanma (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Paket kaybı 0.5%

| Mod | Tamamlanan | İlk yanıt (ms) | İndirme (Mbps) | Toparlanma (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Paket kaybı 2%

| Mod | Tamamlanan | İlk yanıt (ms) | İndirme (Mbps) | Toparlanma (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Yöntem

Tek bir Linux sunucusunda her modu her kayıp düzeyinde rastgele sırayla 30 kez denedik. İki yönde de 10 ms ek gecikme, 100 Mbps sınırı ve birbirinden bağımsız paket kaybı uyguladık.

İlk yanıt süresi yeni bir tünelin başlatılmasını ve TCP yankısının alınmasını kapsar. İndirilen 1 MiB verinin her baytını doğruladık. Giden trafiği 500 ms kestik. Trafiğin yeniden açılmasından aynı bağlantıda iki yankının da alınmasına kadar geçen süreyi ölçtük.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

[Kesinti sonrası toparlanma · CSV](thresholds.csv) · [Linux · ARM · MIPS · x86-64 · JSON](architectures.json)
