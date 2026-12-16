# Prueba en vivo de LP concentrado

**Actualizado:** 16/12/2026 00:20 UTC · **25.5 días de datos** · 62 lecturas · huecos: 240

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,378.56 (-20.4% desde el inicio) · mitad/mitad sin LP: -10.19%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 248.35 $ | -7.85% (-69%/año) | +2.19% (+36%/año) |
| ±5% | tras 24 h | 73% | 2 | 154.52 $ | -3.36% (-39%/año) | +0.32% (+5%/año) |
| ±10% | al salir | 96% | 3 | 162.01 $ | -7.22% (-66%/año) | +3.34% (+60%/año) |
| ±10% | tras 24 h | 84% | 1 | 128.16 $ | -4.24% (-46%/año) | +2.08% (+34%/año) |
| ±20% | al salir | 99% | 1 | 85.06 $ | -7.48% (-67%/año) | +1.33% (+21%/año) |
| ±20% | tras 24 h | 95% | 1 | 62.73 $ | -10.02% (-78%/año) | +0.64% (+10%/año) |

## BASE ETH 0.05
Precio 1,378.38 (-20.4% desde el inicio) · mitad/mitad sin LP: -10.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 249.80 $ | -4.81% (-51%/año) | +0.84% (+13%/año) |
| ±5% | tras 24 h | 61% | 3 | 138.79 $ | -8.58% (-72%/año) | -1.44% (-19%/año) |
| ±10% | al salir | 96% | 3 | 155.64 $ | -7.34% (-66%/año) | +2.55% (+43%/año) |
| ±10% | tras 24 h | 88% | 2 | 95.05 $ | -6.82% (-64%/año) | -1.98% (-25%/año) |
| ±20% | al salir | 99% | 1 | 81.55 $ | -7.60% (-68%/año) | +0.79% (+12%/año) |
| ±20% | tras 24 h | 95% | 1 | 59.62 $ | -10.13% (-78%/año) | +0.09% (+1%/año) |

## ARB ETH 0.05
Precio 1,378.45 (-20.4% desde el inicio) · mitad/mitad sin LP: -10.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 200.07 $ | -9.35% (-75%/año) | -3.26% (-38%/año) |
| ±5% | tras 24 h | 61% | 3 | 104.47 $ | -11.82% (-83%/año) | -4.66% (-49%/año) |
| ±10% | al salir | 96% | 3 | 120.00 $ | -10.83% (-81%/año) | -0.83% (-11%/año) |
| ±10% | tras 24 h | 84% | 1 | 85.02 $ | -8.29% (-71%/año) | -2.39% (-29%/año) |
| ±20% | al salir | 99% | 1 | 64.52 $ | -9.23% (-75%/año) | -0.89% (-12%/año) |
| ±20% | tras 24 h | 95% | 1 | 51.72 $ | -10.94% (-81%/año) | -0.66% (-9%/año) |

## ARB BTC 0.05
Precio 44,275.67 (-27.9% desde el inicio) · mitad/mitad sin LP: -13.95%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 90% | 9 | 137.12 $ | -24.64% (-98%/año) | -1.58% (-20%/año) |
| ±5% | tras 24 h | 75% | 3 | 84.22 $ | -20.75% (-96%/año) | -7.01% (-65%/año) |
| ±10% | al salir | 94% | 4 | 80.68 $ | -21.27% (-97%/año) | -4.38% (-47%/año) |
| ±10% | tras 24 h | 86% | 2 | 53.31 $ | -19.41% (-95%/año) | -5.93% (-58%/año) |
| ±20% | al salir | 98% | 1 | 50.17 $ | -16.33% (-92%/año) | -2.60% (-31%/año) |
| ±20% | tras 24 h | 93% | 1 | 28.59 $ | -23.53% (-98%/año) | -2.45% (-30%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
