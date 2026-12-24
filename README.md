# Prueba en vivo de LP concentrado

**Actualizado:** 24/12/2026 06:25 UTC · **33.8 días de datos** · 98 lecturas · huecos: 384

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,546.03 (-10.7% desde el inicio) · mitad/mitad sin LP: -5.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 287.73 $ | -5.35% (-45%/año) | +1.83% (+22%/año) |
| ±5% | tras 24 h | 74% | 3 | 186.44 $ | +1.39% (+16%/año) | +0.15% (+2%/año) |
| ±10% | al salir | 97% | 3 | 184.98 $ | -0.28% (-3%/año) | +3.32% (+42%/año) |
| ±10% | tras 24 h | 83% | 3 | 147.42 $ | -1.03% (-11%/año) | +1.72% (+20%/año) |
| ±20% | al salir | 100% | 1 | 96.95 $ | -2.04% (-20%/año) | +1.37% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 74.57 $ | -4.77% (-41%/año) | +0.68% (+8%/año) |

## BASE ETH 0.05
Precio 1,548.80 (-10.5% desde el inicio) · mitad/mitad sin LP: -5.25%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 301.71 $ | -1.00% (-10%/año) | +1.60% (+19%/año) |
| ±5% | tras 24 h | 63% | 5 | 173.50 $ | -4.09% (-36%/año) | -0.63% (-7%/año) |
| ±10% | al salir | 97% | 3 | 183.21 $ | +0.02% (+0%/año) | +2.86% (+36%/año) |
| ±10% | tras 24 h | 88% | 3 | 120.03 $ | -1.43% (-14%/año) | -1.71% (-17%/año) |
| ±20% | al salir | 100% | 1 | 96.10 $ | -1.84% (-18%/año) | +0.99% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 74.07 $ | -4.66% (-40%/año) | +0.29% (+3%/año) |

## ARB ETH 0.05
Precio 1,548.80 (-10.5% desde el inicio) · mitad/mitad sin LP: -5.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 235.76 $ | -7.11% (-55%/año) | -3.87% (-35%/año) |
| ±5% | tras 24 h | 63% | 5 | 128.39 $ | -8.45% (-61%/año) | -4.85% (-42%/año) |
| ±10% | al salir | 97% | 3 | 139.30 $ | -4.50% (-39%/año) | -1.24% (-13%/año) |
| ±10% | tras 24 h | 83% | 3 | 101.44 $ | -5.30% (-44%/año) | -2.85% (-27%/año) |
| ±20% | al salir | 100% | 1 | 75.06 $ | -3.87% (-35%/año) | -1.02% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 62.20 $ | -5.94% (-48%/año) | -0.85% (-9%/año) |

## ARB BTC 0.05
Precio 47,851.96 (-22.1% desde el inicio) · mitad/mitad sin LP: -11.04%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 159.88 $ | -20.94% (-92%/año) | -1.68% (-17%/año) |
| ±5% | tras 24 h | 78% | 3 | 104.25 $ | -14.64% (-82%/año) | -7.28% (-56%/año) |
| ±10% | al salir | 96% | 4 | 93.28 $ | -17.65% (-88%/año) | -4.40% (-39%/año) |
| ±10% | tras 24 h | 89% | 2 | 66.00 $ | -16.31% (-85%/año) | -5.92% (-48%/año) |
| ±20% | al salir | 99% | 1 | 57.23 $ | -10.82% (-71%/año) | -2.56% (-24%/año) |
| ±20% | tras 24 h | 95% | 1 | 35.08 $ | -21.24% (-92%/año) | -2.42% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
