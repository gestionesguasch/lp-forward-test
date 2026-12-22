# Prueba en vivo de LP concentrado

**Actualizado:** 22/12/2026 20:33 UTC · **32.3 días de datos** · 92 lecturas · huecos: 360

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,501.28 (-13.3% desde el inicio) · mitad/mitad sin LP: -6.64%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 280.63 $ | -6.69% (-54%/año) | +1.49% (+18%/año) |
| ±5% | tras 24 h | 73% | 3 | 178.93 $ | -1.38% (-15%/año) | -0.19% (-2%/año) |
| ±10% | al salir | 97% | 3 | 181.09 $ | -1.28% (-13%/año) | +3.14% (+42%/año) |
| ±10% | tras 24 h | 82% | 3 | 143.58 $ | -3.21% (-31%/año) | +1.55% (+19%/año) |
| ±20% | al salir | 100% | 1 | 94.94 $ | -3.05% (-30%/año) | +1.28% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 72.57 $ | -5.73% (-49%/año) | +0.59% (+7%/año) |

## BASE ETH 0.05
Precio 1,501.38 (-13.2% desde el inicio) · mitad/mitad sin LP: -6.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 293.03 $ | -2.50% (-25%/año) | +1.25% (+15%/año) |
| ±5% | tras 24 h | 61% | 5 | 165.17 $ | -6.61% (-54%/año) | -0.98% (-10%/año) |
| ±10% | al salir | 97% | 3 | 178.82 $ | -1.03% (-11%/año) | +2.68% (+35%/año) |
| ±10% | tras 24 h | 87% | 3 | 115.56 $ | -3.60% (-34%/año) | -1.90% (-19%/año) |
| ±20% | al salir | 100% | 1 | 93.78 $ | -2.92% (-28%/año) | +0.89% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 71.77 $ | -5.66% (-48%/año) | +0.19% (+2%/año) |

## ARB ETH 0.05
Precio 1,501.46 (-13.2% desde el inicio) · mitad/mitad sin LP: -6.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 229.76 $ | -8.30% (-62%/año) | -3.99% (-37%/año) |
| ±5% | tras 24 h | 61% | 5 | 122.51 $ | -10.65% (-72%/año) | -4.96% (-44%/año) |
| ±10% | al salir | 97% | 3 | 136.21 $ | -5.40% (-47%/año) | -1.30% (-14%/año) |
| ±10% | tras 24 h | 82% | 3 | 98.27 $ | -7.43% (-58%/año) | -2.92% (-28%/año) |
| ±20% | al salir | 100% | 1 | 73.37 $ | -4.88% (-43%/año) | -1.06% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 60.52 $ | -6.86% (-55%/año) | -0.88% (-10%/año) |

## ARB BTC 0.05
Precio 46,349.40 (-24.5% desde el inicio) · mitad/mitad sin LP: -12.27%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 155.94 $ | -22.58% (-94%/año) | -1.61% (-17%/año) |
| ±5% | tras 24 h | 77% | 3 | 100.09 $ | -16.19% (-86%/año) | -7.17% (-57%/año) |
| ±10% | al salir | 96% | 4 | 91.13 $ | -18.54% (-90%/año) | -4.36% (-40%/año) |
| ±10% | tras 24 h | 89% | 2 | 63.83 $ | -16.98% (-88%/año) | -5.86% (-49%/año) |
| ±20% | al salir | 99% | 1 | 56.02 $ | -12.79% (-79%/año) | -2.52% (-25%/año) |
| ±20% | tras 24 h | 95% | 1 | 33.97 $ | -21.88% (-94%/año) | -2.41% (-24%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
