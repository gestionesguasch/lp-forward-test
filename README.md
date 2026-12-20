# Prueba en vivo de LP concentrado

**Actualizado:** 20/12/2026 10:28 UTC · **29.9 días de datos** · 82 lecturas · huecos: 320

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,549.87 (-10.5% desde el inicio) · mitad/mitad sin LP: -5.24%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 270.26 $ | -4.42% (-42%/año) | +1.50% (+20%/año) |
| ±5% | tras 24 h | 73% | 3 | 169.99 $ | -0.12% (-1%/año) | -0.26% (-3%/año) |
| ±10% | al salir | 97% | 3 | 175.03 $ | -1.24% (-14%/año) | +3.06% (+44%/año) |
| ±10% | tras 24 h | 81% | 3 | 137.58 $ | -1.88% (-21%/año) | +1.42% (+19%/año) |
| ±20% | al salir | 100% | 1 | 91.80 $ | -2.50% (-27%/año) | +1.21% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.44 $ | -5.23% (-48%/año) | +0.52% (+7%/año) |

## BASE ETH 0.05
Precio 1,548.69 (-10.5% desde el inicio) · mitad/mitad sin LP: -5.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 279.95 $ | -0.51% (-6%/año) | +0.90% (+11%/año) |
| ±5% | tras 24 h | 59% | 5 | 153.08 $ | -6.14% (-54%/año) | -1.35% (-15%/año) |
| ±10% | al salir | 97% | 3 | 171.74 $ | -1.13% (-13%/año) | +2.51% (+35%/año) |
| ±10% | tras 24 h | 86% | 3 | 108.35 $ | -2.60% (-27%/año) | -2.11% (-23%/año) |
| ±20% | al salir | 100% | 1 | 90.04 $ | -2.45% (-26%/año) | +0.79% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 68.06 $ | -5.26% (-48%/año) | +0.08% (+1%/año) |

## ARB ETH 0.05
Precio 1,548.58 (-10.5% desde el inicio) · mitad/mitad sin LP: -5.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 220.63 $ | -6.10% (-54%/año) | -4.00% (-39%/año) |
| ±5% | tras 24 h | 59% | 5 | 113.98 $ | -9.89% (-72%/año) | -5.02% (-47%/año) |
| ±10% | al salir | 97% | 3 | 131.13 $ | -5.32% (-49%/año) | -1.29% (-15%/año) |
| ±10% | tras 24 h | 81% | 3 | 93.06 $ | -6.14% (-54%/año) | -2.96% (-31%/año) |
| ±20% | al salir | 100% | 1 | 70.60 $ | -4.32% (-42%/año) | -1.08% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 57.76 $ | -6.39% (-55%/año) | -0.90% (-10%/año) |

## ARB BTC 0.05
Precio 46,376.05 (-24.5% desde el inicio) · mitad/mitad sin LP: -12.24%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 150.04 $ | -23.14% (-96%/año) | -1.64% (-18%/año) |
| ±5% | tras 24 h | 76% | 3 | 93.88 $ | -16.78% (-89%/año) | -7.19% (-60%/año) |
| ±10% | al salir | 95% | 4 | 87.91 $ | -18.85% (-92%/año) | -4.38% (-42%/año) |
| ±10% | tras 24 h | 88% | 2 | 60.59 $ | -17.29% (-90%/año) | -5.87% (-52%/año) |
| ±20% | al salir | 99% | 1 | 54.22 $ | -12.93% (-82%/año) | -2.47% (-26%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.31 $ | -22.04% (-95%/año) | -2.41% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
