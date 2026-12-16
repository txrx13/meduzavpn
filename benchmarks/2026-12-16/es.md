# Comparativa de protocolos · ULTRA v1 / MeduzaVPN / WireGuard

IPFB LLC · Linux · 2026-12-16 · [Comparativa de protocolos](https://www.meduzavpn.com/es/benchmarks) · [JSON](summary.json) · [Mediciones](trials.json)

En esta prueba en Linux, WireGuard obtuvo la mediana más baja de tiempo hasta la primera respuesta. ULTRA v1 registró la mayor velocidad mediana al descargar 1 MiB y el menor tiempo mediano de recuperación.

Con un 2% de pérdida, WireGuard superó una vez el límite de 10 s. Los intervalos del 95% de la velocidad mediana de ULTRA y MeduzaVPN se solapan en ese escenario. No se ha establecido una ventaja constante entre ambos. Prueba propia de laboratorio con transferencias cortas. Las redes móviles, los cambios de Wi-Fi y las descargas largas pueden dar resultados distintos. No medimos la velocidad máxima.

Se muestran las medianas de las etapas completadas. Los corchetes delimitan el 50% central de las velocidades. La recuperación incluye el p95. Los límites fueron de 10, 15 y 8 segundos, respectivamente.

## Pérdida de paquetes 0%

| Modo | Completados | Primera respuesta (ms) | Descarga (Mbps) | Recuperación (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 326.77 | 49.55 [49.41–49.63] | 393.49 / 399.98 |
| MeduzaVPN | 30/30 | 86.75 | 43.81 [43.70–43.87] | 500.60 / 504.69 |
| WireGuard | 30/30 | 81.37 | 44.44 [44.27–44.52] | 498.07 / 502.30 |

## Pérdida de paquetes 0.5%

| Modo | Completados | Primera respuesta (ms) | Descarga (Mbps) | Recuperación (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 327.04 | 48.80 [45.40–49.61] | 372.84 / 397.90 |
| MeduzaVPN | 30/30 | 86.80 | 42.11 [40.88–43.69] | 500.08 / 504.52 |
| WireGuard | 30/30 | 81.57 | 39.28 [36.42–40.73] | 497.55 / 502.52 |

## Pérdida de paquetes 2%

| Modo | Completados | Primera respuesta (ms) | Descarga (Mbps) | Recuperación (ms, p50 / p95) |
|---|---:|---:|---:|---:|
| ULTRA v1 | 30/30 | 347.88 | 41.97 [39.35–45.36] | 311.07 / 458.61 |
| MeduzaVPN | 30/30 | 87.04 | 40.61 [37.26–42.45] | 499.57 / 503.78 |
| WireGuard | 29/30 | 83.03 | 35.27 [31.49–35.96] | 496.90 / 501.20 |

## Método

Probamos cada modo 30 veces por nivel de pérdida en un mismo equipo Linux, en orden aleatorio. En cada sentido añadimos 10 ms de retardo, un límite de 100 Mbps y pérdida de paquetes independiente.

La primera respuesta incluye iniciar un túnel nuevo y recibir el eco TCP. Verificamos cada byte de la descarga de 1 MiB. Tras interrumpir el tráfico saliente durante 500 ms, medimos desde su reanudación hasta recibir ambos ecos en la misma conexión.

Linux 6.8.0-149 · BBR · MTU 1280 · Go 1.26.11

- ULTRA/1 · 1.2.95+382 · OpenSSH 9.2
- MeduzaVPN v3 · amneziawg-go 3.1.20260828
- WireGuard · Linux 1.0.0

[Recuperación tras un corte · CSV](thresholds.csv) · [Linux · ARM · MIPS · x86-64 · JSON](architectures.json)
