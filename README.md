# Prueba en vivo de LP concentrado

**Actualizado:** 16/12/2026 11:50 UTC · **26.0 días de datos** · 63 lecturas · huecos: 244

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,375.36 (-20.6% desde el inicio) · mitad/mitad sin LP: -10.28%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 250.66 $ | -7.73% (-68%/año) | +2.42% (+40%/año) |
| ±5% | tras 24 h | 74% | 2 | 156.71 $ | -3.28% (-37%/año) | +0.54% (+8%/año) |
| ±10% | al salir | 96% | 3 | 163.24 $ | -7.25% (-65%/año) | +3.47% (+62%/año) |
| ±10% | tras 24 h | 82% | 2 | 128.16 $ | -4.60% (-48%/año) | +1.92% (+31%/año) |
| ±20% | al salir | 99% | 1 | 85.69 $ | -7.53% (-67%/año) | +1.40% (+22%/año) |
| ±20% | tras 24 h | 95% | 1 | 63.36 $ | -10.07% (-77%/año) | +0.71% (+10%/año) |

## BASE ETH 0.05
Precio 1,373.04 (-20.7% desde el inicio) · mitad/mitad sin LP: -10.33%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 251.97 $ | -4.78% (-50%/año) | +1.06% (+16%/año) |
| ±5% | tras 24 h | 60% | 4 | 138.79 $ | -8.97% (-73%/año) | -1.49% (-19%/año) |
| ±10% | al salir | 96% | 3 | 156.71 $ | -7.49% (-66%/año) | +2.67% (+45%/año) |
| ±10% | tras 24 h | 88% | 2 | 96.12 $ | -6.92% (-63%/año) | -1.87% (-23%/año) |
| ±20% | al salir | 99% | 1 | 82.11 $ | -7.74% (-68%/año) | +0.85% (+13%/año) |
| ±20% | tras 24 h | 95% | 1 | 60.18 $ | -10.25% (-78%/año) | +0.15% (+2%/año) |

## ARB ETH 0.05
Precio 1,373.29 (-20.7% desde el inicio) · mitad/mitad sin LP: -10.33%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 201.93 $ | -9.33% (-75%/año) | -3.07% (-35%/año) |
| ±5% | tras 24 h | 60% | 4 | 104.47 $ | -12.19% (-84%/año) | -4.70% (-49%/año) |
| ±10% | al salir | 96% | 3 | 120.94 $ | -10.97% (-80%/año) | -0.73% (-10%/año) |
| ±10% | tras 24 h | 82% | 2 | 85.02 $ | -8.66% (-72%/año) | -2.44% (-29%/año) |
| ±20% | al salir | 99% | 1 | 65.04 $ | -9.36% (-75%/año) | -0.83% (-11%/año) |
| ±20% | tras 24 h | 95% | 1 | 52.23 $ | -11.06% (-81%/año) | -0.61% (-8%/año) |

## ARB BTC 0.05
Precio 43,941.50 (-28.5% desde el inicio) · mitad/mitad sin LP: -14.23%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 138.81 $ | -24.78% (-98%/año) | -1.44% (-18%/año) |
| ±5% | tras 24 h | 74% | 3 | 84.22 $ | -21.33% (-97%/año) | -7.02% (-64%/año) |
| ±10% | al salir | 94% | 4 | 81.60 $ | -21.54% (-97%/año) | -4.31% (-46%/año) |
| ±10% | tras 24 h | 86% | 2 | 54.24 $ | -19.62% (-95%/año) | -5.85% (-57%/año) |
| ±20% | al salir | 98% | 1 | 50.68 $ | -16.81% (-92%/año) | -2.56% (-31%/año) |
| ±20% | tras 24 h | 93% | 1 | 29.06 $ | -23.71% (-98%/año) | -2.41% (-29%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
