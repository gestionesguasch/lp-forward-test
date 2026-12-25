# Prueba en vivo de LP concentrado

**Actualizado:** 25/12/2026 19:27 UTC · **35.3 días de datos** · 104 lecturas · huecos: 408

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,572.88 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.57%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 293.45 $ | -4.76% (-40%/año) | +1.61% (+18%/año) |
| ±5% | tras 24 h | 75% | 3 | 193.32 $ | +2.89% (+34%/año) | +0.14% (+1%/año) |
| ±10% | al salir | 97% | 3 | 188.54 $ | +0.24% (+2%/año) | +3.32% (+40%/año) |
| ±10% | tras 24 h | 84% | 3 | 150.95 $ | +0.19% (+2%/año) | +1.72% (+19%/año) |
| ±20% | al salir | 100% | 1 | 98.79 $ | -1.48% (-14%/año) | +1.37% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.41 $ | -4.24% (-36%/año) | +0.68% (+7%/año) |

## BASE ETH 0.05
Precio 1,574.63 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.51%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 310.17 $ | -0.10% (-1%/año) | +1.55% (+17%/año) |
| ±5% | tras 24 h | 65% | 5 | 182.51 $ | -2.66% (-24%/año) | -0.59% (-6%/año) |
| ±10% | al salir | 97% | 4 | 187.43 $ | +0.16% (+2%/año) | +2.77% (+33%/año) |
| ±10% | tras 24 h | 88% | 3 | 124.86 $ | -0.22% (-2%/año) | -1.68% (-16%/año) |
| ±20% | al salir | 100% | 1 | 98.61 $ | -1.24% (-12%/año) | +1.01% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.56 $ | -4.10% (-35%/año) | +0.30% (+3%/año) |

## ARB ETH 0.05
Precio 1,574.80 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.50%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 241.41 $ | -6.51% (-50%/año) | -4.15% (-36%/año) |
| ±5% | tras 24 h | 65% | 5 | 134.46 $ | -7.33% (-54%/año) | -5.07% (-42%/año) |
| ±10% | al salir | 97% | 4 | 142.13 $ | -4.49% (-38%/año) | -1.45% (-14%/año) |
| ±10% | tras 24 h | 84% | 3 | 104.70 $ | -4.18% (-36%/año) | -2.97% (-27%/año) |
| ±20% | al salir | 100% | 1 | 76.80 $ | -3.33% (-30%/año) | -1.09% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 63.92 $ | -5.46% (-44%/año) | -0.91% (-9%/año) |

## ARB BTC 0.05
Precio 49,394.90 (-19.6% desde el inicio) · mitad/mitad sin LP: -9.79%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 164.17 $ | -20.22% (-90%/año) | -1.61% (-15%/año) |
| ±5% | tras 24 h | 77% | 3 | 107.10 $ | -14.05% (-79%/año) | -7.30% (-54%/año) |
| ±10% | al salir | 96% | 5 | 95.61 $ | -17.34% (-86%/año) | -4.39% (-37%/año) |
| ±10% | tras 24 h | 87% | 2 | 67.24 $ | -16.12% (-84%/año) | -5.93% (-47%/año) |
| ±20% | al salir | 99% | 1 | 58.61 $ | -9.04% (-62%/año) | -2.45% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.34 $ | -20.80% (-91%/año) | -2.38% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
