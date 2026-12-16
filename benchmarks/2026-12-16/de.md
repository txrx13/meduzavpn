# Protokollvergleich · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Protokollvergleich](https://www.meduzavpn.com/de/benchmarks) · [JSON](summary.json) · [Messungen](trials.json)

Im Linux-Test hatte WireGuard die kürzeste mediane Zeit bis zur ersten Antwort. ULTRA v1 erreichte beim Download von 1 MiB die höchste mediane Datenrate und die kürzeste mediane Erholungszeit.

Bei 2 % Verlust überschritt WireGuard einmal die Frist von 10 s. Die 95-%-Intervalle für den medianen Durchsatz von ULTRA und MeduzaVPN überlappen sich hier. Ein dauerhafter Vorteil gegenüber dem jeweils anderen ist damit nicht belegt. Eigener Labortest mit kurzen Übertragungen. Mobilfunk, WLAN-Wechsel und lange Downloads können andere Ergebnisse liefern. Die Spitzengeschwindigkeit wurde nicht gemessen.

Angegeben sind die Mediane erfolgreicher Schritte. Die Klammern zeigen die mittleren 50 % der Downloadraten. Bei der Erholung steht zusätzlich das 95. Perzentil. Die Zeitlimits lagen bei 10, 15 und 8 Sekunden.

## Paketverlust 0%

| Modus | Abgeschlossen | Erste Antwort (ms) | Download (Mbps) | Erholung (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Paketverlust 0.5%

| Modus | Abgeschlossen | Erste Antwort (ms) | Download (Mbps) | Erholung (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Paketverlust 2%

| Modus | Abgeschlossen | Erste Antwort (ms) | Download (Mbps) | Erholung (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Methode

Auf einem Linux-Rechner testeten wir jeden Modus pro Verluststufe 30-mal in zufälliger Reihenfolge. Je Richtung galten 10 ms zusätzliche Verzögerung, ein Limit von 100 Mbit/s und unabhängiger Paketverlust.

Die erste Antwort umfasst den Start eines neuen Tunnels bis zum TCP-Echo. Beim Download prüften wir 1 MiB byteweise. Nach 500 ms Sendepause maßen wir ab Freigabe des ausgehenden Verkehrs die Zeit bis zum Empfang beider Echos auf derselben Verbindung.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

[Erholung nach einem Ausfall · CSV](thresholds.csv) · [Linux · ARM · MIPS · x86-64 · JSON](architectures.json)
