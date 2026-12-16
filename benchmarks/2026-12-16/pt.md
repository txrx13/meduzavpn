# Comparação de protocolos · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Comparação de protocolos](https://www.meduzavpn.com/pt/benchmarks) · [JSON](summary.json) · [Medições](trials.json)

Neste teste em Linux, o WireGuard teve a menor mediana de tempo até a primeira resposta. O ULTRA v1 teve a maior velocidade mediana no download de 1 MiB e o menor tempo mediano de recuperação.

Com perda de 2%, o WireGuard ficou sem resposta por 10 s em uma tentativa. Os intervalos de 95% da velocidade mediana de ULTRA e MeduzaVPN se sobrepõem nesse cenário. Não há evidência suficiente de vantagem consistente entre os dois. Teste próprio em laboratório com transferências curtas. Redes móveis, mudanças de Wi-Fi e downloads longos podem ter resultados diferentes. A velocidade de pico não foi medida.

Mostramos as medianas das etapas bem-sucedidas. Os colchetes delimitam os 50% centrais das velocidades. A recuperação inclui o p95. Os limites foram de 10, 15 e 8 segundos, respectivamente.

## Perda de pacotes 0%

| Modo | Concluídos | Primeira resposta (ms) | Download (Mbps) | Recuperação (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Perda de pacotes 0.5%

| Modo | Concluídos | Primeira resposta (ms) | Download (Mbps) | Recuperação (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Perda de pacotes 2%

| Modo | Concluídos | Primeira resposta (ms) | Download (Mbps) | Recuperação (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Método

Em um único servidor Linux, testamos cada modo 30 vezes por nível de perda, em ordem aleatória. Cada sentido teve 10 ms de atraso adicional, limite de 100 Mbps e perda de pacotes independente.

A primeira resposta inclui abrir um novo túnel e receber o eco TCP. O download de 1 MiB foi verificado byte a byte. Após interromper o envio por 500 ms, medimos o tempo desde a liberação até receber os dois ecos na mesma conexão.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

[Recuperação após uma queda · CSV](thresholds.csv) · [Linux · ARM · MIPS · x86-64 · JSON](architectures.json)
