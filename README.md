# Prueba en vivo de LP concentrado

**Actualizado:** 08/12/2026 01:50 UTC · **17.6 días de datos** · 49 lecturas · huecos: 188

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,431.29 (-17.3% desde el inicio) · mitad/mitad sin LP: -8.66%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 6 | 217.90 $ | -3.85% (-56%/año) | +2.90% (+81%/año) |
| ±5% | tras 24 h | 69% | 2 | 127.06 $ | -4.47% (-61%/año) | +1.01% (+23%/año) |
| ±10% | al salir | 95% | 3 | 142.69 $ | -6.98% (-78%/año) | +3.76% (+115%/año) |
| ±10% | tras 24 h | 84% | 1 | 112.66 $ | -2.51% (-41%/año) | +2.77% (+76%/año) |
| ±20% | al salir | 99% | 1 | 75.06 $ | -6.77% (-77%/año) | +1.54% (+37%/año) |
| ±20% | tras 24 h | 93% | 1 | 52.76 $ | -9.37% (-87%/año) | +0.86% (+19%/año) |

## BASE ETH 0.05
Precio 1,429.81 (-17.4% desde el inicio) · mitad/mitad sin LP: -8.69%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 7 | 209.46 $ | -5.51% (-69%/año) | +1.34% (+32%/año) |
| ±5% | tras 24 h | 66% | 2 | 117.77 $ | -5.32% (-68%/año) | +0.11% (+2%/año) |
| ±10% | al salir | 95% | 3 | 133.79 $ | -7.42% (-80%/año) | +2.77% (+76%/año) |
| ±10% | tras 24 h | 83% | 2 | 73.22 $ | -7.42% (-80%/año) | -1.76% (-31%/año) |
| ±20% | al salir | 99% | 1 | 70.01 $ | -7.08% (-78%/año) | +0.83% (+19%/año) |
| ±20% | tras 24 h | 93% | 1 | 48.16 $ | -9.68% (-88%/año) | +0.13% (+3%/año) |

## ARB ETH 0.05
Precio 1,429.89 (-17.4% desde el inicio) · mitad/mitad sin LP: -8.69%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 7 | 149.81 $ | -11.22% (-92%/año) | -4.01% (-57%/año) |
| ±5% | tras 24 h | 66% | 2 | 87.29 $ | -8.36% (-84%/año) | -2.84% (-45%/año) |
| ±10% | al salir | 95% | 3 | 93.25 $ | -11.49% (-92%/año) | -1.20% (-22%/año) |
| ±10% | tras 24 h | 84% | 1 | 70.68 $ | -6.52% (-75%/año) | -1.69% (-30%/año) |
| ±20% | al salir | 99% | 1 | 49.92 $ | -9.01% (-86%/año) | -1.16% (-22%/año) |
| ±20% | tras 24 h | 93% | 1 | 37.19 $ | -10.83% (-91%/año) | -0.93% (-18%/año) |

## ARB BTC 0.05
Precio 46,802.50 (-23.8% desde el inicio) · mitad/mitad sin LP: -11.90%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 116.72 $ | -19.22% (-99%/año) | -0.43% (-9%/año) |
| ±5% | tras 24 h | 69% | 3 | 62.39 $ | -19.53% (-99%/año) | -6.31% (-74%/año) |
| ±10% | al salir | 96% | 2 | 68.30 $ | -15.30% (-97%/año) | -3.59% (-53%/año) |
| ±10% | tras 24 h | 83% | 2 | 40.83 $ | -19.10% (-99%/año) | -5.86% (-71%/año) |
| ±20% | al salir | 98% | 1 | 42.30 $ | -13.58% (-95%/año) | -2.20% (-37%/año) |
| ±20% | tras 24 h | 90% | 1 | 21.37 $ | -22.96% (-100%/año) | -2.18% (-37%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
