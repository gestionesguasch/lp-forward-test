# Prueba en vivo de LP concentrado

**Actualizado:** 20/12/2026 19:39 UTC · **30.3 días de datos** · 84 lecturas · huecos: 328

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,551.24 (-10.4% desde el inicio) · mitad/mitad sin LP: -5.20%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 272.68 $ | -4.12% (-40%/año) | +1.62% (+21%/año) |
| ±5% | tras 24 h | 73% | 3 | 172.52 $ | +0.18% (+2%/año) | -0.17% (-2%/año) |
| ±10% | al salir | 97% | 3 | 176.35 $ | -1.10% (-12%/año) | +3.10% (+44%/año) |
| ±10% | tras 24 h | 81% | 3 | 138.88 $ | -1.71% (-19%/año) | +1.48% (+19%/año) |
| ±20% | al salir | 100% | 1 | 92.48 $ | -2.41% (-25%/año) | +1.25% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.12 $ | -5.15% (-47%/año) | +0.56% (+7%/año) |

## BASE ETH 0.05
Precio 1,551.62 (-10.3% desde el inicio) · mitad/mitad sin LP: -5.17%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 284.15 $ | +0.04% (+0%/año) | +1.17% (+15%/año) |
| ±5% | tras 24 h | 60% | 5 | 157.04 $ | -5.67% (-50%/año) | -1.09% (-12%/año) |
| ±10% | al salir | 97% | 3 | 173.83 $ | -0.90% (-10%/año) | +2.65% (+37%/año) |
| ±10% | tras 24 h | 86% | 3 | 110.48 $ | -2.30% (-24%/año) | -1.97% (-21%/año) |
| ±20% | al salir | 100% | 1 | 91.15 $ | -2.30% (-24%/año) | +0.86% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.16 $ | -5.12% (-47%/año) | +0.15% (+2%/año) |

## ARB ETH 0.05
Precio 1,551.61 (-10.3% desde el inicio) · mitad/mitad sin LP: -5.17%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 222.74 $ | -5.77% (-51%/año) | -3.92% (-38%/año) |
| ±5% | tras 24 h | 60% | 5 | 116.01 $ | -9.62% (-70%/año) | -4.94% (-46%/año) |
| ±10% | al salir | 97% | 3 | 132.19 $ | -5.19% (-47%/año) | -1.25% (-14%/año) |
| ±10% | tras 24 h | 81% | 3 | 94.15 $ | -5.93% (-52%/año) | -2.91% (-30%/año) |
| ±20% | al salir | 100% | 1 | 71.18 $ | -4.21% (-40%/año) | -1.06% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 58.34 $ | -6.29% (-54%/año) | -0.88% (-10%/año) |

## ARB BTC 0.05
Precio 46,848.90 (-23.7% desde el inicio) · mitad/mitad sin LP: -11.86%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 151.32 $ | -22.54% (-95%/año) | -1.54% (-17%/año) |
| ±5% | tras 24 h | 76% | 3 | 95.22 $ | -16.21% (-88%/año) | -7.09% (-59%/año) |
| ±10% | al salir | 95% | 4 | 88.60 $ | -18.52% (-92%/año) | -4.32% (-41%/año) |
| ±10% | tras 24 h | 88% | 2 | 61.29 $ | -17.03% (-89%/año) | -5.82% (-51%/año) |
| ±20% | al salir | 99% | 1 | 54.61 $ | -12.29% (-79%/año) | -2.44% (-26%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.67 $ | -21.81% (-95%/año) | -2.39% (-25%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
