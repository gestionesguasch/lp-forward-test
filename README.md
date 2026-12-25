# Prueba en vivo de LP concentrado

**Actualizado:** 25/12/2026 00:07 UTC · **34.5 días de datos** · 101 lecturas · huecos: 396

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,559.87 (-9.9% desde el inicio) · mitad/mitad sin LP: -4.95%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 12 | 291.14 $ | -5.39% (-44%/año) | +1.47% (+17%/año) |
| ±5% | tras 24 h | 75% | 3 | 190.73 $ | +2.27% (+27%/año) | -0.02% (-0%/año) |
| ±10% | al salir | 97% | 3 | 187.20 $ | +0.05% (+0%/año) | +3.24% (+40%/año) |
| ±10% | tras 24 h | 83% | 3 | 149.62 $ | -0.34% (-4%/año) | +1.64% (+19%/año) |
| ±20% | al salir | 100% | 1 | 98.10 $ | -1.72% (-17%/año) | +1.33% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 75.72 $ | -4.47% (-38%/año) | +0.63% (+7%/año) |

## BASE ETH 0.05
Precio 1,558.87 (-9.9% desde el inicio) · mitad/mitad sin LP: -4.96%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 306.47 $ | -1.00% (-10%/año) | +1.30% (+15%/año) |
| ±5% | tras 24 h | 64% | 5 | 178.99 $ | -3.30% (-30%/año) | -0.83% (-8%/año) |
| ±10% | al salir | 97% | 3 | 186.10 $ | +0.38% (+4%/año) | +2.76% (+33%/año) |
| ±10% | tras 24 h | 88% | 3 | 122.98 $ | -0.83% (-8%/año) | -1.81% (-18%/año) |
| ±20% | al salir | 100% | 1 | 97.63 $ | -1.54% (-15%/año) | +0.94% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 75.59 $ | -4.38% (-38%/año) | +0.23% (+3%/año) |

## ARB ETH 0.05
Precio 1,558.81 (-9.9% desde el inicio) · mitad/mitad sin LP: -4.97%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 238.87 $ | -7.27% (-55%/año) | -4.30% (-37%/año) |
| ±5% | tras 24 h | 64% | 5 | 131.95 $ | -7.86% (-58%/año) | -5.21% (-43%/año) |
| ±10% | al salir | 97% | 3 | 141.17 $ | -4.25% (-37%/año) | -1.43% (-14%/año) |
| ±10% | tras 24 h | 83% | 3 | 103.35 $ | -4.78% (-40%/año) | -3.04% (-28%/año) |
| ±20% | al salir | 100% | 1 | 76.08 $ | -3.62% (-32%/año) | -1.13% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 63.21 $ | -5.71% (-46%/año) | -0.95% (-10%/año) |

## ARB BTC 0.05
Precio 49,072.42 (-20.1% desde el inicio) · mitad/mitad sin LP: -10.05%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 162.37 $ | -20.27% (-91%/año) | -1.70% (-17%/año) |
| ±5% | tras 24 h | 79% | 3 | 106.87 $ | -14.08% (-80%/año) | -7.30% (-55%/año) |
| ±10% | al salir | 96% | 4 | 94.64 $ | -17.28% (-87%/año) | -4.41% (-38%/año) |
| ±10% | tras 24 h | 89% | 2 | 67.24 $ | -16.12% (-84%/año) | -5.93% (-48%/año) |
| ±20% | al salir | 99% | 1 | 57.99 $ | -9.43% (-65%/año) | -2.52% (-24%/año) |
| ±20% | tras 24 h | 95% | 1 | 35.78 $ | -20.90% (-92%/año) | -2.43% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
