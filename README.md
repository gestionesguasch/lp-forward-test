# Prueba en vivo de LP concentrado

**Actualizado:** 20/12/2026 15:47 UTC · **30.1 días de datos** · 83 lecturas · huecos: 324

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,530.75 (-11.6% desde el inicio) · mitad/mitad sin LP: -5.79%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 272.29 $ | -5.05% (-47%/año) | +1.67% (+22%/año) |
| ±5% | tras 24 h | 73% | 3 | 172.11 $ | -0.64% (-7%/año) | -0.12% (-1%/año) |
| ±10% | al salir | 97% | 3 | 176.13 $ | -1.32% (-15%/año) | +3.13% (+45%/año) |
| ±10% | tras 24 h | 81% | 3 | 138.66 $ | -2.47% (-26%/año) | +1.51% (+20%/año) |
| ±20% | al salir | 100% | 1 | 92.37 $ | -2.75% (-29%/año) | +1.26% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.01 $ | -5.46% (-49%/año) | +0.57% (+7%/año) |

## BASE ETH 0.05
Precio 1,531.28 (-11.5% desde el inicio) · mitad/mitad sin LP: -5.76%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 283.63 $ | -0.95% (-11%/año) | +1.21% (+16%/año) |
| ±5% | tras 24 h | 60% | 5 | 156.55 $ | -6.30% (-55%/año) | -1.05% (-12%/año) |
| ±10% | al salir | 97% | 3 | 173.57 $ | -1.11% (-13%/año) | +2.67% (+38%/año) |
| ±10% | tras 24 h | 86% | 3 | 110.22 $ | -2.99% (-31%/año) | -1.95% (-21%/año) |
| ±20% | al salir | 100% | 1 | 91.01 $ | -2.63% (-28%/año) | +0.87% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.02 $ | -5.42% (-49%/año) | +0.16% (+2%/año) |

## ARB ETH 0.05
Precio 1,531.62 (-11.5% desde el inicio) · mitad/mitad sin LP: -5.75%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 222.32 $ | -6.68% (-57%/año) | -3.88% (-38%/año) |
| ±5% | tras 24 h | 60% | 5 | 115.60 $ | -10.21% (-73%/año) | -4.90% (-46%/año) |
| ±10% | al salir | 97% | 3 | 131.98 $ | -5.39% (-49%/año) | -1.23% (-14%/año) |
| ±10% | tras 24 h | 81% | 3 | 93.93 $ | -6.65% (-57%/año) | -2.89% (-30%/año) |
| ±20% | al salir | 100% | 1 | 71.06 $ | -4.54% (-43%/año) | -1.04% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 58.22 $ | -6.58% (-56%/año) | -0.86% (-10%/año) |

## ARB BTC 0.05
Precio 46,368.14 (-24.5% desde el inicio) · mitad/mitad sin LP: -12.25%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 151.09 $ | -23.05% (-96%/año) | -1.53% (-17%/año) |
| ±5% | tras 24 h | 76% | 3 | 94.98 $ | -16.68% (-89%/año) | -7.08% (-59%/año) |
| ±10% | al salir | 95% | 4 | 88.48 $ | -18.80% (-92%/año) | -4.32% (-41%/año) |
| ±10% | tras 24 h | 88% | 2 | 61.16 $ | -17.24% (-90%/año) | -5.82% (-52%/año) |
| ±20% | al salir | 99% | 1 | 54.54 $ | -12.91% (-81%/año) | -2.44% (-26%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.60 $ | -22.01% (-95%/año) | -2.39% (-25%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
