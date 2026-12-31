# Prueba en vivo de LP concentrado

**Actualizado:** 31/12/2026 22:14 UTC · **41.4 días de datos** · 128 lecturas · huecos: 504

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,599.30 (-7.6% desde el inicio) · mitad/mitad sin LP: -3.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 309.94 $ | -2.48% (-20%/año) | -0.01% (-0%/año) |
| ±5% | tras 24 h | 78% | 3 | 209.28 $ | +5.00% (+54%/año) | -1.74% (-14%/año) |
| ±10% | al salir | 98% | 4 | 197.95 $ | +1.34% (+12%/año) | +2.22% (+21%/año) |
| ±10% | tras 24 h | 86% | 3 | 160.44 $ | +1.85% (+18%/año) | +0.83% (+8%/año) |
| ±20% | al salir | 100% | 1 | 103.75 $ | -0.69% (-6%/año) | +0.89% (+8%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.35 $ | -3.48% (-27%/año) | +0.20% (+2%/año) |

## BASE ETH 0.05
Precio 1,603.93 (-7.3% desde el inicio) · mitad/mitad sin LP: -3.66%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 332.91 $ | +2.88% (+28%/año) | -0.01% (-0%/año) |
| ±5% | tras 24 h | 68% | 5 | 201.63 $ | -0.46% (-4%/año) | -1.70% (-14%/año) |
| ±10% | al salir | 97% | 4 | 199.29 $ | +2.25% (+22%/año) | +1.95% (+19%/año) |
| ±10% | tras 24 h | 90% | 3 | 136.49 $ | +1.61% (+15%/año) | -2.50% (-20%/año) |
| ±20% | al salir | 100% | 1 | 104.64 $ | -0.32% (-3%/año) | +0.58% (+5%/año) |
| ±20% | tras 24 h | 97% | 1 | 82.55 $ | -3.23% (-25%/año) | -0.10% (-1%/año) |

## ARB ETH 0.05
Precio 1,603.62 (-7.3% desde el inicio) · mitad/mitad sin LP: -3.67%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 258.12 $ | -4.17% (-31%/año) | -6.03% (-42%/año) |
| ±5% | tras 24 h | 68% | 5 | 148.73 $ | -5.63% (-40%/año) | -6.53% (-45%/año) |
| ±10% | al salir | 97% | 4 | 151.08 $ | -2.75% (-22%/año) | -2.46% (-20%/año) |
| ±10% | tras 24 h | 86% | 3 | 113.57 $ | -2.57% (-20%/año) | -3.98% (-30%/año) |
| ±20% | al salir | 100% | 1 | 81.52 $ | -2.55% (-20%/año) | -1.63% (-13%/año) |
| ±20% | tras 24 h | 97% | 1 | 68.62 $ | -4.74% (-35%/año) | -1.43% (-12%/año) |

## ARB BTC 0.05
Precio 49,571.79 (-19.3% desde el inicio) · mitad/mitad sin LP: -9.64%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 11 | 175.55 $ | -18.94% (-84%/año) | -3.30% (-26%/año) |
| ±5% | tras 24 h | 77% | 4 | 116.79 $ | -13.71% (-73%/año) | -9.18% (-57%/año) |
| ±10% | al salir | 96% | 5 | 101.71 $ | -16.58% (-80%/año) | -5.28% (-38%/año) |
| ±10% | tras 24 h | 88% | 3 | 73.04 $ | -15.45% (-77%/año) | -6.91% (-47%/año) |
| ±20% | al salir | 99% | 1 | 62.04 $ | -8.53% (-54%/año) | -2.89% (-23%/año) |
| ±20% | tras 24 h | 94% | 1 | 39.03 $ | -20.51% (-87%/año) | -2.87% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
