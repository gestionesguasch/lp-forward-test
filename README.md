# Prueba en vivo de LP concentrado

**Actualizado:** 21/12/2026 17:51 UTC · **31.2 días de datos** · 88 lecturas · huecos: 344

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,479.20 (-14.6% desde el inicio) · mitad/mitad sin LP: -7.28%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 275.78 $ | -7.78% (-61%/año) | +1.29% (+16%/año) |
| ±5% | tras 24 h | 74% | 3 | 176.57 $ | -2.93% (-29%/año) | -0.33% (-4%/año) |
| ±10% | al salir | 97% | 3 | 178.44 $ | -2.01% (-21%/año) | +3.01% (+41%/año) |
| ±10% | tras 24 h | 82% | 3 | 140.95 $ | -4.52% (-42%/año) | +1.41% (+18%/año) |
| ±20% | al salir | 100% | 1 | 93.57 $ | -3.67% (-35%/año) | +1.21% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 71.20 $ | -6.33% (-53%/año) | +0.52% (+6%/año) |

## BASE ETH 0.05
Precio 1,480.95 (-14.4% desde el inicio) · mitad/mitad sin LP: -7.21%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 287.68 $ | -3.60% (-35%/año) | +1.10% (+14%/año) |
| ±5% | tras 24 h | 61% | 5 | 161.37 $ | -8.01% (-62%/año) | -1.10% (-12%/año) |
| ±10% | al salir | 97% | 3 | 176.11 $ | -1.72% (-18%/año) | +2.60% (+35%/año) |
| ±10% | tras 24 h | 87% | 3 | 112.80 $ | -4.77% (-44%/año) | -2.02% (-21%/año) |
| ±20% | al salir | 100% | 1 | 92.35 $ | -3.51% (-34%/año) | +0.83% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.35 $ | -6.21% (-53%/año) | +0.13% (+1%/año) |

## ARB ETH 0.05
Precio 1,480.99 (-14.4% desde el inicio) · mitad/mitad sin LP: -7.21%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 225.64 $ | -9.26% (-68%/año) | -4.04% (-38%/año) |
| ±5% | tras 24 h | 61% | 5 | 119.62 $ | -11.92% (-77%/año) | -5.00% (-45%/año) |
| ±10% | al salir | 97% | 3 | 134.09 $ | -6.01% (-52%/año) | -1.32% (-14%/año) |
| ±10% | tras 24 h | 82% | 3 | 96.10 $ | -8.58% (-65%/año) | -2.99% (-30%/año) |
| ±20% | al salir | 100% | 1 | 72.22 $ | -5.45% (-48%/año) | -1.10% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 59.37 $ | -7.38% (-59%/año) | -0.92% (-10%/año) |

## ARB BTC 0.05
Precio 44,975.02 (-26.8% desde el inicio) · mitad/mitad sin LP: -13.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 153.48 $ | -24.69% (-96%/año) | -1.66% (-18%/año) |
| ±5% | tras 24 h | 77% | 3 | 97.50 $ | -18.24% (-90%/año) | -7.22% (-58%/año) |
| ±10% | al salir | 95% | 4 | 89.79 $ | -19.69% (-92%/año) | -4.39% (-41%/año) |
| ±10% | tras 24 h | 89% | 2 | 62.48 $ | -17.93% (-90%/año) | -5.89% (-51%/año) |
| ±20% | al salir | 99% | 1 | 55.27 $ | -14.77% (-85%/año) | -2.49% (-26%/año) |
| ±20% | tras 24 h | 94% | 1 | 33.28 $ | -22.64% (-95%/año) | -2.42% (-25%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
