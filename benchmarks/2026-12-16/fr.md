# Comparaison des protocoles · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Comparaison des protocoles](https://www.meduzavpn.com/fr/benchmarks) · [JSON](summary.json) · [Mesures](trials.json)

Dans ce test sous Linux, WireGuard a obtenu le délai médian le plus court avant la première réponse. ULTRA v1 a affiché le débit médian le plus élevé pour 1 Mio et le temps médian de reprise le plus court.

À 2 % de perte, WireGuard a dépassé une fois le délai de 10 s. Les intervalles à 95 % des débits médians d’ULTRA et de MeduzaVPN se chevauchent à ce niveau. Un avantage durable de l’un sur l’autre reste incertain. Test interne en laboratoire sur des transferts courts. Les résultats peuvent varier sur mobile, en changeant de Wi-Fi ou lors de longs téléchargements. Le débit de pointe n’a pas été mesuré.

Les valeurs sont les médianes des étapes réussies. Les crochets délimitent les 50 % centraux des débits. La reprise inclut aussi le 95e centile. Les délais limites étaient de 10, 15 et 8 secondes.

## Perte de paquets 0%

| Mode | Essais terminés | Première réponse (ms) | Téléchargement (Mbps) | Reprise (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Perte de paquets 0.5%

| Mode | Essais terminés | Première réponse (ms) | Téléchargement (Mbps) | Reprise (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Perte de paquets 2%

| Mode | Essais terminés | Première réponse (ms) | Téléchargement (Mbps) | Reprise (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Méthode

Sur une même machine Linux, nous avons testé chaque mode 30 fois par niveau de perte, dans un ordre aléatoire. Dans chaque sens, nous avons ajouté 10 ms de délai, un plafond de 100 Mbit/s et des pertes indépendantes.

La première réponse inclut le démarrage du tunnel et la réception de l’écho TCP. Nous avons vérifié chaque octet du téléchargement de 1 Mio. Après 500 ms de coupure du trafic sortant, nous avons chronométré le retour des deux échos sur la même connexion à partir du rétablissement du trafic.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

[Reprise après une coupure · CSV](thresholds.csv) · [Linux · ARM · MIPS · x86-64 · JSON](architectures.json)
