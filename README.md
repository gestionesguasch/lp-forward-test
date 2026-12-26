# Prueba en vivo de LP concentrado

**Actualizado:** 26/12/2026 03:20 UTC · **35.6 días de datos** · 106 lecturas · huecos: 416

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,570.37 (-9.3% desde el inicio) · mitad/mitad sin LP: -4.65%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 294.43 $ | -4.73% (-39%/año) | +1.59% (+18%/año) |
| ±5% | tras 24 h | 76% | 3 | 194.42 $ | +2.93% (+34%/año) | +0.11% (+1%/año) |
| ±10% | al salir | 97% | 4 | 188.95 $ | -0.52% (-5%/año) | +3.10% (+37%/año) |
| ±10% | tras 24 h | 84% | 3 | 151.52 $ | +0.17% (+2%/año) | +1.71% (+19%/año) |
| ±20% | al salir | 100% | 1 | 99.09 $ | -1.48% (-14%/año) | +1.36% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.70 $ | -4.24% (-36%/año) | +0.67% (+7%/año) |

## BASE ETH 0.05
Precio 1,571.40 (-9.2% desde el inicio) · mitad/mitad sin LP: -4.60%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 311.48 $ | -0.07% (-1%/año) | +1.58% (+17%/año) |
| ±5% | tras 24 h | 65% | 5 | 183.76 $ | -2.58% (-24%/año) | -0.56% (-6%/año) |
| ±10% | al salir | 97% | 4 | 188.12 $ | +0.11% (+1%/año) | +2.79% (+33%/año) |
| ±10% | tras 24 h | 88% | 3 | 125.54 $ | -0.23% (-2%/año) | -1.66% (-16%/año) |
| ±20% | al salir | 100% | 1 | 98.96 $ | -1.24% (-12%/año) | +1.01% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.91 $ | -4.10% (-35%/año) | +0.31% (+3%/año) |

## ARB ETH 0.05
Precio 1,571.28 (-9.2% desde el inicio) · mitad/mitad sin LP: -4.61%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 242.41 $ | -6.51% (-50%/año) | -4.14% (-35%/año) |
| ±5% | tras 24 h | 65% | 5 | 135.44 $ | -7.28% (-54%/año) | -5.05% (-41%/año) |
| ±10% | al salir | 97% | 4 | 142.66 $ | -4.56% (-38%/año) | -1.44% (-14%/año) |
| ±10% | tras 24 h | 84% | 3 | 105.23 $ | -4.22% (-36%/año) | -2.96% (-26%/año) |
| ±20% | al salir | 100% | 1 | 77.08 $ | -3.35% (-29%/año) | -1.08% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 64.21 $ | -5.47% (-44%/año) | -0.90% (-9%/año) |

## ARB BTC 0.05
Precio 49,411.02 (-19.5% desde el inicio) · mitad/mitad sin LP: -9.77%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 164.90 $ | -20.14% (-90%/año) | -1.60% (-15%/año) |
| ±5% | tras 24 h | 77% | 3 | 107.10 $ | -14.05% (-79%/año) | -7.30% (-54%/año) |
| ±10% | al salir | 96% | 5 | 96.00 $ | -17.28% (-86%/año) | -4.37% (-37%/año) |
| ±10% | tras 24 h | 87% | 3 | 67.24 $ | -16.16% (-84%/año) | -5.99% (-47%/año) |
| ±20% | al salir | 99% | 1 | 58.83 $ | -9.00% (-62%/año) | -2.46% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.54 $ | -20.78% (-91%/año) | -2.38% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
