# Prueba en vivo de LP concentrado

**Actualizado:** 27/12/2026 22:06 UTC · **37.4 días de datos** · 114 lecturas · huecos: 448

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,585.55 (-8.4% desde el inicio) · mitad/mitad sin LP: -4.21%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 297.49 $ | -4.02% (-33%/año) | +1.57% (+16%/año) |
| ±5% | tras 24 h | 77% | 3 | 197.86 $ | +3.62% (+42%/año) | +0.09% (+1%/año) |
| ±10% | al salir | 97% | 4 | 190.73 $ | +0.18% (+2%/año) | +3.10% (+35%/año) |
| ±10% | tras 24 h | 85% | 3 | 153.28 $ | +0.78% (+8%/año) | +1.71% (+18%/año) |
| ±20% | al salir | 100% | 1 | 100.01 $ | -1.21% (-11%/año) | +1.36% (+14%/año) |
| ±20% | tras 24 h | 97% | 1 | 77.62 $ | -3.98% (-33%/año) | +0.67% (+7%/año) |

## BASE ETH 0.05
Precio 1,586.33 (-8.3% desde el inicio) · mitad/mitad sin LP: -4.17%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 316.09 $ | +0.82% (+8%/año) | +1.70% (+18%/año) |
| ±5% | tras 24 h | 67% | 5 | 188.16 $ | -1.94% (-17%/año) | -0.43% (-4%/año) |
| ±10% | al salir | 97% | 4 | 190.52 $ | +0.85% (+9%/año) | +2.85% (+32%/año) |
| ±10% | tras 24 h | 89% | 3 | 127.89 $ | +0.37% (+4%/año) | -1.60% (-15%/año) |
| ±20% | al salir | 100% | 1 | 100.18 $ | -0.95% (-9%/año) | +1.05% (+11%/año) |
| ±20% | tras 24 h | 97% | 1 | 78.13 $ | -3.83% (-32%/año) | +0.34% (+3%/año) |

## ARB ETH 0.05
Precio 1,586.16 (-8.4% desde el inicio) · mitad/mitad sin LP: -4.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 245.66 $ | -5.78% (-44%/año) | -4.14% (-34%/año) |
| ±5% | tras 24 h | 67% | 5 | 138.65 $ | -6.76% (-49%/año) | -5.03% (-40%/año) |
| ±10% | al salir | 97% | 4 | 144.40 $ | -3.91% (-32%/año) | -1.43% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 106.96 $ | -3.65% (-30%/año) | -2.95% (-25%/año) |
| ±20% | al salir | 100% | 1 | 78.00 $ | -3.08% (-26%/año) | -1.08% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 65.12 $ | -5.23% (-41%/año) | -0.90% (-8%/año) |

## ARB BTC 0.05
Precio 49,609.98 (-19.2% desde el inicio) · mitad/mitad sin LP: -9.61%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 167.03 $ | -19.76% (-88%/año) | -1.60% (-15%/año) |
| ±5% | tras 24 h | 74% | 4 | 107.75 $ | -14.58% (-78%/año) | -7.39% (-53%/año) |
| ±10% | al salir | 96% | 5 | 97.14 $ | -17.00% (-84%/año) | -4.36% (-35%/año) |
| ±10% | tras 24 h | 87% | 3 | 68.40 $ | -15.88% (-81%/año) | -5.98% (-45%/año) |
| ±20% | al salir | 99% | 1 | 59.47 $ | -8.75% (-59%/año) | -2.48% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 37.13 $ | -20.70% (-90%/año) | -2.39% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
