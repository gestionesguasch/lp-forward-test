# Prueba en vivo de LP concentrado

**Actualizado:** 30/11/2026 23:38 UTC · **10.5 días de datos** · 34 lecturas · huecos: 128

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,667.00 (-3.7% desde el inicio) · mitad/mitad sin LP: -1.86%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 56.63 $ | -0.56% (-18%/año) | -1.06% (-31%/año) |
| ±5% | tras 24 h | 76% | 0 | 41.46 $ | +1.42% (+63%/año) | -1.46% (-40%/año) |
| ±10% | al salir | 100% | 0 | 32.46 $ | +0.86% (+35%/año) | -0.58% (-18%/año) |
| ±10% | tras 24 h | 100% | 0 | 32.46 $ | +0.86% (+35%/año) | -0.58% (-18%/año) |
| ±20% | al salir | 100% | 0 | 17.93 $ | -0.43% (-14%/año) | -0.29% (-9%/año) |
| ±20% | tras 24 h | 100% | 0 | 17.93 $ | -0.43% (-14%/año) | -0.29% (-9%/año) |

## BASE ETH 0.05
Precio 1,666.24 (-3.7% desde el inicio) · mitad/mitad sin LP: -1.86%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 52.77 $ | -0.64% (-20%/año) | -1.48% (-41%/año) |
| ±5% | tras 24 h | 76% | 0 | 39.04 $ | +1.27% (+55%/año) | -1.88% (-48%/año) |
| ±10% | al salir | 100% | 0 | 30.61 $ | +0.79% (+31%/año) | -0.91% (-27%/año) |
| ±10% | tras 24 h | 100% | 0 | 30.61 $ | +0.79% (+31%/año) | -0.91% (-27%/año) |
| ±20% | al salir | 100% | 0 | 16.40 $ | -0.46% (-15%/año) | -0.35% (-11%/año) |
| ±20% | tras 24 h | 100% | 0 | 16.40 $ | -0.46% (-15%/año) | -0.35% (-11%/año) |

## ARB ETH 0.05
Precio 1,666.30 (-3.7% desde el inicio) · mitad/mitad sin LP: -1.86%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 53.69 $ | -0.56% (-18%/año) | -1.41% (-39%/año) |
| ±5% | tras 24 h | 76% | 0 | 40.51 $ | +1.41% (+63%/año) | -1.76% (-46%/año) |
| ±10% | al salir | 100% | 0 | 31.06 $ | +0.83% (+33%/año) | -0.88% (-26%/año) |
| ±10% | tras 24 h | 100% | 0 | 31.06 $ | +0.83% (+33%/año) | -0.88% (-26%/año) |
| ±20% | al salir | 100% | 0 | 16.65 $ | -0.44% (-14%/año) | -0.33% (-11%/año) |
| ±20% | tras 24 h | 100% | 0 | 16.65 $ | -0.44% (-14%/año) | -0.33% (-11%/año) |

## ARB BTC 0.05
Precio 59,722.80 (-2.8% desde el inicio) · mitad/mitad sin LP: -1.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 34.54 $ | -1.38% (-38%/año) | -1.46% (-40%/año) |
| ±5% | tras 24 h | 91% | 0 | 29.49 $ | +1.13% (+48%/año) | -1.52% (-41%/año) |
| ±10% | al salir | 100% | 0 | 19.26 $ | +0.30% (+11%/año) | -0.61% (-19%/año) |
| ±10% | tras 24 h | 100% | 0 | 19.26 $ | +0.30% (+11%/año) | -0.61% (-19%/año) |
| ±20% | al salir | 100% | 0 | 10.30 $ | -0.50% (-16%/año) | -0.20% (-7%/año) |
| ±20% | tras 24 h | 100% | 0 | 10.30 $ | -0.50% (-16%/año) | -0.20% (-7%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
