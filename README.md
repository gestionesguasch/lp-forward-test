# Prueba en vivo de LP concentrado

**Actualizado:** 17/12/2026 14:40 UTC · **27.1 días de datos** · 67 lecturas · huecos: 260

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,440.80 (-16.8% desde el inicio) · mitad/mitad sin LP: -8.39%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 256.20 $ | -5.89% (-56%/año) | +2.16% (+33%/año) |
| ±5% | tras 24 h | 75% | 2 | 162.00 $ | -0.81% (-10%/año) | +0.30% (+4%/año) |
| ±10% | al salir | 97% | 3 | 166.18 $ | -4.31% (-45%/año) | +3.32% (+55%/año) |
| ±10% | tras 24 h | 83% | 2 | 131.26 $ | -2.59% (-30%/año) | +1.78% (+27%/año) |
| ±20% | al salir | 99% | 1 | 87.22 $ | -5.28% (-52%/año) | +1.33% (+19%/año) |
| ±20% | tras 24 h | 95% | 1 | 64.88 $ | -7.90% (-67%/año) | +0.64% (+9%/año) |

## BASE ETH 0.05
Precio 1,441.24 (-16.7% desde el inicio) · mitad/mitad sin LP: -8.36%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 261.91 $ | -2.47% (-29%/año) | +1.09% (+16%/año) |
| ±5% | tras 24 h | 62% | 4 | 148.29 $ | -6.89% (-62%/año) | -1.46% (-18%/año) |
| ±10% | al salir | 97% | 3 | 161.62 $ | -4.25% (-44%/año) | +2.67% (+43%/año) |
| ±10% | tras 24 h | 89% | 2 | 101.02 $ | -4.38% (-45%/año) | -1.87% (-22%/año) |
| ±20% | al salir | 99% | 1 | 84.70 $ | -5.28% (-52%/año) | +0.85% (+12%/año) |
| ±20% | tras 24 h | 95% | 1 | 62.75 $ | -7.92% (-67%/año) | +0.15% (+2%/año) |

## ARB ETH 0.05
Precio 1,441.11 (-16.7% desde el inicio) · mitad/mitad sin LP: -8.37%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 207.74 $ | -7.52% (-65%/año) | -3.39% (-37%/año) |
| ±5% | tras 24 h | 62% | 4 | 110.25 $ | -10.52% (-78%/año) | -5.02% (-50%/año) |
| ±10% | al salir | 97% | 3 | 123.87 $ | -8.07% (-68%/año) | -0.90% (-11%/año) |
| ±10% | tras 24 h | 83% | 2 | 88.13 $ | -6.67% (-61%/año) | -2.60% (-30%/año) |
| ±20% | al salir | 99% | 1 | 66.63 $ | -7.02% (-62%/año) | -0.92% (-12%/año) |
| ±20% | tras 24 h | 95% | 1 | 53.82 $ | -8.87% (-71%/año) | -0.70% (-9%/año) |

## ARB BTC 0.05
Precio 45,276.53 (-26.3% desde el inicio) · mitad/mitad sin LP: -13.14%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 142.93 $ | -23.40% (-97%/año) | -1.40% (-17%/año) |
| ±5% | tras 24 h | 73% | 3 | 86.03 $ | -18.93% (-94%/año) | -6.88% (-62%/año) |
| ±10% | al salir | 95% | 4 | 83.84 $ | -20.03% (-95%/año) | -4.22% (-44%/año) |
| ±10% | tras 24 h | 87% | 2 | 56.49 $ | -18.31% (-93%/año) | -5.76% (-55%/año) |
| ±20% | al salir | 99% | 1 | 51.94 $ | -14.67% (-88%/año) | -2.45% (-28%/año) |
| ±20% | tras 24 h | 94% | 1 | 30.21 $ | -22.77% (-97%/año) | -2.36% (-28%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
