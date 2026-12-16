# Confronto dei protocolli · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Confronto dei protocolli](https://www.meduzavpn.com/it/benchmarks) · [JSON](summary.json) · [Misurazioni](trials.json)

In questa prova su Linux, WireGuard ha registrato il tempo mediano più breve per la prima risposta. ULTRA v1 ha ottenuto la velocità mediana più alta nel download di 1 MiB e il tempo mediano di ripresa più breve.

Con il 2% di perdita, WireGuard ha superato una volta il limite di 10 s. In queste condizioni gli intervalli al 95% delle velocità mediane di ULTRA e MeduzaVPN si sovrappongono. Resta incerto se uno dei due abbia un vantaggio costante. Test interno di laboratorio su trasferimenti brevi. Reti mobili, cambi di Wi-Fi e download lunghi possono dare risultati diversi. Non abbiamo misurato la velocità di picco.

Mostriamo le mediane delle fasi riuscite. Le parentesi quadre racchiudono il 50% centrale delle velocità. Per la ripresa indichiamo anche il p95. I limiti erano rispettivamente di 10, 15 e 8 secondi.

## Perdita di pacchetti 0%

| Modalità | Completati | Prima risposta (ms) | Download (Mbps) | Ripresa (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Perdita di pacchetti 0.5%

| Modalità | Completati | Prima risposta (ms) | Download (Mbps) | Ripresa (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Perdita di pacchetti 2%

| Modalità | Completati | Prima risposta (ms) | Download (Mbps) | Ripresa (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Metodo

Su un unico host Linux abbiamo testato ogni modalità 30 volte per livello di perdita, in ordine casuale. In ciascuna direzione abbiamo aggiunto 10 ms di ritardo, un limite di 100 Mbps e perdite indipendenti.

La prima risposta comprende l’avvio di un nuovo tunnel e la ricezione dell’eco TCP. Abbiamo verificato ogni byte del download da 1 MiB. Dopo 500 ms di interruzione del traffico in uscita abbiamo misurato il tempo dalla riapertura alla ricezione di entrambe le eco sulla stessa connessione.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

[Ripresa dopo una caduta · CSV](thresholds.csv) · [Linux · ARM · MIPS · x86-64 · JSON](architectures.json)
