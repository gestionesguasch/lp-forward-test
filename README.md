# Prueba en vivo de LP concentrado

**Actualizado:** 05/12/2026 07:27 UTC · **14.8 días de datos** · 41 lecturas · huecos: 156

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,407.29 (-18.7% desde el inicio) · mitad/mitad sin LP: -9.36%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 170.93 $ | -2.97% (-52%/año) | +3.50% (+134%/año) |
| ±5% | tras 24 h | 69% | 1 | 112.44 $ | -6.12% (-79%/año) | +0.65% (+17%/año) |
| ±10% | al salir | 96% | 1 | 118.49 $ | -3.26% (-56%/año) | +3.80% (+151%/año) |
| ±10% | tras 24 h | 87% | 1 | 105.38 $ | -4.70% (-69%/año) | +2.43% (+81%/año) |
| ±20% | al salir | 99% | 1 | 55.22 $ | -9.49% (-91%/año) | +1.36% (+40%/año) |
| ±20% | tras 24 h | 97% | 0 | 48.57 $ | -10.12% (-93%/año) | +0.85% (+23%/año) |

## BASE ETH 0.05
Precio 1,407.17 (-18.7% desde el inicio) · mitad/mitad sin LP: -9.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 166.12 $ | -2.86% (-51%/año) | +2.58% (+87%/año) |
| ±5% | tras 24 h | 69% | 1 | 104.35 $ | -6.80% (-82%/año) | -0.26% (-6%/año) |
| ±10% | al salir | 96% | 1 | 111.33 $ | -3.86% (-62%/año) | +2.70% (+93%/año) |
| ±10% | tras 24 h | 85% | 1 | 64.49 $ | -8.55% (-89%/año) | -1.97% (-39%/año) |
| ±20% | al salir | 99% | 1 | 52.29 $ | -9.55% (-92%/año) | +0.86% (+23%/año) |
| ±20% | tras 24 h | 97% | 0 | 43.58 $ | -10.46% (-93%/año) | +0.03% (+1%/año) |

## ARB ETH 0.05
Precio 1,407.39 (-18.7% desde el inicio) · mitad/mitad sin LP: -9.34%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 114.92 $ | -7.85% (-87%/año) | -2.39% (-45%/año) |
| ±5% | tras 24 h | 69% | 1 | 75.78 $ | -9.59% (-92%/año) | -3.03% (-53%/año) |
| ±10% | al salir | 96% | 1 | 74.73 $ | -7.49% (-85%/año) | -0.87% (-19%/año) |
| ±10% | tras 24 h | 87% | 1 | 63.57 $ | -8.61% (-89%/año) | -1.96% (-39%/año) |
| ±20% | al salir | 99% | 1 | 35.68 $ | -11.13% (-95%/año) | -0.77% (-17%/año) |
| ±20% | tras 24 h | 97% | 0 | 33.08 $ | -11.51% (-95%/año) | -0.98% (-22%/año) |

## ARB BTC 0.05
Precio 44,830.71 (-27.0% desde el inicio) · mitad/mitad sin LP: -13.50%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 4 | 91.01 $ | -19.23% (-99%/año) | -0.81% (-18%/año) |
| ±5% | tras 24 h | 79% | 1 | 58.70 $ | -19.79% (-100%/año) | -5.59% (-76%/año) |
| ±10% | al salir | 95% | 2 | 49.32 $ | -18.66% (-99%/año) | -3.90% (-63%/año) |
| ±10% | tras 24 h | 85% | 1 | 34.52 $ | -20.25% (-100%/año) | -5.80% (-77%/año) |
| ±20% | al salir | 97% | 1 | 31.90 $ | -17.32% (-99%/año) | -2.30% (-44%/año) |
| ±20% | tras 24 h | 91% | 0 | 16.63 $ | -21.89% (-100%/año) | -2.17% (-42%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
