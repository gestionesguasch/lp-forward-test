# Prueba en vivo de LP concentrado

**Actualizado:** 30/12/2026 14:03 UTC · **40.1 días de datos** · 123 lecturas · huecos: 484

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,576.06 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.48%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 304.42 $ | -3.57% (-28%/año) | +1.37% (+13%/año) |
| ±5% | tras 24 h | 78% | 3 | 205.64 $ | +4.20% (+45%/año) | -0.06% (-1%/año) |
| ±10% | al salir | 97% | 4 | 194.75 $ | +0.27% (+2%/año) | +2.99% (+31%/año) |
| ±10% | tras 24 h | 86% | 3 | 157.27 $ | +0.92% (+9%/año) | +1.60% (+16%/año) |
| ±20% | al salir | 100% | 1 | 102.09 $ | -1.11% (-10%/año) | +1.30% (+12%/año) |
| ±20% | tras 24 h | 97% | 1 | 79.69 $ | -3.88% (-30%/año) | +0.61% (+6%/año) |

## BASE ETH 0.05
Precio 1,579.02 (-8.8% desde el inicio) · mitad/mitad sin LP: -4.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 326.42 $ | +1.65% (+16%/año) | +1.73% (+17%/año) |
| ±5% | tras 24 h | 69% | 5 | 198.00 $ | -1.04% (-9%/año) | -0.41% (-4%/año) |
| ±10% | al salir | 97% | 4 | 195.91 $ | +1.15% (+11%/año) | +2.82% (+29%/año) |
| ±10% | tras 24 h | 90% | 3 | 133.18 $ | +0.73% (+7%/año) | -1.64% (-14%/año) |
| ±20% | al salir | 100% | 1 | 102.92 $ | -0.76% (-7%/año) | +1.03% (+10%/año) |
| ±20% | tras 24 h | 97% | 1 | 80.85 $ | -3.63% (-29%/año) | +0.35% (+3%/año) |

## ARB ETH 0.05
Precio 1,579.16 (-8.8% desde el inicio) · mitad/mitad sin LP: -4.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 252.58 $ | -5.27% (-39%/año) | -4.36% (-33%/año) |
| ±5% | tras 24 h | 69% | 5 | 145.47 $ | -6.16% (-44%/año) | -5.26% (-39%/año) |
| ±10% | al salir | 97% | 4 | 148.11 $ | -3.75% (-29%/año) | -1.59% (-14%/año) |
| ±10% | tras 24 h | 86% | 3 | 110.63 $ | -3.46% (-27%/año) | -3.12% (-25%/año) |
| ±20% | al salir | 100% | 1 | 79.95 $ | -2.96% (-24%/año) | -1.17% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 67.07 $ | -5.10% (-38%/año) | -0.96% (-8%/año) |

## ARB BTC 0.05
Precio 48,790.00 (-20.6% desde el inicio) · mitad/mitad sin LP: -10.28%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 171.76 $ | -20.05% (-87%/año) | -1.46% (-13%/año) |
| ±5% | tras 24 h | 76% | 4 | 112.77 $ | -15.06% (-77%/año) | -7.24% (-50%/año) |
| ±10% | al salir | 96% | 5 | 99.67 $ | -17.49% (-83%/año) | -4.30% (-33%/año) |
| ±10% | tras 24 h | 88% | 3 | 70.97 $ | -16.35% (-80%/año) | -5.92% (-43%/año) |
| ±20% | al salir | 99% | 1 | 60.90 $ | -9.43% (-59%/año) | -2.46% (-20%/año) |
| ±20% | tras 24 h | 96% | 1 | 38.44 $ | -20.69% (-88%/año) | -2.37% (-20%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
