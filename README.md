# Prueba en vivo de LP concentrado

**Actualizado:** 29/12/2026 18:46 UTC · **39.3 días de datos** · 120 lecturas · huecos: 472

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,531.14 (-11.6% desde el inicio) · mitad/mitad sin LP: -5.78%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 302.67 $ | -5.35% (-40%/año) | +1.50% (+15%/año) |
| ±5% | tras 24 h | 78% | 3 | 203.67 $ | +2.53% (+26%/año) | +0.01% (+0%/año) |
| ±10% | al salir | 97% | 4 | 193.73 $ | -1.61% (-14%/año) | +3.06% (+32%/año) |
| ±10% | tras 24 h | 85% | 3 | 156.26 $ | -0.70% (-6%/año) | +1.67% (+17%/año) |
| ±20% | al salir | 100% | 1 | 101.57 $ | -1.83% (-16%/año) | +1.34% (+13%/año) |
| ±20% | tras 24 h | 97% | 1 | 79.17 $ | -4.54% (-35%/año) | +0.65% (+6%/año) |

## BASE ETH 0.05
Precio 1,528.98 (-11.7% desde el inicio) · mitad/mitad sin LP: -5.83%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 323.23 $ | -0.62% (-6%/año) | +1.74% (+17%/año) |
| ±5% | tras 24 h | 68% | 5 | 194.96 $ | -2.54% (-21%/año) | -0.40% (-4%/año) |
| ±10% | al salir | 97% | 4 | 194.25 $ | -0.95% (-8%/año) | +2.88% (+30%/año) |
| ±10% | tras 24 h | 89% | 3 | 131.54 $ | -0.94% (-8%/año) | -1.58% (-14%/año) |
| ±20% | al salir | 100% | 1 | 102.07 $ | -1.57% (-14%/año) | +1.06% (+10%/año) |
| ±20% | tras 24 h | 97% | 1 | 80.01 $ | -4.36% (-34%/año) | +0.35% (+3%/año) |

## ARB ETH 0.05
Precio 1,529.10 (-11.7% desde el inicio) · mitad/mitad sin LP: -5.83%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 250.92 $ | -7.28% (-50%/año) | -4.23% (-33%/año) |
| ±5% | tras 24 h | 68% | 5 | 143.84 $ | -7.47% (-51%/año) | -5.13% (-39%/año) |
| ±10% | al salir | 97% | 4 | 147.22 $ | -5.69% (-42%/año) | -1.47% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 109.75 $ | -5.16% (-39%/año) | -3.00% (-25%/año) |
| ±20% | al salir | 100% | 1 | 79.48 $ | -3.75% (-30%/año) | -1.10% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 66.60 $ | -5.78% (-43%/año) | -0.93% (-8%/año) |

## ARB BTC 0.05
Precio 47,810.78 (-22.2% desde el inicio) · mitad/mitad sin LP: -11.08%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 170.66 $ | -21.36% (-89%/año) | -1.50% (-13%/año) |
| ±5% | tras 24 h | 75% | 4 | 111.61 $ | -16.68% (-82%/año) | -7.28% (-50%/año) |
| ±10% | al salir | 96% | 5 | 99.09 $ | -18.59% (-85%/año) | -4.30% (-34%/año) |
| ±10% | tras 24 h | 88% | 3 | 70.38 $ | -17.44% (-83%/año) | -5.92% (-43%/año) |
| ±20% | al salir | 99% | 1 | 60.57 $ | -10.54% (-64%/año) | -2.47% (-21%/año) |
| ±20% | tras 24 h | 96% | 1 | 38.14 $ | -20.95% (-89%/año) | -2.37% (-20%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
