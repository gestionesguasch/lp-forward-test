# Prueba en vivo de LP concentrado

**Actualizado:** 26/12/2026 16:36 UTC · **36.2 días de datos** · 108 lecturas · huecos: 424

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,576.27 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.48%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 295.12 $ | -4.50% (-37%/año) | +1.58% (+17%/año) |
| ±5% | tras 24 h | 76% | 3 | 195.20 $ | +3.16% (+37%/año) | +0.10% (+1%/año) |
| ±10% | al salir | 97% | 4 | 189.35 $ | -0.27% (-3%/año) | +3.10% (+36%/año) |
| ±10% | tras 24 h | 84% | 3 | 151.91 $ | +0.39% (+4%/año) | +1.71% (+19%/año) |
| ±20% | al salir | 100% | 1 | 99.30 $ | -1.39% (-13%/año) | +1.36% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.91 $ | -4.15% (-35%/año) | +0.67% (+7%/año) |

## BASE ETH 0.05
Precio 1,573.82 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.53%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 312.90 $ | +0.14% (+1%/año) | +1.68% (+18%/año) |
| ±5% | tras 24 h | 65% | 5 | 185.12 $ | -2.41% (-22%/año) | -0.47% (-5%/año) |
| ±10% | al salir | 97% | 4 | 188.86 $ | +0.27% (+3%/año) | +2.84% (+33%/año) |
| ±10% | tras 24 h | 88% | 3 | 126.26 $ | -0.10% (-1%/año) | -1.61% (-15%/año) |
| ±20% | al salir | 100% | 1 | 99.33 $ | -1.18% (-11%/año) | +1.04% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 77.29 $ | -4.04% (-34%/año) | +0.33% (+3%/año) |

## ARB ETH 0.05
Precio 1,573.73 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.54%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 243.36 $ | -6.34% (-48%/año) | -4.09% (-34%/año) |
| ±5% | tras 24 h | 65% | 5 | 136.38 $ | -7.15% (-53%/año) | -5.00% (-40%/año) |
| ±10% | al salir | 97% | 4 | 143.17 $ | -4.42% (-37%/año) | -1.39% (-13%/año) |
| ±10% | tras 24 h | 84% | 3 | 105.74 $ | -4.10% (-34%/año) | -2.93% (-26%/año) |
| ±20% | al salir | 100% | 1 | 77.35 $ | -3.29% (-29%/año) | -1.07% (-10%/año) |
| ±20% | tras 24 h | 96% | 1 | 64.47 $ | -5.42% (-43%/año) | -0.89% (-9%/año) |

## ARB BTC 0.05
Precio 49,279.88 (-19.8% desde el inicio) · mitad/mitad sin LP: -9.88%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 165.56 $ | -20.18% (-90%/año) | -1.61% (-15%/año) |
| ±5% | tras 24 h | 76% | 3 | 107.45 $ | -14.02% (-78%/año) | -7.30% (-53%/año) |
| ±10% | al salir | 96% | 5 | 96.35 $ | -17.36% (-85%/año) | -4.37% (-36%/año) |
| ±10% | tras 24 h | 87% | 3 | 67.60 $ | -16.24% (-83%/año) | -5.99% (-46%/año) |
| ±20% | al salir | 99% | 1 | 59.03 $ | -9.11% (-62%/año) | -2.48% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.72 $ | -20.78% (-90%/año) | -2.38% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
