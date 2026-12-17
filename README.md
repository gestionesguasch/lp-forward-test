# Prueba en vivo de LP concentrado

**Actualizado:** 17/12/2026 19:23 UTC · **27.3 días de datos** · 68 lecturas · huecos: 264

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,487.46 (-14.1% desde el inicio) · mitad/mitad sin LP: -7.04%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 257.61 $ | -5.88% (-56%/año) | +1.94% (+29%/año) |
| ±5% | tras 24 h | 75% | 2 | 163.35 $ | -0.40% (-5%/año) | -0.01% (-0%/año) |
| ±10% | al salir | 97% | 3 | 167.68 $ | -2.89% (-32%/año) | +3.21% (+53%/año) |
| ±10% | tras 24 h | 83% | 2 | 132.84 $ | -1.89% (-22%/año) | +1.66% (+25%/año) |
| ±20% | al salir | 99% | 1 | 88.00 $ | -4.04% (-42%/año) | +1.27% (+18%/año) |
| ±20% | tras 24 h | 95% | 1 | 65.65 $ | -6.71% (-60%/año) | +0.58% (+8%/año) |

## BASE ETH 0.05
Precio 1,489.36 (-13.9% desde el inicio) · mitad/mitad sin LP: -6.97%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 263.72 $ | -2.32% (-27%/año) | +1.10% (+16%/año) |
| ±5% | tras 24 h | 61% | 4 | 150.02 $ | -6.71% (-61%/año) | -1.31% (-16%/año) |
| ±10% | al salir | 97% | 3 | 163.41 $ | -2.81% (-32%/año) | +2.57% (+40%/año) |
| ±10% | tras 24 h | 89% | 2 | 102.81 $ | -3.42% (-37%/año) | -1.97% (-23%/año) |
| ±20% | al salir | 99% | 1 | 85.65 $ | -3.99% (-42%/año) | +0.80% (+11%/año) |
| ±20% | tras 24 h | 95% | 1 | 63.69 $ | -6.70% (-60%/año) | +0.10% (+1%/año) |

## ARB ETH 0.05
Precio 1,489.38 (-13.9% desde el inicio) · mitad/mitad sin LP: -6.97%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 208.82 $ | -7.45% (-64%/año) | -3.46% (-38%/año) |
| ±5% | tras 24 h | 61% | 4 | 111.33 $ | -10.41% (-77%/año) | -4.94% (-49%/año) |
| ±10% | al salir | 97% | 3 | 124.97 $ | -6.75% (-61%/año) | -1.06% (-13%/año) |
| ±10% | tras 24 h | 83% | 2 | 89.29 $ | -6.04% (-57%/año) | -2.77% (-31%/año) |
| ±20% | al salir | 99% | 1 | 67.23 $ | -5.76% (-55%/año) | -1.01% (-13%/año) |
| ±20% | tras 24 h | 95% | 1 | 54.42 $ | -7.70% (-66%/año) | -0.78% (-10%/año) |

## ARB BTC 0.05
Precio 46,145.36 (-24.9% desde el inicio) · mitad/mitad sin LP: -12.43%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 143.94 $ | -23.03% (-97%/año) | -1.45% (-18%/año) |
| ±5% | tras 24 h | 73% | 3 | 87.09 $ | -17.71% (-93%/año) | -7.00% (-62%/año) |
| ±10% | al salir | 95% | 4 | 84.39 $ | -19.35% (-94%/año) | -4.28% (-44%/año) |
| ±10% | tras 24 h | 87% | 2 | 57.05 $ | -17.76% (-93%/año) | -5.79% (-55%/año) |
| ±20% | al salir | 99% | 1 | 52.24 $ | -13.43% (-85%/año) | -2.49% (-29%/año) |
| ±20% | tras 24 h | 94% | 1 | 30.50 $ | -22.32% (-97%/año) | -2.39% (-28%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
