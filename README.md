# Prueba en vivo de LP concentrado

**Actualizado:** 22/12/2026 14:35 UTC · **32.1 días de datos** · 91 lecturas · huecos: 356

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,474.95 (-14.8% desde el inicio) · mitad/mitad sin LP: -7.40%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 279.27 $ | -7.57% (-59%/año) | +1.50% (+18%/año) |
| ±5% | tras 24 h | 73% | 3 | 178.22 $ | -3.04% (-30%/año) | -0.16% (-2%/año) |
| ±10% | al salir | 97% | 3 | 180.35 $ | -1.92% (-20%/año) | +3.14% (+42%/año) |
| ±10% | tras 24 h | 82% | 3 | 142.84 $ | -4.55% (-41%/año) | +1.55% (+19%/año) |
| ±20% | al salir | 100% | 1 | 94.55 $ | -3.67% (-35%/año) | +1.28% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 72.18 $ | -6.33% (-52%/año) | +0.59% (+7%/año) |

## BASE ETH 0.05
Precio 1,476.34 (-14.7% desde el inicio) · mitad/mitad sin LP: -7.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 291.45 $ | -3.38% (-32%/año) | +1.23% (+15%/año) |
| ±5% | tras 24 h | 61% | 5 | 163.65 $ | -8.04% (-61%/año) | -0.99% (-11%/año) |
| ±10% | al salir | 97% | 3 | 178.02 $ | -1.64% (-17%/año) | +2.67% (+35%/año) |
| ±10% | tras 24 h | 87% | 3 | 114.75 $ | -4.79% (-43%/año) | -1.91% (-20%/año) |
| ±20% | al salir | 100% | 1 | 93.36 $ | -3.51% (-33%/año) | +0.89% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 71.35 $ | -6.21% (-52%/año) | +0.18% (+2%/año) |

## ARB ETH 0.05
Precio 1,476.34 (-14.7% desde el inicio) · mitad/mitad sin LP: -7.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 228.68 $ | -9.10% (-66%/año) | -3.96% (-37%/año) |
| ±5% | tras 24 h | 61% | 5 | 121.45 $ | -11.98% (-77%/año) | -4.94% (-44%/año) |
| ±10% | al salir | 97% | 3 | 135.66 $ | -5.95% (-50%/año) | -1.28% (-14%/año) |
| ±10% | tras 24 h | 82% | 3 | 97.70 $ | -8.65% (-64%/año) | -2.91% (-29%/año) |
| ±20% | al salir | 100% | 1 | 73.07 $ | -5.47% (-47%/año) | -1.05% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 60.22 $ | -7.39% (-58%/año) | -0.88% (-10%/año) |

## ARB BTC 0.05
Precio 45,426.66 (-26.0% desde el inicio) · mitad/mitad sin LP: -13.02%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 155.21 $ | -23.82% (-95%/año) | -1.52% (-16%/año) |
| ±5% | tras 24 h | 77% | 3 | 99.33 $ | -17.39% (-89%/año) | -7.07% (-57%/año) |
| ±10% | al salir | 96% | 4 | 90.73 $ | -19.22% (-91%/año) | -4.32% (-39%/año) |
| ±10% | tras 24 h | 89% | 2 | 63.43 $ | -17.52% (-89%/año) | -5.81% (-49%/año) |
| ±20% | al salir | 99% | 1 | 55.80 $ | -14.07% (-82%/año) | -2.44% (-25%/año) |
| ±20% | tras 24 h | 95% | 1 | 33.76 $ | -22.34% (-94%/año) | -2.38% (-24%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
