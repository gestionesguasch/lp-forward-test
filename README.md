# Prueba en vivo de LP concentrado

**Actualizado:** 25/12/2026 05:57 UTC · **34.7 días de datos** · 102 lecturas · huecos: 400

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,573.99 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.54%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 12 | 291.52 $ | -4.92% (-41%/año) | +1.47% (+17%/año) |
| ±5% | tras 24 h | 75% | 3 | 191.16 $ | +2.70% (+32%/año) | -0.02% (-0%/año) |
| ±10% | al salir | 97% | 3 | 187.42 $ | +0.13% (+1%/año) | +3.24% (+40%/año) |
| ±10% | tras 24 h | 83% | 3 | 149.84 $ | +0.11% (+1%/año) | +1.64% (+19%/año) |
| ±20% | al salir | 100% | 1 | 98.21 $ | -1.53% (-15%/año) | +1.33% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 75.83 $ | -4.29% (-37%/año) | +0.63% (+7%/año) |

## BASE ETH 0.05
Precio 1,572.74 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.56%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 307.05 $ | -0.47% (-5%/año) | +1.31% (+15%/año) |
| ±5% | tras 24 h | 64% | 5 | 179.55 $ | -2.98% (-27%/año) | -0.81% (-8%/año) |
| ±10% | al salir | 97% | 3 | 186.39 $ | +0.46% (+5%/año) | +2.76% (+33%/año) |
| ±10% | tras 24 h | 88% | 3 | 123.27 $ | -0.42% (-4%/año) | -1.80% (-17%/año) |
| ±20% | al salir | 100% | 1 | 97.78 $ | -1.35% (-13%/año) | +0.94% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 75.74 $ | -4.20% (-36%/año) | +0.24% (+3%/año) |

## ARB ETH 0.05
Precio 1,572.76 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.56%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 239.32 $ | -6.78% (-52%/año) | -4.30% (-37%/año) |
| ±5% | tras 24 h | 64% | 5 | 132.40 $ | -7.56% (-56%/año) | -5.20% (-43%/año) |
| ±10% | al salir | 97% | 3 | 141.40 $ | -4.17% (-36%/año) | -1.43% (-14%/año) |
| ±10% | tras 24 h | 83% | 3 | 103.59 $ | -4.34% (-37%/año) | -3.04% (-28%/año) |
| ±20% | al salir | 100% | 1 | 76.21 $ | -3.42% (-31%/año) | -1.13% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 63.34 $ | -5.54% (-45%/año) | -0.95% (-10%/año) |

## ARB BTC 0.05
Precio 49,551.31 (-19.3% desde el inicio) · mitad/mitad sin LP: -9.66%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 162.59 $ | -20.25% (-91%/año) | -1.77% (-17%/año) |
| ±5% | tras 24 h | 79% | 3 | 107.10 $ | -14.05% (-80%/año) | -7.30% (-55%/año) |
| ±10% | al salir | 96% | 5 | 94.76 $ | -17.29% (-86%/año) | -4.48% (-38%/año) |
| ±10% | tras 24 h | 89% | 2 | 67.24 $ | -16.12% (-84%/año) | -5.93% (-47%/año) |
| ±20% | al salir | 99% | 1 | 58.13 $ | -8.94% (-63%/año) | -2.51% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 35.90 $ | -20.83% (-91%/año) | -2.43% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
