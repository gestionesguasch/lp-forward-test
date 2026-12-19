# Prueba en vivo de LP concentrado

**Actualizado:** 19/12/2026 18:20 UTC · **29.3 días de datos** · 78 lecturas · huecos: 304

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,538.95 (-11.1% desde el inicio) · mitad/mitad sin LP: -5.55%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 268.72 $ | -5.03% (-47%/año) | +1.44% (+20%/año) |
| ±5% | tras 24 h | 73% | 2 | 168.75 $ | +0.14% (+2%/año) | -0.13% (-2%/año) |
| ±10% | al salir | 97% | 3 | 174.20 $ | -1.42% (-16%/año) | +3.05% (+45%/año) |
| ±10% | tras 24 h | 81% | 2 | 137.05 $ | -1.39% (-16%/año) | +1.58% (+22%/año) |
| ±20% | al salir | 100% | 1 | 91.37 $ | -2.71% (-29%/año) | +1.19% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.01 $ | -5.43% (-50%/año) | +0.50% (+6%/año) |

## BASE ETH 0.05
Precio 1,537.79 (-11.1% desde el inicio) · mitad/mitad sin LP: -5.57%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 278.18 $ | -1.18% (-14%/año) | +0.87% (+11%/año) |
| ±5% | tras 24 h | 58% | 5 | 151.41 $ | -6.61% (-57%/año) | -1.37% (-16%/año) |
| ±10% | al salir | 97% | 3 | 170.86 $ | -1.31% (-15%/año) | +2.51% (+36%/año) |
| ±10% | tras 24 h | 87% | 2 | 108.10 $ | -2.64% (-28%/año) | -2.07% (-23%/año) |
| ±20% | al salir | 100% | 1 | 89.58 $ | -2.67% (-29%/año) | +0.78% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 67.60 $ | -5.46% (-50%/año) | +0.08% (+1%/año) |

## ARB ETH 0.05
Precio 1,537.87 (-11.1% desde el inicio) · mitad/mitad sin LP: -5.57%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 219.18 $ | -6.71% (-58%/año) | -4.00% (-40%/año) |
| ±5% | tras 24 h | 58% | 5 | 112.59 $ | -10.32% (-74%/año) | -5.01% (-47%/año) |
| ±10% | al salir | 97% | 3 | 130.40 $ | -5.49% (-51%/año) | -1.29% (-15%/año) |
| ±10% | tras 24 h | 81% | 2 | 92.57 $ | -5.66% (-52%/año) | -2.91% (-31%/año) |
| ±20% | al salir | 100% | 1 | 70.20 $ | -4.53% (-44%/año) | -1.08% (-13%/año) |
| ±20% | tras 24 h | 96% | 1 | 57.36 $ | -6.58% (-57%/año) | -0.90% (-11%/año) |

## ARB BTC 0.05
Precio 46,702.25 (-24.0% desde el inicio) · mitad/mitad sin LP: -11.98%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 10 | 149.21 $ | -22.89% (-96%/año) | -1.57% (-18%/año) |
| ±5% | tras 24 h | 75% | 3 | 93.00 $ | -16.56% (-90%/año) | -7.13% (-60%/año) |
| ±10% | al salir | 95% | 4 | 87.45 $ | -18.71% (-92%/año) | -4.34% (-43%/año) |
| ±10% | tras 24 h | 88% | 2 | 60.13 $ | -17.20% (-91%/año) | -5.85% (-53%/año) |
| ±20% | al salir | 99% | 1 | 53.96 $ | -12.54% (-81%/año) | -2.49% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.07 $ | -21.93% (-95%/año) | -2.40% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
