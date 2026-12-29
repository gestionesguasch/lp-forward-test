# Prueba en vivo de LP concentrado

**Actualizado:** 29/12/2026 23:57 UTC · **39.5 días de datos** · 121 lecturas · huecos: 476

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,536.48 (-11.2% desde el inicio) · mitad/mitad sin LP: -5.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 302.92 $ | -5.10% (-38%/año) | +1.52% (+15%/año) |
| ±5% | tras 24 h | 78% | 3 | 203.96 $ | +2.78% (+29%/año) | +0.03% (+0%/año) |
| ±10% | al salir | 97% | 4 | 193.88 $ | -1.37% (-12%/año) | +3.08% (+32%/año) |
| ±10% | tras 24 h | 85% | 3 | 156.40 $ | -0.48% (-4%/año) | +1.68% (+17%/año) |
| ±20% | al salir | 100% | 1 | 101.64 $ | -1.73% (-15%/año) | +1.34% (+13%/año) |
| ±20% | tras 24 h | 97% | 1 | 79.25 $ | -4.45% (-34%/año) | +0.65% (+6%/año) |

## BASE ETH 0.05
Precio 1,536.20 (-11.2% desde el inicio) · mitad/mitad sin LP: -5.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 324.57 $ | -0.14% (-1%/año) | +1.86% (+19%/año) |
| ±5% | tras 24 h | 68% | 5 | 196.24 $ | -2.18% (-18%/año) | -0.28% (-3%/año) |
| ±10% | al salir | 97% | 4 | 194.94 $ | -0.57% (-5%/año) | +2.95% (+31%/año) |
| ±10% | tras 24 h | 89% | 3 | 132.23 $ | -0.62% (-6%/año) | -1.51% (-13%/año) |
| ±20% | al salir | 100% | 1 | 102.43 $ | -1.41% (-12%/año) | +1.09% (+11%/año) |
| ±20% | tras 24 h | 97% | 1 | 80.36 $ | -4.21% (-33%/año) | +0.38% (+4%/año) |

## ARB ETH 0.05
Precio 1,536.24 (-11.2% desde el inicio) · mitad/mitad sin LP: -5.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 251.28 $ | -6.92% (-48%/año) | -4.20% (-33%/año) |
| ±5% | tras 24 h | 68% | 5 | 144.19 $ | -7.21% (-50%/año) | -5.11% (-38%/año) |
| ±10% | al salir | 97% | 4 | 147.42 $ | -5.37% (-40%/año) | -1.45% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 109.94 $ | -4.88% (-37%/año) | -2.98% (-24%/año) |
| ±20% | al salir | 100% | 1 | 79.59 $ | -3.61% (-29%/año) | -1.10% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 66.70 $ | -5.67% (-42%/año) | -0.92% (-8%/año) |

## ARB BTC 0.05
Precio 48,041.23 (-21.8% desde el inicio) · mitad/mitad sin LP: -10.89%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 170.87 $ | -21.03% (-89%/año) | -1.48% (-13%/año) |
| ±5% | tras 24 h | 76% | 4 | 111.83 $ | -16.27% (-81%/año) | -7.26% (-50%/año) |
| ±10% | al salir | 96% | 5 | 99.20 $ | -18.32% (-85%/año) | -4.29% (-33%/año) |
| ±10% | tras 24 h | 88% | 3 | 70.49 $ | -17.17% (-82%/año) | -5.91% (-43%/año) |
| ±20% | al salir | 99% | 1 | 60.63 $ | -10.27% (-63%/año) | -2.46% (-21%/año) |
| ±20% | tras 24 h | 96% | 1 | 38.20 $ | -20.88% (-89%/año) | -2.37% (-20%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
