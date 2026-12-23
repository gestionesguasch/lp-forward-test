# Prueba en vivo de LP concentrado

**Actualizado:** 23/12/2026 06:38 UTC · **32.8 días de datos** · 94 lecturas · huecos: 368

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,520.76 (-12.2% desde el inicio) · mitad/mitad sin LP: -6.08%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 284.77 $ | -5.90% (-49%/año) | +1.70% (+21%/año) |
| ±5% | tras 24 h | 73% | 3 | 183.31 $ | +0.04% (+0%/año) | +0.03% (+0%/año) |
| ±10% | al salir | 97% | 3 | 183.36 $ | -0.73% (-8%/año) | +3.25% (+43%/año) |
| ±10% | tras 24 h | 82% | 3 | 145.82 $ | -2.15% (-22%/año) | +1.66% (+20%/año) |
| ±20% | al salir | 100% | 1 | 96.11 $ | -2.56% (-25%/año) | +1.34% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 73.73 $ | -5.26% (-45%/año) | +0.64% (+7%/año) |

## BASE ETH 0.05
Precio 1,518.67 (-12.2% desde el inicio) · mitad/mitad sin LP: -6.12%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 298.22 $ | -1.64% (-17%/año) | +1.46% (+18%/año) |
| ±5% | tras 24 h | 62% | 5 | 170.16 $ | -5.39% (-46%/año) | -0.77% (-8%/año) |
| ±10% | al salir | 97% | 3 | 181.44 $ | -0.49% (-5%/año) | +2.79% (+36%/año) |
| ±10% | tras 24 h | 87% | 3 | 118.23 $ | -2.64% (-26%/año) | -1.79% (-18%/año) |
| ±20% | al salir | 100% | 1 | 95.17 $ | -2.44% (-24%/año) | +0.95% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 73.15 $ | -5.21% (-45%/año) | +0.25% (+3%/año) |

## ARB ETH 0.05
Precio 1,518.71 (-12.3% desde el inicio) · mitad/mitad sin LP: -6.13%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 232.97 $ | -7.66% (-59%/año) | -3.95% (-36%/año) |
| ±5% | tras 24 h | 62% | 5 | 125.66 $ | -9.65% (-68%/año) | -4.93% (-43%/año) |
| ±10% | al salir | 97% | 3 | 137.86 $ | -4.96% (-43%/año) | -1.28% (-13%/año) |
| ±10% | tras 24 h | 82% | 3 | 99.96 $ | -6.54% (-53%/año) | -2.90% (-28%/año) |
| ±20% | al salir | 100% | 1 | 74.27 $ | -4.45% (-40%/año) | -1.05% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 61.42 $ | -6.47% (-53%/año) | -0.87% (-9%/año) |

## ARB BTC 0.05
Precio 47,044.39 (-23.4% desde el inicio) · mitad/mitad sin LP: -11.70%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 158.14 $ | -21.69% (-93%/año) | -1.72% (-18%/año) |
| ±5% | tras 24 h | 78% | 3 | 102.42 $ | -15.33% (-84%/año) | -7.28% (-57%/año) |
| ±10% | al salir | 96% | 4 | 92.33 $ | -18.06% (-89%/año) | -4.42% (-40%/año) |
| ±10% | tras 24 h | 89% | 2 | 65.05 $ | -16.59% (-87%/año) | -5.92% (-49%/año) |
| ±20% | al salir | 99% | 1 | 56.70 $ | -11.84% (-75%/año) | -2.54% (-25%/año) |
| ±20% | tras 24 h | 95% | 1 | 34.59 $ | -21.55% (-93%/año) | -2.44% (-24%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
