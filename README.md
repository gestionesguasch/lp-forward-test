# Prueba en vivo de LP concentrado

**Actualizado:** 29/12/2026 11:03 UTC · **39.0 días de datos** · 119 lecturas · huecos: 468

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,549.28 (-10.5% desde el inicio) · mitad/mitad sin LP: -5.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 301.77 $ | -4.70% (-36%/año) | +1.48% (+15%/año) |
| ±5% | tras 24 h | 78% | 3 | 202.66 $ | +3.12% (+33%/año) | -0.02% (-0%/año) |
| ±10% | al salir | 97% | 4 | 193.21 $ | -0.90% (-8%/año) | +3.05% (+33%/año) |
| ±10% | tras 24 h | 85% | 3 | 155.74 $ | -0.09% (-1%/año) | +1.65% (+17%/año) |
| ±20% | al salir | 100% | 1 | 101.30 $ | -1.56% (-14%/año) | +1.33% (+13%/año) |
| ±20% | tras 24 h | 97% | 1 | 78.90 $ | -4.29% (-34%/año) | +0.64% (+6%/año) |

## BASE ETH 0.05
Precio 1,545.44 (-10.7% desde el inicio) · mitad/mitad sin LP: -5.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 321.86 $ | +0.00% (+0%/año) | +1.66% (+17%/año) |
| ±5% | tras 24 h | 68% | 5 | 193.66 $ | -2.17% (-19%/año) | -0.47% (-4%/año) |
| ±10% | al salir | 97% | 4 | 193.53 $ | -0.32% (-3%/año) | +2.84% (+30%/año) |
| ±10% | tras 24 h | 89% | 3 | 130.84 $ | -0.45% (-4%/año) | -1.62% (-14%/año) |
| ±20% | al salir | 100% | 1 | 101.71 $ | -1.33% (-12%/año) | +1.04% (+10%/año) |
| ±20% | tras 24 h | 97% | 1 | 79.64 $ | -4.15% (-33%/año) | +0.33% (+3%/año) |

## ARB ETH 0.05
Precio 1,545.43 (-10.7% desde el inicio) · mitad/mitad sin LP: -5.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 249.77 $ | -6.68% (-48%/año) | -4.29% (-34%/año) |
| ±5% | tras 24 h | 68% | 5 | 142.70 $ | -7.10% (-50%/año) | -5.19% (-39%/año) |
| ±10% | al salir | 97% | 4 | 146.61 $ | -5.09% (-39%/año) | -1.50% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 109.14 $ | -4.64% (-36%/año) | -3.03% (-25%/año) |
| ±20% | al salir | 100% | 1 | 79.16 $ | -3.51% (-28%/año) | -1.12% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 66.28 $ | -5.58% (-42%/año) | -0.94% (-9%/año) |

## ARB BTC 0.05
Precio 48,234.04 (-21.5% desde el inicio) · mitad/mitad sin LP: -10.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 169.91 $ | -20.88% (-89%/año) | -1.54% (-14%/año) |
| ±5% | tras 24 h | 75% | 4 | 110.81 $ | -16.07% (-81%/año) | -7.33% (-51%/año) |
| ±10% | al salir | 96% | 5 | 98.68 $ | -18.16% (-85%/año) | -4.32% (-34%/año) |
| ±10% | tras 24 h | 88% | 3 | 69.97 $ | -17.02% (-83%/año) | -5.94% (-44%/año) |
| ±20% | al salir | 99% | 1 | 60.34 $ | -10.08% (-63%/año) | -2.46% (-21%/año) |
| ±20% | tras 24 h | 96% | 1 | 37.93 $ | -20.86% (-89%/año) | -2.39% (-20%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
