# Prueba en vivo de LP concentrado

**Actualizado:** 29/11/2026 19:12 UTC · **9.3 días de datos** · 31 lecturas · huecos: 116

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,669.53 (-3.6% desde el inicio) · mitad/mitad sin LP: -1.78%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 50.17 $ | -1.12% (-36%/año) | -1.71% (-49%/año) |
| ±5% | tras 24 h | 73% | 0 | 34.84 $ | +0.88% (+41%/año) | -2.13% (-57%/año) |
| ±10% | al salir | 100% | 0 | 29.01 $ | +0.61% (+27%/año) | -0.95% (-31%/año) |
| ±10% | tras 24 h | 100% | 0 | 29.01 $ | +0.61% (+27%/año) | -0.95% (-31%/año) |
| ±20% | al salir | 100% | 0 | 16.02 $ | -0.53% (-19%/año) | -0.50% (-18%/año) |
| ±20% | tras 24 h | 100% | 0 | 16.02 $ | -0.53% (-19%/año) | -0.50% (-18%/año) |

## BASE ETH 0.05
Precio 1,670.88 (-3.5% desde el inicio) · mitad/mitad sin LP: -1.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 47.71 $ | -0.99% (-32%/año) | -1.95% (-54%/año) |
| ±5% | tras 24 h | 73% | 0 | 33.89 $ | +0.99% (+47%/año) | -2.37% (-61%/año) |
| ±10% | al salir | 100% | 0 | 27.92 $ | +0.71% (+32%/año) | -1.17% (-37%/año) |
| ±10% | tras 24 h | 100% | 0 | 27.92 $ | +0.71% (+32%/año) | -1.17% (-37%/año) |
| ±20% | al salir | 100% | 0 | 14.96 $ | -0.44% (-16%/año) | -0.51% (-18%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.96 $ | -0.44% (-16%/año) | -0.51% (-18%/año) |

## ARB ETH 0.05
Precio 1,670.82 (-3.5% desde el inicio) · mitad/mitad sin LP: -1.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 48.61 $ | -0.92% (-31%/año) | -1.88% (-53%/año) |
| ±5% | tras 24 h | 73% | 0 | 35.34 $ | +1.13% (+55%/año) | -2.24% (-59%/año) |
| ±10% | al salir | 100% | 0 | 28.37 $ | +0.74% (+34%/año) | -1.14% (-36%/año) |
| ±10% | tras 24 h | 100% | 0 | 28.37 $ | +0.74% (+34%/año) | -1.14% (-36%/año) |
| ±20% | al salir | 100% | 0 | 15.20 $ | -0.43% (-15%/año) | -0.49% (-18%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.20 $ | -0.43% (-15%/año) | -0.49% (-18%/año) |

## ARB BTC 0.05
Precio 60,617.69 (-1.3% desde el inicio) · mitad/mitad sin LP: -0.65%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 31.10 $ | -0.60% (-21%/año) | -1.74% (-50%/año) |
| ±5% | tras 24 h | 89% | 0 | 26.04 $ | +1.82% (+103%/año) | -1.81% (-51%/año) |
| ±10% | al salir | 100% | 0 | 17.45 $ | +1.01% (+48%/año) | -0.77% (-26%/año) |
| ±10% | tras 24 h | 100% | 0 | 17.45 $ | +1.01% (+48%/año) | -0.77% (-26%/año) |
| ±20% | al salir | 100% | 0 | 9.33 $ | +0.21% (+9%/año) | -0.27% (-10%/año) |
| ±20% | tras 24 h | 100% | 0 | 9.33 $ | +0.21% (+9%/año) | -0.27% (-10%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
