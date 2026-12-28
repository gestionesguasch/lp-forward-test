# Prueba en vivo de LP concentrado

**Actualizado:** 28/12/2026 02:07 UTC · **37.6 días de datos** · 115 lecturas · huecos: 452

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,565.81 (-9.6% desde el inicio) · mitad/mitad sin LP: -4.78%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 298.15 $ | -4.50% (-36%/año) | +1.57% (+16%/año) |
| ±5% | tras 24 h | 77% | 3 | 198.61 $ | +3.23% (+36%/año) | +0.08% (+1%/año) |
| ±10% | al salir | 97% | 4 | 191.11 $ | -0.47% (-4%/año) | +3.09% (+34%/año) |
| ±10% | tras 24 h | 85% | 3 | 153.66 $ | +0.25% (+2%/año) | +1.70% (+18%/año) |
| ±20% | al salir | 100% | 1 | 100.21 $ | -1.43% (-13%/año) | +1.36% (+14%/año) |
| ±20% | tras 24 h | 97% | 1 | 77.82 $ | -4.18% (-34%/año) | +0.66% (+7%/año) |

## BASE ETH 0.05
Precio 1,564.93 (-9.6% desde el inicio) · mitad/mitad sin LP: -4.79%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 316.97 $ | +0.26% (+3%/año) | +1.68% (+18%/año) |
| ±5% | tras 24 h | 67% | 5 | 189.00 $ | -2.18% (-19%/año) | -0.44% (-4%/año) |
| ±10% | al salir | 97% | 4 | 190.98 $ | +0.17% (+2%/año) | +2.85% (+31%/año) |
| ±10% | tras 24 h | 89% | 3 | 128.34 $ | -0.13% (-1%/año) | -1.61% (-15%/año) |
| ±20% | al salir | 100% | 1 | 100.41 $ | -1.18% (-11%/año) | +1.04% (+11%/año) |
| ±20% | tras 24 h | 97% | 1 | 78.36 $ | -4.03% (-33%/año) | +0.34% (+3%/año) |

## ARB ETH 0.05
Precio 1,564.62 (-9.6% desde el inicio) · mitad/mitad sin LP: -4.80%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 246.38 $ | -6.32% (-47%/año) | -4.16% (-34%/año) |
| ±5% | tras 24 h | 67% | 5 | 139.36 $ | -7.01% (-51%/año) | -5.05% (-40%/año) |
| ±10% | al salir | 97% | 4 | 144.79 $ | -4.57% (-37%/año) | -1.44% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 107.34 $ | -4.21% (-34%/año) | -2.96% (-25%/año) |
| ±20% | al salir | 100% | 1 | 78.20 $ | -3.32% (-28%/año) | -1.09% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 65.32 $ | -5.43% (-42%/año) | -0.91% (-8%/año) |

## ARB BTC 0.05
Precio 48,733.45 (-20.6% desde el inicio) · mitad/mitad sin LP: -10.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 167.55 $ | -20.53% (-89%/año) | -1.68% (-15%/año) |
| ±5% | tras 24 h | 74% | 4 | 108.31 $ | -15.58% (-81%/año) | -7.48% (-53%/año) |
| ±10% | al salir | 96% | 5 | 97.42 $ | -17.77% (-85%/año) | -4.40% (-35%/año) |
| ±10% | tras 24 h | 87% | 3 | 68.68 $ | -16.64% (-83%/año) | -6.02% (-45%/año) |
| ±20% | al salir | 99% | 1 | 59.63 $ | -9.61% (-63%/año) | -2.53% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 37.28 $ | -20.81% (-90%/año) | -2.41% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
