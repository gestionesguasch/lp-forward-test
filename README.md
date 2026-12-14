# Prueba en vivo de LP concentrado

**Actualizado:** 14/12/2026 07:44 UTC · **23.8 días de datos** · 60 lecturas · huecos: 232

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,483.03 (-14.3% desde el inicio) · mitad/mitad sin LP: -7.17%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 241.22 $ | -2.19% (-29%/año) | +3.34% (+66%/año) |
| ±5% | tras 24 h | 73% | 2 | 147.74 $ | -1.96% (-26%/año) | +1.66% (+29%/año) |
| ±10% | al salir | 96% | 3 | 157.14 $ | -4.05% (-47%/año) | +4.11% (+85%/año) |
| ±10% | tras 24 h | 88% | 1 | 127.07 $ | +1.60% (+28%/año) | +3.11% (+60%/año) |
| ±20% | al salir | 99% | 1 | 82.54 $ | -4.69% (-52%/año) | +1.72% (+30%/año) |
| ±20% | tras 24 h | 95% | 1 | 60.21 $ | -7.35% (-69%/año) | +1.03% (+17%/año) |

## BASE ETH 0.05
Precio 1,481.90 (-14.4% desde el inicio) · mitad/mitad sin LP: -7.19%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 7 | 239.36 $ | -0.26% (-4%/año) | +2.13% (+38%/año) |
| ±5% | tras 24 h | 64% | 3 | 135.77 $ | -3.24% (-40%/año) | +0.55% (+9%/año) |
| ±10% | al salir | 96% | 3 | 148.94 $ | -4.41% (-50%/año) | +3.17% (+61%/año) |
| ±10% | tras 24 h | 87% | 2 | 88.35 $ | -4.95% (-54%/año) | -1.37% (-19%/año) |
| ±20% | al salir | 99% | 1 | 78.01 $ | -4.92% (-54%/año) | +1.05% (+17%/año) |
| ±20% | tras 24 h | 95% | 1 | 56.11 $ | -7.62% (-70%/año) | +0.35% (+5%/año) |

## ARB ETH 0.05
Precio 1,481.78 (-14.4% desde el inicio) · mitad/mitad sin LP: -7.19%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 7 | 174.35 $ | -6.65% (-65%/año) | -3.63% (-43%/año) |
| ±5% | tras 24 h | 64% | 3 | 102.29 $ | -6.60% (-65%/año) | -2.66% (-34%/año) |
| ±10% | al salir | 96% | 3 | 105.91 $ | -8.81% (-76%/año) | -1.01% (-14%/año) |
| ±10% | tras 24 h | 88% | 1 | 83.90 $ | -2.48% (-32%/año) | -1.47% (-20%/año) |
| ±20% | al salir | 99% | 1 | 56.83 $ | -6.97% (-67%/año) | -1.05% (-15%/año) |
| ±20% | tras 24 h | 95% | 1 | 44.07 $ | -8.89% (-76%/año) | -0.82% (-12%/año) |

## ARB BTC 0.05
Precio 47,381.96 (-22.9% desde el inicio) · mitad/mitad sin LP: -11.43%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 8 | 132.51 $ | -21.26% (-97%/año) | -0.81% (-12%/año) |
| ±5% | tras 24 h | 75% | 3 | 79.45 $ | -17.39% (-95%/año) | -6.25% (-63%/año) |
| ±10% | al salir | 96% | 3 | 77.81 $ | -16.94% (-94%/año) | -3.85% (-45%/año) |
| ±10% | tras 24 h | 85% | 2 | 49.73 $ | -18.03% (-95%/año) | -5.63% (-59%/año) |
| ±20% | al salir | 98% | 1 | 48.17 $ | -12.28% (-87%/año) | -2.32% (-30%/año) |
| ±20% | tras 24 h | 93% | 1 | 26.76 $ | -22.21% (-98%/año) | -2.29% (-30%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
