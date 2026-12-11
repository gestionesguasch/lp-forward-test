# Prueba en vivo de LP concentrado

**Actualizado:** 11/12/2026 21:29 UTC · **21.4 días de datos** · 56 lecturas · huecos: 216

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,441.28 (-16.7% desde el inicio) · mitad/mitad sin LP: -8.37%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 236.79 $ | -4.82% (-57%/año) | +3.07% (+68%/año) |
| ±5% | tras 24 h | 72% | 2 | 144.34 $ | -2.57% (-36%/año) | +1.47% (+28%/año) |
| ±10% | al salir | 96% | 3 | 154.82 $ | -5.43% (-61%/año) | +3.96% (+94%/año) |
| ±10% | tras 24 h | 86% | 1 | 124.75 $ | -0.74% (-12%/año) | +2.99% (+65%/año) |
| ±20% | al salir | 99% | 1 | 81.34 $ | -5.86% (-64%/año) | +1.66% (+32%/año) |
| ±20% | tras 24 h | 94% | 1 | 59.02 $ | -8.47% (-78%/año) | +0.97% (+18%/año) |

## BASE ETH 0.05
Precio 1,442.62 (-16.6% desde el inicio) · mitad/mitad sin LP: -8.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 233.56 $ | -2.43% (-34%/año) | +1.69% (+33%/año) |
| ±5% | tras 24 h | 67% | 2 | 134.01 $ | -3.51% (-46%/año) | +0.55% (+10%/año) |
| ±10% | al salir | 96% | 3 | 146.00 $ | -5.77% (-64%/año) | +2.95% (+64%/año) |
| ±10% | tras 24 h | 86% | 2 | 85.42 $ | -5.91% (-65%/año) | -1.59% (-24%/año) |
| ±20% | al salir | 99% | 1 | 76.46 $ | -6.07% (-66%/año) | +0.94% (+17%/año) |
| ±20% | tras 24 h | 94% | 1 | 54.56 $ | -8.70% (-79%/año) | +0.24% (+4%/año) |

## ARB ETH 0.05
Precio 1,442.61 (-16.6% desde el inicio) · mitad/mitad sin LP: -8.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 170.15 $ | -8.56% (-78%/año) | -3.92% (-49%/año) |
| ±5% | tras 24 h | 67% | 2 | 101.15 $ | -6.80% (-70%/año) | -2.59% (-36%/año) |
| ±10% | al salir | 96% | 3 | 103.75 $ | -10.04% (-84%/año) | -1.15% (-18%/año) |
| ±10% | tras 24 h | 86% | 1 | 81.64 $ | -4.70% (-56%/año) | -1.62% (-24%/año) |
| ±20% | al salir | 99% | 1 | 55.65 $ | -8.08% (-76%/año) | -1.12% (-18%/año) |
| ±20% | tras 24 h | 94% | 1 | 42.89 $ | -9.92% (-83%/año) | -0.89% (-14%/año) |

## ARB BTC 0.05
Precio 46,741.95 (-23.9% desde el inicio) · mitad/mitad sin LP: -11.95%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 90% | 8 | 128.92 $ | -22.11% (-99%/año) | -0.92% (-15%/año) |
| ±5% | tras 24 h | 72% | 3 | 75.73 $ | -18.25% (-97%/año) | -6.36% (-67%/año) |
| ±10% | al salir | 95% | 3 | 75.83 $ | -18.08% (-97%/año) | -4.01% (-50%/año) |
| ±10% | tras 24 h | 83% | 2 | 47.79 $ | -18.42% (-97%/año) | -5.69% (-63%/año) |
| ±20% | al salir | 98% | 1 | 47.09 $ | -13.17% (-91%/año) | -2.42% (-34%/año) |
| ±20% | tras 24 h | 92% | 1 | 25.77 $ | -22.54% (-99%/año) | -2.34% (-33%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
