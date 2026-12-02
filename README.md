# Prueba en vivo de LP concentrado

**Actualizado:** 02/12/2026 11:00 UTC · **11.9 días de datos** · 36 lecturas · huecos: 136

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,666.61 (-3.7% desde el inicio) · mitad/mitad sin LP: -1.87%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 62.23 $ | -0.02% (-0%/año) | -1.22% (-31%/año) |
| ±5% | tras 24 h | 79% | 0 | 47.21 $ | +1.97% (+82%/año) | -1.72% (-41%/año) |
| ±10% | al salir | 100% | 0 | 35.45 $ | +1.14% (+41%/año) | -0.65% (-18%/año) |
| ±10% | tras 24 h | 100% | 0 | 35.45 $ | +1.14% (+41%/año) | -0.65% (-18%/año) |
| ±20% | al salir | 100% | 0 | 19.58 $ | -0.28% (-8%/año) | -0.32% (-9%/año) |
| ±20% | tras 24 h | 100% | 0 | 19.58 $ | -0.28% (-8%/año) | -0.32% (-9%/año) |

## BASE ETH 0.05
Precio 1,663.43 (-3.9% desde el inicio) · mitad/mitad sin LP: -1.94%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 57.93 $ | -0.22% (-6%/año) | -1.73% (-41%/año) |
| ±5% | tras 24 h | 79% | 0 | 44.29 $ | +1.65% (+65%/año) | -2.15% (-48%/año) |
| ±10% | al salir | 100% | 0 | 33.34 $ | +0.95% (+33%/año) | -1.13% (-29%/año) |
| ±10% | tras 24 h | 100% | 0 | 33.34 $ | +0.95% (+33%/año) | -1.13% (-29%/año) |
| ±20% | al salir | 100% | 0 | 17.87 $ | -0.41% (-12%/año) | -0.40% (-12%/año) |
| ±20% | tras 24 h | 100% | 0 | 17.87 $ | -0.41% (-12%/año) | -0.40% (-12%/año) |

## ARB ETH 0.05
Precio 1,663.41 (-3.9% desde el inicio) · mitad/mitad sin LP: -1.94%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 58.88 $ | -0.14% (-4%/año) | -1.66% (-40%/año) |
| ±5% | tras 24 h | 79% | 0 | 45.79 $ | +1.79% (+72%/año) | -2.01% (-46%/año) |
| ±10% | al salir | 100% | 0 | 33.81 $ | +0.99% (+35%/año) | -1.10% (-29%/año) |
| ±10% | tras 24 h | 100% | 0 | 33.81 $ | +0.99% (+35%/año) | -1.10% (-29%/año) |
| ±20% | al salir | 100% | 0 | 18.12 $ | -0.39% (-11%/año) | -0.38% (-11%/año) |
| ±20% | tras 24 h | 100% | 0 | 18.12 $ | -0.39% (-11%/año) | -0.38% (-11%/año) |

## ARB BTC 0.05
Precio 59,589.74 (-3.0% desde el inicio) · mitad/mitad sin LP: -1.49%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 98% | 2 | 37.97 $ | -1.22% (-31%/año) | -1.82% (-43%/año) |
| ±5% | tras 24 h | 92% | 0 | 32.92 $ | +1.30% (+49%/año) | -1.89% (-44%/año) |
| ±10% | al salir | 100% | 0 | 21.06 $ | +0.34% (+11%/año) | -0.80% (-22%/año) |
| ±10% | tras 24 h | 100% | 0 | 21.06 $ | +0.34% (+11%/año) | -0.80% (-22%/año) |
| ±20% | al salir | 100% | 0 | 11.26 $ | -0.53% (-15%/año) | -0.29% (-8%/año) |
| ±20% | tras 24 h | 100% | 0 | 11.26 $ | -0.53% (-15%/año) | -0.29% (-8%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
