# Prueba en vivo de LP concentrado

**Actualizado:** 28/12/2026 09:47 UTC · **37.9 días de datos** · 116 lecturas · huecos: 456

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,533.35 (-11.4% desde el inicio) · mitad/mitad sin LP: -5.72%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 298.97 $ | -5.62% (-43%/año) | +1.45% (+15%/año) |
| ±5% | tras 24 h | 77% | 3 | 199.52 $ | +2.21% (+23%/año) | -0.05% (-0%/año) |
| ±10% | al salir | 97% | 4 | 191.58 $ | -1.73% (-15%/año) | +3.02% (+33%/año) |
| ±10% | tras 24 h | 85% | 3 | 154.13 $ | -0.83% (-8%/año) | +1.63% (+17%/año) |
| ±20% | al salir | 100% | 1 | 100.45 $ | -1.90% (-17%/año) | +1.32% (+13%/año) |
| ±20% | tras 24 h | 97% | 1 | 78.06 $ | -4.62% (-37%/año) | +0.63% (+6%/año) |

## BASE ETH 0.05
Precio 1,536.18 (-11.2% desde el inicio) · mitad/mitad sin LP: -5.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 318.40 $ | -0.76% (-7%/año) | +1.64% (+17%/año) |
| ±5% | tras 24 h | 67% | 5 | 190.36 $ | -2.77% (-24%/año) | -0.48% (-5%/año) |
| ±10% | al salir | 97% | 4 | 191.73 $ | -0.89% (-8%/año) | +2.83% (+31%/año) |
| ±10% | tras 24 h | 89% | 3 | 129.08 $ | -0.93% (-9%/año) | -1.63% (-15%/año) |
| ±20% | al salir | 100% | 1 | 100.79 $ | -1.57% (-14%/año) | +1.03% (+10%/año) |
| ±20% | tras 24 h | 97% | 1 | 78.73 $ | -4.37% (-35%/año) | +0.33% (+3%/año) |

## ARB ETH 0.05
Precio 1,536.22 (-11.2% desde el inicio) · mitad/mitad sin LP: -5.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 247.32 $ | -7.31% (-52%/año) | -4.23% (-34%/año) |
| ±5% | tras 24 h | 67% | 5 | 140.28 $ | -7.60% (-53%/año) | -5.13% (-40%/año) |
| ±10% | al salir | 97% | 4 | 145.29 $ | -5.59% (-43%/año) | -1.48% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 107.84 $ | -5.09% (-40%/año) | -3.00% (-25%/año) |
| ±20% | al salir | 100% | 1 | 78.47 $ | -3.73% (-31%/año) | -1.11% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 65.59 $ | -5.78% (-44%/año) | -0.93% (-9%/año) |

## ARB BTC 0.05
Precio 48,292.60 (-21.4% desde el inicio) · mitad/mitad sin LP: -10.68%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 168.20 $ | -20.97% (-90%/año) | -1.65% (-15%/año) |
| ±5% | tras 24 h | 75% | 4 | 109.00 $ | -16.16% (-82%/año) | -7.44% (-53%/año) |
| ±10% | al salir | 96% | 5 | 97.77 $ | -18.18% (-86%/año) | -4.38% (-35%/año) |
| ±10% | tras 24 h | 87% | 3 | 69.04 $ | -17.05% (-83%/año) | -6.00% (-45%/año) |
| ±20% | al salir | 99% | 1 | 59.82 $ | -10.07% (-64%/año) | -2.52% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 37.46 $ | -20.89% (-90%/año) | -2.41% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
