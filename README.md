# Prueba en vivo de LP concentrado

**Actualizado:** 27/12/2026 12:00 UTC · **37.0 días de datos** · 112 lecturas · huecos: 440

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,597.19 (-7.7% desde el inicio) · mitad/mitad sin LP: -3.87%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 296.06 $ | -3.91% (-33%/año) | +1.59% (+17%/año) |
| ±5% | tras 24 h | 76% | 3 | 196.25 $ | +3.66% (+43%/año) | +0.12% (+1%/año) |
| ±10% | al salir | 97% | 4 | 189.90 $ | +0.47% (+5%/año) | +3.11% (+35%/año) |
| ±10% | tras 24 h | 84% | 3 | 152.45 $ | +1.00% (+10%/año) | +1.71% (+18%/año) |
| ±20% | al salir | 100% | 1 | 99.58 $ | -1.13% (-11%/año) | +1.36% (+14%/año) |
| ±20% | tras 24 h | 97% | 1 | 77.19 $ | -3.91% (-33%/año) | +0.67% (+7%/año) |

## BASE ETH 0.05
Precio 1,597.81 (-7.7% desde el inicio) · mitad/mitad sin LP: -3.84%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 314.48 $ | +0.92% (+9%/año) | +1.71% (+18%/año) |
| ±5% | tras 24 h | 66% | 5 | 186.62 $ | -1.99% (-18%/año) | -0.42% (-4%/año) |
| ±10% | al salir | 97% | 4 | 189.68 $ | +1.11% (+12%/año) | +2.86% (+32%/año) |
| ±10% | tras 24 h | 89% | 3 | 127.07 $ | +0.54% (+5%/año) | -1.60% (-15%/año) |
| ±20% | al salir | 100% | 1 | 99.75 $ | -0.87% (-8%/año) | +1.05% (+11%/año) |
| ±20% | tras 24 h | 97% | 1 | 77.70 $ | -3.77% (-32%/año) | +0.34% (+3%/año) |

## ARB ETH 0.05
Precio 1,597.44 (-7.7% desde el inicio) · mitad/mitad sin LP: -3.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 244.43 $ | -5.65% (-44%/año) | -4.09% (-34%/año) |
| ±5% | tras 24 h | 66% | 5 | 137.44 $ | -6.79% (-50%/año) | -4.99% (-40%/año) |
| ±10% | al salir | 97% | 4 | 143.75 $ | -3.65% (-31%/año) | -1.41% (-13%/año) |
| ±10% | tras 24 h | 84% | 3 | 106.31 $ | -3.43% (-29%/año) | -2.93% (-25%/año) |
| ±20% | al salir | 100% | 1 | 77.65 $ | -2.99% (-26%/año) | -1.07% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 64.78 $ | -5.17% (-41%/año) | -0.89% (-8%/año) |

## ARB BTC 0.05
Precio 49,954.44 (-18.7% desde el inicio) · mitad/mitad sin LP: -9.33%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 166.31 $ | -19.58% (-88%/año) | -1.60% (-15%/año) |
| ±5% | tras 24 h | 75% | 3 | 107.45 $ | -14.02% (-77%/año) | -7.30% (-53%/año) |
| ±10% | al salir | 96% | 5 | 96.76 $ | -16.77% (-84%/año) | -4.37% (-36%/año) |
| ±10% | tras 24 h | 87% | 3 | 68.01 $ | -15.65% (-81%/año) | -5.99% (-46%/año) |
| ±20% | al salir | 99% | 1 | 59.25 $ | -8.44% (-58%/año) | -2.50% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.93 $ | -20.68% (-90%/año) | -2.39% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
