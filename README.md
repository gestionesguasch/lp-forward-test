# Prueba en vivo de LP concentrado

**Actualizado:** 17/12/2026 07:48 UTC · **26.8 días de datos** · 66 lecturas · huecos: 256

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,404.53 (-18.9% desde el inicio) · mitad/mitad sin LP: -9.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 255.09 $ | -6.47% (-60%/año) | +2.36% (+37%/año) |
| ±5% | tras 24 h | 75% | 2 | 160.94 $ | -1.76% (-21%/año) | +0.49% (+7%/año) |
| ±10% | al salir | 97% | 3 | 165.59 $ | -5.70% (-55%/año) | +3.42% (+58%/año) |
| ±10% | tras 24 h | 83% | 2 | 130.64 $ | -3.46% (-38%/año) | +1.89% (+29%/año) |
| ±20% | al salir | 99% | 1 | 86.91 $ | -6.41% (-59%/año) | +1.38% (+20%/año) |
| ±20% | tras 24 h | 95% | 1 | 64.57 $ | -8.98% (-72%/año) | +0.69% (+10%/año) |

## BASE ETH 0.05
Precio 1,408.01 (-18.6% desde el inicio) · mitad/mitad sin LP: -9.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 259.31 $ | -3.08% (-35%/año) | +1.11% (+16%/año) |
| ±5% | tras 24 h | 61% | 4 | 145.81 $ | -7.41% (-65%/año) | -1.44% (-18%/año) |
| ±10% | al salir | 97% | 3 | 160.34 $ | -5.57% (-54%/año) | +2.67% (+43%/año) |
| ±10% | tras 24 h | 89% | 2 | 99.74 $ | -5.36% (-53%/año) | -1.87% (-23%/año) |
| ±20% | al salir | 99% | 1 | 84.02 $ | -6.34% (-59%/año) | +0.86% (+12%/año) |
| ±20% | tras 24 h | 95% | 1 | 62.08 $ | -8.92% (-72%/año) | +0.16% (+2%/año) |

## ARB ETH 0.05
Precio 1,408.01 (-18.6% desde el inicio) · mitad/mitad sin LP: -9.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 206.38 $ | -7.99% (-68%/año) | -3.26% (-36%/año) |
| ±5% | tras 24 h | 61% | 4 | 108.90 $ | -10.92% (-79%/año) | -4.90% (-50%/año) |
| ±10% | al salir | 97% | 3 | 123.19 $ | -9.28% (-73%/año) | -0.84% (-11%/año) |
| ±10% | tras 24 h | 83% | 2 | 87.41 $ | -7.42% (-65%/año) | -2.54% (-30%/año) |
| ±20% | al salir | 99% | 1 | 66.26 $ | -8.05% (-68%/año) | -0.89% (-11%/año) |
| ±20% | tras 24 h | 95% | 1 | 53.45 $ | -9.83% (-76%/año) | -0.67% (-9%/año) |

## ARB BTC 0.05
Precio 45,267.51 (-26.3% desde el inicio) · mitad/mitad sin LP: -13.15%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 142.11 $ | -23.48% (-97%/año) | -1.48% (-18%/año) |
| ±5% | tras 24 h | 73% | 3 | 85.18 $ | -19.03% (-94%/año) | -6.97% (-63%/año) |
| ±10% | al salir | 95% | 4 | 83.40 $ | -20.08% (-95%/año) | -4.26% (-45%/año) |
| ±10% | tras 24 h | 87% | 2 | 56.05 $ | -18.36% (-94%/año) | -5.81% (-56%/año) |
| ±20% | al salir | 99% | 1 | 51.69 $ | -14.70% (-89%/año) | -2.48% (-29%/año) |
| ±20% | tras 24 h | 94% | 1 | 29.99 $ | -22.80% (-97%/año) | -2.38% (-28%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
