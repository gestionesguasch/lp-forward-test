# Prueba en vivo de LP concentrado

**Actualizado:** 18/12/2026 15:02 UTC · **28.1 días de datos** · 72 lecturas · huecos: 280

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,463.80 (-15.4% desde el inicio) · mitad/mitad sin LP: -7.72%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 262.17 $ | -6.28% (-57%/año) | +1.89% (+27%/año) |
| ±5% | tras 24 h | 75% | 2 | 167.82 $ | +0.01% (+0%/año) | -0.05% (-1%/año) |
| ±10% | al salir | 97% | 3 | 170.27 $ | -3.21% (-35%/año) | +3.18% (+50%/año) |
| ±10% | tras 24 h | 83% | 2 | 135.58 $ | -1.82% (-21%/año) | +1.63% (+23%/año) |
| ±20% | al salir | 100% | 1 | 89.34 $ | -4.47% (-45%/año) | +1.26% (+18%/año) |
| ±20% | tras 24 h | 95% | 1 | 66.99 $ | -7.11% (-62%/año) | +0.57% (+8%/año) |

## BASE ETH 0.05
Precio 1,462.99 (-15.5% desde el inicio) · mitad/mitad sin LP: -7.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 268.07 $ | -2.91% (-32%/año) | +1.01% (+14%/año) |
| ±5% | tras 24 h | 61% | 4 | 151.41 $ | -6.57% (-59%/año) | -1.31% (-16%/año) |
| ±10% | al salir | 97% | 3 | 165.56 $ | -3.22% (-35%/año) | +2.53% (+38%/año) |
| ±10% | tras 24 h | 89% | 2 | 104.96 $ | -3.57% (-38%/año) | -2.01% (-23%/año) |
| ±20% | al salir | 100% | 1 | 86.78 $ | -4.50% (-45%/año) | +0.79% (+11%/año) |
| ±20% | tras 24 h | 95% | 1 | 64.82 $ | -7.17% (-62%/año) | +0.09% (+1%/año) |

## ARB ETH 0.05
Precio 1,463.82 (-15.4% desde el inicio) · mitad/mitad sin LP: -7.71%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 212.59 $ | -8.01% (-66%/año) | -3.58% (-38%/año) |
| ±5% | tras 24 h | 61% | 4 | 112.59 $ | -10.28% (-76%/año) | -4.95% (-48%/año) |
| ±10% | al salir | 97% | 3 | 126.86 $ | -7.14% (-62%/año) | -1.12% (-14%/año) |
| ±10% | tras 24 h | 83% | 2 | 91.29 $ | -6.04% (-55%/año) | -2.84% (-31%/año) |
| ±20% | al salir | 100% | 1 | 68.26 $ | -6.26% (-57%/año) | -0.99% (-12%/año) |
| ±20% | tras 24 h | 95% | 1 | 55.44 $ | -8.15% (-67%/año) | -0.81% (-10%/año) |

## ARB BTC 0.05
Precio 44,863.82 (-27.0% desde el inicio) · mitad/mitad sin LP: -13.48%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 146.41 $ | -23.27% (-97%/año) | -1.32% (-16%/año) |
| ±5% | tras 24 h | 74% | 3 | 89.68 $ | -19.20% (-94%/año) | -6.86% (-60%/año) |
| ±10% | al salir | 95% | 4 | 85.73 $ | -20.20% (-95%/año) | -4.21% (-43%/año) |
| ±10% | tras 24 h | 87% | 2 | 58.40 $ | -18.42% (-93%/año) | -5.72% (-53%/año) |
| ±20% | al salir | 99% | 1 | 53.00 $ | -15.16% (-88%/año) | -2.46% (-28%/año) |
| ±20% | tras 24 h | 94% | 1 | 31.19 $ | -22.91% (-97%/año) | -2.35% (-27%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
