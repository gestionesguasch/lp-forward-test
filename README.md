# Prueba en vivo de LP concentrado

**Actualizado:** 29/12/2026 03:09 UTC · **38.6 días de datos** · 118 lecturas · huecos: 464

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,573.21 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.56%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 300.85 $ | -4.01% (-32%/año) | +1.49% (+15%/año) |
| ±5% | tras 24 h | 77% | 3 | 201.64 $ | +3.73% (+41%/año) | -0.00% (-0%/año) |
| ±10% | al salir | 97% | 4 | 192.68 $ | -0.04% (-0%/año) | +3.06% (+33%/año) |
| ±10% | tras 24 h | 85% | 3 | 155.21 $ | +0.63% (+6%/año) | +1.66% (+17%/año) |
| ±20% | al salir | 100% | 1 | 101.02 $ | -1.26% (-11%/año) | +1.33% (+13%/año) |
| ±20% | tras 24 h | 97% | 1 | 78.63 $ | -4.02% (-32%/año) | +0.64% (+6%/año) |

## BASE ETH 0.05
Precio 1,574.25 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.52%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 320.96 $ | +0.96% (+9%/año) | +1.75% (+18%/año) |
| ±5% | tras 24 h | 68% | 5 | 192.80 $ | -1.64% (-14%/año) | -0.39% (-4%/año) |
| ±10% | al salir | 97% | 4 | 193.06 $ | +0.71% (+7%/año) | +2.89% (+31%/año) |
| ±10% | tras 24 h | 89% | 3 | 130.38 $ | +0.33% (+3%/año) | -1.57% (-14%/año) |
| ±20% | al salir | 100% | 1 | 101.47 $ | -0.96% (-9%/año) | +1.06% (+11%/año) |
| ±20% | tras 24 h | 97% | 1 | 79.41 $ | -3.82% (-31%/año) | +0.36% (+3%/año) |

## ARB ETH 0.05
Precio 1,574.20 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.52%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 249.12 $ | -5.75% (-43%/año) | -4.19% (-33%/año) |
| ±5% | tras 24 h | 68% | 5 | 142.06 $ | -6.57% (-47%/año) | -5.09% (-39%/año) |
| ±10% | al salir | 97% | 4 | 146.26 $ | -4.10% (-33%/año) | -1.45% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 108.80 $ | -3.78% (-31%/año) | -2.98% (-25%/año) |
| ±20% | al salir | 100% | 1 | 78.98 $ | -3.12% (-26%/año) | -1.09% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 66.09 $ | -5.25% (-40%/año) | -0.92% (-8%/año) |

## ARB BTC 0.05
Precio 48,861.14 (-20.4% desde el inicio) · mitad/mitad sin LP: -10.22%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 169.50 $ | -20.20% (-88%/año) | -1.54% (-14%/año) |
| ±5% | tras 24 h | 75% | 4 | 110.37 $ | -15.21% (-79%/año) | -7.33% (-51%/año) |
| ±10% | al salir | 96% | 5 | 98.46 $ | -17.54% (-84%/año) | -4.32% (-34%/año) |
| ±10% | tras 24 h | 88% | 3 | 69.74 $ | -16.41% (-82%/año) | -5.94% (-44%/año) |
| ±20% | al salir | 99% | 1 | 60.21 $ | -9.42% (-61%/año) | -2.46% (-21%/año) |
| ±20% | tras 24 h | 95% | 1 | 37.81 $ | -20.74% (-89%/año) | -2.38% (-20%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
