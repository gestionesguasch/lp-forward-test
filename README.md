# Prueba en vivo de LP concentrado

**Actualizado:** 19/12/2026 23:59 UTC · **29.5 días de datos** · 80 lecturas · huecos: 312

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,561.45 (-9.8% desde el inicio) · mitad/mitad sin LP: -4.90%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 269.27 $ | -4.09% (-40%/año) | +1.43% (+19%/año) |
| ±5% | tras 24 h | 72% | 3 | 168.95 $ | +0.14% (+2%/año) | -0.30% (-4%/año) |
| ±10% | al salir | 97% | 3 | 174.50 $ | -1.22% (-14%/año) | +3.04% (+45%/año) |
| ±10% | tras 24 h | 81% | 3 | 137.05 $ | -1.55% (-18%/año) | +1.39% (+19%/año) |
| ±20% | al salir | 100% | 1 | 91.52 $ | -2.36% (-26%/año) | +1.19% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.16 $ | -5.10% (-48%/año) | +0.50% (+6%/año) |

## BASE ETH 0.05
Precio 1,564.08 (-9.6% desde el inicio) · mitad/mitad sin LP: -4.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 278.77 $ | -0.02% (-0%/año) | +0.84% (+11%/año) |
| ±5% | tras 24 h | 59% | 5 | 151.96 $ | -5.90% (-53%/año) | -1.40% (-16%/año) |
| ±10% | al salir | 97% | 3 | 171.15 $ | -1.09% (-13%/año) | +2.49% (+36%/año) |
| ±10% | tras 24 h | 87% | 2 | 108.10 $ | -2.64% (-28%/año) | -2.07% (-23%/año) |
| ±20% | al salir | 100% | 1 | 89.73 $ | -2.26% (-25%/año) | +0.77% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 67.75 $ | -5.10% (-48%/año) | +0.07% (+1%/año) |

## ARB ETH 0.05
Precio 1,564.16 (-9.6% desde el inicio) · mitad/mitad sin LP: -4.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 219.69 $ | -5.62% (-51%/año) | -4.03% (-40%/año) |
| ±5% | tras 24 h | 59% | 5 | 113.07 $ | -9.64% (-71%/año) | -5.05% (-47%/año) |
| ±10% | al salir | 97% | 3 | 130.65 $ | -5.28% (-49%/año) | -1.31% (-15%/año) |
| ±10% | tras 24 h | 81% | 3 | 92.57 $ | -5.70% (-52%/año) | -2.98% (-31%/año) |
| ±20% | al salir | 100% | 1 | 70.34 $ | -4.12% (-41%/año) | -1.09% (-13%/año) |
| ±20% | tras 24 h | 96% | 1 | 57.50 $ | -6.22% (-55%/año) | -0.91% (-11%/año) |

## ARB BTC 0.05
Precio 47,106.84 (-23.3% desde el inicio) · mitad/mitad sin LP: -11.65%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 10 | 149.47 $ | -22.50% (-96%/año) | -1.59% (-18%/año) |
| ±5% | tras 24 h | 75% | 3 | 93.28 $ | -16.20% (-89%/año) | -7.15% (-60%/año) |
| ±10% | al salir | 95% | 4 | 87.59 $ | -18.50% (-92%/año) | -4.35% (-42%/año) |
| ±10% | tras 24 h | 88% | 2 | 60.27 $ | -17.05% (-90%/año) | -5.86% (-53%/año) |
| ±20% | al salir | 99% | 1 | 54.04 $ | -12.02% (-80%/año) | -2.47% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.15 $ | -21.77% (-95%/año) | -2.40% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
