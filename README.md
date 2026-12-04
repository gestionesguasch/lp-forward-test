# Prueba en vivo de LP concentrado

**Actualizado:** 04/12/2026 23:58 UTC · **14.5 días de datos** · 40 lecturas · huecos: 152

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,411.37 (-18.5% desde el inicio) · mitad/mitad sin LP: -9.24%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 146.21 $ | -5.30% (-75%/año) | +1.03% (+29%/año) |
| ±5% | tras 24 h | 70% | 1 | 112.44 $ | -5.86% (-78%/año) | +0.64% (+18%/año) |
| ±10% | al salir | 96% | 1 | 106.12 $ | -4.26% (-67%/año) | +2.55% (+89%/año) |
| ±10% | tras 24 h | 88% | 1 | 98.97 $ | -5.08% (-73%/año) | +1.78% (+56%/año) |
| ±20% | al salir | 99% | 1 | 48.57 $ | -10.02% (-93%/año) | +0.69% (+19%/año) |
| ±20% | tras 24 h | 99% | 0 | 48.57 $ | -9.87% (-93%/año) | +0.85% (+24%/año) |

## BASE ETH 0.05
Precio 1,410.09 (-18.5% desde el inicio) · mitad/mitad sin LP: -9.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 133.56 $ | -6.02% (-79%/año) | -0.68% (-16%/año) |
| ±5% | tras 24 h | 70% | 1 | 104.35 $ | -6.62% (-82%/año) | -0.27% (-7%/año) |
| ±10% | al salir | 96% | 1 | 94.92 $ | -5.33% (-75%/año) | +1.05% (+30%/año) |
| ±10% | tras 24 h | 87% | 1 | 64.49 $ | -8.36% (-89%/año) | -1.98% (-40%/año) |
| ±20% | al salir | 99% | 1 | 43.58 $ | -10.32% (-94%/año) | -0.02% (-0%/año) |
| ±20% | tras 24 h | 99% | 0 | 43.58 $ | -10.29% (-94%/año) | +0.02% (+1%/año) |

## ARB ETH 0.05
Precio 1,412.91 (-18.4% desde el inicio) · mitad/mitad sin LP: -9.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 105.41 $ | -8.62% (-90%/año) | -3.34% (-58%/año) |
| ±5% | tras 24 h | 70% | 1 | 75.78 $ | -9.24% (-91%/año) | -3.04% (-54%/año) |
| ±10% | al salir | 96% | 1 | 69.82 $ | -7.66% (-87%/año) | -1.36% (-29%/año) |
| ±10% | tras 24 h | 88% | 1 | 61.10 $ | -8.51% (-89%/año) | -2.22% (-43%/año) |
| ±20% | al salir | 99% | 1 | 33.08 $ | -11.21% (-95%/año) | -1.03% (-23%/año) |
| ±20% | tras 24 h | 99% | 0 | 33.08 $ | -11.17% (-95%/año) | -0.99% (-22%/año) |

## ARB BTC 0.05
Precio 45,058.69 (-26.6% desde el inicio) · mitad/mitad sin LP: -13.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 80.90 $ | -20.03% (-100%/año) | -1.81% (-37%/año) |
| ±5% | tras 24 h | 80% | 1 | 58.70 $ | -19.39% (-100%/año) | -5.60% (-77%/año) |
| ±10% | al salir | 95% | 2 | 44.04 $ | -18.98% (-100%/año) | -4.43% (-68%/año) |
| ±10% | tras 24 h | 87% | 1 | 34.52 $ | -19.85% (-100%/año) | -5.81% (-78%/año) |
| ±20% | al salir | 97% | 1 | 29.00 $ | -17.27% (-99%/año) | -2.59% (-48%/año) |
| ±20% | tras 24 h | 93% | 0 | 16.63 $ | -21.50% (-100%/año) | -2.18% (-43%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
