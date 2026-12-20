# Prueba en vivo de LP concentrado

**Actualizado:** 20/12/2026 04:47 UTC · **29.7 días de datos** · 81 lecturas · huecos: 316

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,545.01 (-10.8% desde el inicio) · mitad/mitad sin LP: -5.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 269.92 $ | -4.65% (-44%/año) | +1.47% (+20%/año) |
| ±5% | tras 24 h | 73% | 3 | 169.63 $ | -0.33% (-4%/año) | -0.29% (-3%/año) |
| ±10% | al salir | 97% | 3 | 174.85 $ | -1.30% (-15%/año) | +3.04% (+45%/año) |
| ±10% | tras 24 h | 81% | 3 | 137.39 $ | -2.07% (-23%/año) | +1.40% (+19%/año) |
| ±20% | al salir | 100% | 1 | 91.71 $ | -2.58% (-28%/año) | +1.20% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.35 $ | -5.31% (-49%/año) | +0.51% (+6%/año) |

## BASE ETH 0.05
Precio 1,547.03 (-10.6% desde el inicio) · mitad/mitad sin LP: -5.31%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 279.45 $ | -0.63% (-7%/año) | +0.84% (+11%/año) |
| ±5% | tras 24 h | 59% | 5 | 152.61 $ | -6.23% (-55%/año) | -1.40% (-16%/año) |
| ±10% | al salir | 97% | 3 | 171.49 $ | -1.17% (-13%/año) | +2.49% (+35%/año) |
| ±10% | tras 24 h | 86% | 3 | 108.10 $ | -2.68% (-28%/año) | -2.14% (-23%/año) |
| ±20% | al salir | 100% | 1 | 89.91 $ | -2.49% (-27%/año) | +0.77% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 67.93 $ | -5.30% (-49%/año) | +0.07% (+1%/año) |

## ARB ETH 0.05
Precio 1,546.79 (-10.6% desde el inicio) · mitad/mitad sin LP: -5.31%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 220.23 $ | -6.22% (-55%/año) | -4.04% (-40%/año) |
| ±5% | tras 24 h | 59% | 5 | 113.59 $ | -9.98% (-73%/año) | -5.06% (-47%/año) |
| ±10% | al salir | 97% | 3 | 130.93 $ | -5.36% (-49%/año) | -1.31% (-15%/año) |
| ±10% | tras 24 h | 81% | 3 | 92.85 $ | -6.22% (-55%/año) | -2.98% (-31%/año) |
| ±20% | al salir | 100% | 1 | 70.49 $ | -4.35% (-42%/año) | -1.09% (-13%/año) |
| ±20% | tras 24 h | 96% | 1 | 57.65 $ | -6.42% (-56%/año) | -0.91% (-11%/año) |

## ARB BTC 0.05
Precio 46,444.97 (-24.4% desde el inicio) · mitad/mitad sin LP: -12.19%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 149.81 $ | -23.09% (-96%/año) | -1.66% (-19%/año) |
| ±5% | tras 24 h | 75% | 3 | 93.64 $ | -16.74% (-89%/año) | -7.22% (-60%/año) |
| ±10% | al salir | 95% | 4 | 87.78 $ | -18.82% (-92%/año) | -4.39% (-42%/año) |
| ±10% | tras 24 h | 88% | 2 | 60.46 $ | -17.28% (-90%/año) | -5.89% (-53%/año) |
| ±20% | al salir | 99% | 1 | 54.15 $ | -12.85% (-82%/año) | -2.48% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.24 $ | -22.01% (-95%/año) | -2.42% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
