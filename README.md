# Prueba en vivo de LP concentrado

**Actualizado:** 23/12/2026 00:44 UTC · **32.5 días de datos** · 93 lecturas · huecos: 364

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,530.79 (-11.6% desde el inicio) · mitad/mitad sin LP: -5.79%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 283.59 $ | -5.89% (-49%/año) | +1.60% (+20%/año) |
| ±5% | tras 24 h | 73% | 3 | 182.07 $ | +0.36% (+4%/año) | -0.07% (-1%/año) |
| ±10% | al salir | 97% | 3 | 182.72 $ | -0.66% (-7%/año) | +3.20% (+42%/año) |
| ±10% | tras 24 h | 82% | 3 | 145.18 $ | -1.82% (-19%/año) | +1.61% (+20%/año) |
| ±20% | al salir | 100% | 1 | 95.78 $ | -2.41% (-24%/año) | +1.31% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 73.40 $ | -5.12% (-45%/año) | +0.62% (+7%/año) |

## BASE ETH 0.05
Precio 1,534.63 (-11.3% desde el inicio) · mitad/mitad sin LP: -5.66%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 296.82 $ | -1.57% (-16%/año) | +1.38% (+17%/año) |
| ±5% | tras 24 h | 62% | 5 | 168.82 $ | -4.97% (-44%/año) | -0.85% (-9%/año) |
| ±10% | al salir | 97% | 3 | 180.74 $ | -0.36% (-4%/año) | +2.75% (+36%/año) |
| ±10% | tras 24 h | 87% | 3 | 117.52 $ | -2.14% (-22%/año) | -1.83% (-19%/año) |
| ±20% | al salir | 100% | 1 | 94.80 $ | -2.20% (-22%/año) | +0.93% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 72.78 $ | -4.99% (-44%/año) | +0.23% (+3%/año) |

## ARB ETH 0.05
Precio 1,534.63 (-11.3% desde el inicio) · mitad/mitad sin LP: -5.67%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 232.04 $ | -7.57% (-59%/año) | -3.99% (-37%/año) |
| ±5% | tras 24 h | 62% | 5 | 124.74 $ | -9.20% (-66%/año) | -4.97% (-44%/año) |
| ±10% | al salir | 97% | 3 | 137.38 $ | -4.82% (-43%/año) | -1.30% (-14%/año) |
| ±10% | tras 24 h | 82% | 3 | 99.47 $ | -5.99% (-50%/año) | -2.92% (-28%/año) |
| ±20% | al salir | 100% | 1 | 74.01 $ | -4.20% (-38%/año) | -1.06% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 61.16 $ | -6.24% (-52%/año) | -0.88% (-9%/año) |

## ARB BTC 0.05
Precio 47,571.44 (-22.5% desde el inicio) · mitad/mitad sin LP: -11.27%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 157.52 $ | -21.35% (-93%/año) | -1.73% (-18%/año) |
| ±5% | tras 24 h | 78% | 3 | 101.76 $ | -15.04% (-84%/año) | -7.29% (-57%/año) |
| ±10% | al salir | 96% | 4 | 91.99 $ | -17.87% (-89%/año) | -4.43% (-40%/año) |
| ±10% | tras 24 h | 89% | 2 | 64.71 $ | -16.49% (-87%/año) | -5.93% (-50%/año) |
| ±20% | al salir | 99% | 1 | 56.51 $ | -11.22% (-74%/año) | -2.55% (-25%/año) |
| ±20% | tras 24 h | 95% | 1 | 34.41 $ | -21.39% (-93%/año) | -2.44% (-24%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
