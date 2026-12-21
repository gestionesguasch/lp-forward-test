# Prueba en vivo de LP concentrado

**Actualizado:** 21/12/2026 23:58 UTC · **31.5 días de datos** · 89 lecturas · huecos: 348

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,483.51 (-14.3% desde el inicio) · mitad/mitad sin LP: -7.15%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 276.63 $ | -7.56% (-60%/año) | +1.38% (+17%/año) |
| ±5% | tras 24 h | 74% | 3 | 177.47 $ | -2.57% (-26%/año) | -0.24% (-3%/año) |
| ±10% | al salir | 97% | 3 | 178.91 $ | -1.86% (-20%/año) | +3.05% (+42%/año) |
| ±10% | tras 24 h | 82% | 3 | 141.41 $ | -4.26% (-40%/año) | +1.46% (+18%/año) |
| ±20% | al salir | 100% | 1 | 93.80 $ | -3.55% (-34%/año) | +1.23% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 71.44 $ | -6.21% (-52%/año) | +0.54% (+6%/año) |

## BASE ETH 0.05
Precio 1,486.89 (-14.1% desde el inicio) · mitad/mitad sin LP: -7.04%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 288.67 $ | -3.32% (-32%/año) | +1.19% (+15%/año) |
| ±5% | tras 24 h | 61% | 5 | 162.32 $ | -7.60% (-60%/año) | -1.01% (-11%/año) |
| ±10% | al salir | 97% | 3 | 176.61 $ | -1.54% (-16%/año) | +2.65% (+35%/año) |
| ±10% | tras 24 h | 87% | 3 | 113.31 $ | -4.45% (-41%/año) | -1.97% (-21%/año) |
| ±20% | al salir | 100% | 1 | 92.62 $ | -3.35% (-33%/año) | +0.86% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.61 $ | -6.06% (-52%/año) | +0.15% (+2%/año) |

## ARB ETH 0.05
Precio 1,486.92 (-14.1% desde el inicio) · mitad/mitad sin LP: -7.04%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 226.34 $ | -9.01% (-67%/año) | -3.97% (-37%/año) |
| ±5% | tras 24 h | 61% | 5 | 120.31 $ | -11.55% (-76%/año) | -4.93% (-44%/año) |
| ±10% | al salir | 97% | 3 | 134.45 $ | -5.85% (-50%/año) | -1.29% (-14%/año) |
| ±10% | tras 24 h | 82% | 3 | 96.47 $ | -8.26% (-63%/año) | -2.95% (-29%/año) |
| ±20% | al salir | 100% | 1 | 72.41 $ | -5.29% (-47%/año) | -1.08% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 59.56 $ | -7.24% (-58%/año) | -0.90% (-10%/año) |

## ARB BTC 0.05
Precio 45,051.93 (-26.6% desde el inicio) · mitad/mitad sin LP: -13.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 153.86 $ | -24.53% (-96%/año) | -1.62% (-17%/año) |
| ±5% | tras 24 h | 77% | 3 | 97.91 $ | -18.08% (-90%/año) | -7.18% (-58%/año) |
| ±10% | al salir | 95% | 4 | 90.00 $ | -19.61% (-92%/año) | -4.37% (-40%/año) |
| ±10% | tras 24 h | 89% | 2 | 62.69 $ | -17.85% (-90%/año) | -5.87% (-50%/año) |
| ±20% | al salir | 99% | 1 | 55.39 $ | -14.65% (-84%/año) | -2.48% (-25%/año) |
| ±20% | tras 24 h | 94% | 1 | 33.38 $ | -22.58% (-95%/año) | -2.41% (-25%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
