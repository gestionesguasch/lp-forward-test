# Prueba en vivo de LP concentrado

**Actualizado:** 24/12/2026 20:02 UTC · **34.3 días de datos** · 100 lecturas · huecos: 392

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,530.38 (-11.6% desde el inicio) · mitad/mitad sin LP: -5.80%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 12 | 290.49 $ | -6.60% (-52%/año) | +1.58% (+18%/año) |
| ±5% | tras 24 h | 75% | 3 | 190.01 $ | +1.14% (+13%/año) | +0.10% (+1%/año) |
| ±10% | al salir | 97% | 3 | 186.83 $ | -0.26% (-3%/año) | +3.30% (+41%/año) |
| ±10% | tras 24 h | 83% | 3 | 149.25 $ | -1.43% (-14%/año) | +1.70% (+20%/año) |
| ±20% | al salir | 100% | 1 | 97.90 $ | -2.20% (-21%/año) | +1.36% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 75.52 $ | -4.92% (-42%/año) | +0.66% (+7%/año) |

## BASE ETH 0.05
Precio 1,527.15 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.88%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 305.30 $ | -2.51% (-24%/año) | +1.40% (+16%/año) |
| ±5% | tras 24 h | 64% | 5 | 177.87 $ | -4.31% (-37%/año) | -0.73% (-7%/año) |
| ±10% | al salir | 97% | 3 | 185.51 $ | +0.03% (+0%/año) | +2.81% (+34%/año) |
| ±10% | tras 24 h | 88% | 3 | 122.37 $ | -1.92% (-19%/año) | -1.76% (-17%/año) |
| ±20% | al salir | 100% | 1 | 97.32 $ | -2.08% (-20%/año) | +0.97% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 75.28 $ | -4.86% (-41%/año) | +0.26% (+3%/año) |

## ARB ETH 0.05
Precio 1,527.04 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.88%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 238.31 $ | -8.63% (-62%/año) | -4.15% (-36%/año) |
| ±5% | tras 24 h | 64% | 5 | 131.41 $ | -8.78% (-62%/año) | -5.06% (-42%/año) |
| ±10% | al salir | 97% | 3 | 140.88 $ | -4.56% (-39%/año) | -1.35% (-13%/año) |
| ±10% | tras 24 h | 83% | 3 | 103.06 $ | -5.91% (-48%/año) | -2.97% (-27%/año) |
| ±20% | al salir | 100% | 1 | 75.92 $ | -4.14% (-36%/año) | -1.09% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 63.06 $ | -6.17% (-49%/año) | -0.91% (-9%/año) |

## ARB BTC 0.05
Precio 48,138.84 (-21.6% desde el inicio) · mitad/mitad sin LP: -10.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 161.89 $ | -20.60% (-91%/año) | -1.59% (-16%/año) |
| ±5% | tras 24 h | 79% | 3 | 106.37 $ | -14.31% (-81%/año) | -7.19% (-55%/año) |
| ±10% | al salir | 96% | 4 | 94.38 $ | -17.46% (-87%/año) | -4.35% (-38%/año) |
| ±10% | tras 24 h | 90% | 2 | 67.11 $ | -16.16% (-85%/año) | -5.88% (-47%/año) |
| ±20% | al salir | 99% | 1 | 57.85 $ | -10.44% (-69%/año) | -2.53% (-24%/año) |
| ±20% | tras 24 h | 95% | 1 | 35.64 $ | -21.11% (-92%/año) | -2.40% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
