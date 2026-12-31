# Prueba en vivo de LP concentrado

**Actualizado:** 31/12/2026 08:20 UTC · **40.8 días de datos** · 126 lecturas · huecos: 496

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,640.37 (-5.2% desde el inicio) · mitad/mitad sin LP: -2.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 308.30 $ | -2.14% (-18%/año) | +0.34% (+3%/año) |
| ±5% | tras 24 h | 78% | 3 | 208.16 $ | +5.14% (+57%/año) | -1.36% (-12%/año) |
| ±10% | al salir | 98% | 4 | 197.00 $ | +2.31% (+23%/año) | +2.42% (+24%/año) |
| ±10% | tras 24 h | 86% | 3 | 159.50 $ | +2.59% (+26%/año) | +1.02% (+10%/año) |
| ±20% | al salir | 100% | 1 | 103.26 $ | -0.43% (-4%/año) | +1.00% (+9%/año) |
| ±20% | tras 24 h | 97% | 1 | 80.86 $ | -3.26% (-26%/año) | +0.31% (+3%/año) |

## BASE ETH 0.05
Precio 1,636.26 (-5.5% desde el inicio) · mitad/mitad sin LP: -2.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 330.62 $ | +3.04% (+31%/año) | +0.39% (+4%/año) |
| ±5% | tras 24 h | 68% | 5 | 200.18 $ | -0.58% (-5%/año) | -1.58% (-13%/año) |
| ±10% | al salir | 97% | 4 | 198.10 $ | +2.92% (+29%/año) | +2.15% (+21%/año) |
| ±10% | tras 24 h | 90% | 3 | 135.33 $ | +2.01% (+19%/año) | -2.30% (-19%/año) |
| ±20% | al salir | 100% | 1 | 104.03 $ | -0.15% (-1%/año) | +0.68% (+6%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.95 $ | -3.11% (-25%/año) | +0.01% (+0%/año) |

## ARB ETH 0.05
Precio 1,636.23 (-5.5% desde el inicio) · mitad/mitad sin LP: -2.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 256.11 $ | -3.98% (-30%/año) | -5.64% (-40%/año) |
| ±5% | tras 24 h | 68% | 5 | 147.45 $ | -5.73% (-41%/año) | -6.40% (-45%/año) |
| ±10% | al salir | 97% | 4 | 150.00 $ | -2.09% (-17%/año) | -2.25% (-18%/año) |
| ±10% | tras 24 h | 86% | 3 | 112.51 $ | -2.06% (-17%/año) | -3.77% (-29%/año) |
| ±20% | al salir | 100% | 1 | 80.95 $ | -2.35% (-19%/año) | -1.52% (-13%/año) |
| ±20% | tras 24 h | 97% | 1 | 68.06 $ | -4.61% (-34%/año) | -1.32% (-11%/año) |

## ARB BTC 0.05
Precio 50,986.49 (-17.0% desde el inicio) · mitad/mitad sin LP: -8.49%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 11 | 174.16 $ | -18.28% (-84%/año) | -2.91% (-23%/año) |
| ±5% | tras 24 h | 76% | 4 | 115.32 $ | -12.70% (-70%/año) | -8.77% (-56%/año) |
| ±10% | al salir | 96% | 5 | 100.96 $ | -15.65% (-78%/año) | -5.07% (-37%/año) |
| ±10% | tras 24 h | 88% | 3 | 72.28 $ | -14.55% (-75%/año) | -6.70% (-46%/año) |
| ±20% | al salir | 99% | 1 | 61.62 $ | -7.30% (-49%/año) | -2.78% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 38.79 $ | -20.47% (-87%/año) | -2.78% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
