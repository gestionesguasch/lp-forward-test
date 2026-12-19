# Prueba en vivo de LP concentrado

**Actualizado:** 19/12/2026 21:33 UTC · **29.4 días de datos** · 79 lecturas · huecos: 308

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,556.71 (-10.1% desde el inicio) · mitad/mitad sin LP: -5.04%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 269.08 $ | -4.28% (-42%/año) | +1.41% (+19%/año) |
| ±5% | tras 24 h | 72% | 3 | 168.75 $ | -0.02% (-0%/año) | -0.31% (-4%/año) |
| ±10% | al salir | 97% | 3 | 174.40 $ | -1.25% (-15%/año) | +3.03% (+45%/año) |
| ±10% | tras 24 h | 81% | 2 | 137.05 $ | -1.39% (-16%/año) | +1.58% (+21%/año) |
| ±20% | al salir | 100% | 1 | 91.47 $ | -2.43% (-26%/año) | +1.19% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.11 $ | -5.17% (-48%/año) | +0.50% (+6%/año) |

## BASE ETH 0.05
Precio 1,556.68 (-10.1% desde el inicio) · mitad/mitad sin LP: -5.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 278.55 $ | -0.32% (-4%/año) | +0.83% (+11%/año) |
| ±5% | tras 24 h | 58% | 5 | 151.75 $ | -6.08% (-54%/año) | -1.41% (-16%/año) |
| ±10% | al salir | 97% | 3 | 171.04 $ | -1.14% (-13%/año) | +2.48% (+36%/año) |
| ±10% | tras 24 h | 87% | 2 | 108.10 $ | -2.64% (-28%/año) | -2.07% (-23%/año) |
| ±20% | al salir | 100% | 1 | 89.68 $ | -2.37% (-26%/año) | +0.77% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 67.69 $ | -5.20% (-48%/año) | +0.07% (+1%/año) |

## ARB ETH 0.05
Precio 1,556.59 (-10.1% desde el inicio) · mitad/mitad sin LP: -5.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 219.51 $ | -5.91% (-53%/año) | -4.04% (-40%/año) |
| ±5% | tras 24 h | 58% | 5 | 112.90 $ | -9.82% (-72%/año) | -5.05% (-47%/año) |
| ±10% | al salir | 97% | 3 | 130.56 $ | -5.33% (-49%/año) | -1.31% (-15%/año) |
| ±10% | tras 24 h | 81% | 2 | 92.57 $ | -5.66% (-51%/año) | -2.91% (-31%/año) |
| ±20% | al salir | 100% | 1 | 70.29 $ | -4.23% (-42%/año) | -1.09% (-13%/año) |
| ±20% | tras 24 h | 96% | 1 | 57.45 $ | -6.32% (-56%/año) | -0.91% (-11%/año) |

## ARB BTC 0.05
Precio 47,183.48 (-23.2% desde el inicio) · mitad/mitad sin LP: -11.59%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 10 | 149.37 $ | -22.45% (-96%/año) | -1.60% (-18%/año) |
| ±5% | tras 24 h | 75% | 3 | 93.18 $ | -16.15% (-89%/año) | -7.16% (-60%/año) |
| ±10% | al salir | 95% | 4 | 87.54 $ | -18.47% (-92%/año) | -4.36% (-43%/año) |
| ±10% | tras 24 h | 88% | 2 | 60.22 $ | -17.04% (-90%/año) | -5.86% (-53%/año) |
| ±20% | al salir | 99% | 1 | 54.01 $ | -11.93% (-79%/año) | -2.47% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.12 $ | -21.74% (-95%/año) | -2.41% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
