# Prueba en vivo de LP concentrado

**Actualizado:** 17/12/2026 22:57 UTC · **27.4 días de datos** · 69 lecturas · huecos: 268

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,473.92 (-14.9% desde el inicio) · mitad/mitad sin LP: -7.43%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 257.96 $ | -6.31% (-58%/año) | +1.93% (+29%/año) |
| ±5% | tras 24 h | 75% | 2 | 163.52 $ | -0.38% (-5%/año) | +0.00% (+0%/año) |
| ±10% | al salir | 97% | 3 | 167.88 $ | -3.19% (-35%/año) | +3.21% (+52%/año) |
| ±10% | tras 24 h | 83% | 2 | 133.05 $ | -1.97% (-23%/año) | +1.66% (+24%/año) |
| ±20% | al salir | 99% | 1 | 88.10 $ | -4.34% (-45%/año) | +1.27% (+18%/año) |
| ±20% | tras 24 h | 95% | 1 | 65.75 $ | -6.99% (-62%/año) | +0.58% (+8%/año) |

## BASE ETH 0.05
Precio 1,473.71 (-14.8% desde el inicio) · mitad/mitad sin LP: -7.42%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 264.27 $ | -2.83% (-32%/año) | +1.09% (+16%/año) |
| ±5% | tras 24 h | 61% | 4 | 150.02 $ | -6.71% (-60%/año) | -1.31% (-16%/año) |
| ±10% | al salir | 97% | 3 | 163.68 $ | -3.13% (-35%/año) | +2.57% (+40%/año) |
| ±10% | tras 24 h | 89% | 2 | 103.08 $ | -3.59% (-39%/año) | -1.97% (-23%/año) |
| ±20% | al salir | 99% | 1 | 85.79 $ | -4.33% (-45%/año) | +0.80% (+11%/año) |
| ±20% | tras 24 h | 95% | 1 | 63.83 $ | -7.02% (-62%/año) | +0.10% (+1%/año) |

## ARB ETH 0.05
Precio 1,473.65 (-14.9% desde el inicio) · mitad/mitad sin LP: -7.43%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 209.25 $ | -7.95% (-67%/año) | -3.47% (-37%/año) |
| ±5% | tras 24 h | 61% | 4 | 111.33 $ | -10.41% (-77%/año) | -4.94% (-49%/año) |
| ±10% | al salir | 97% | 3 | 125.19 $ | -7.06% (-62%/año) | -1.06% (-13%/año) |
| ±10% | tras 24 h | 83% | 2 | 89.52 $ | -6.12% (-57%/año) | -2.77% (-31%/año) |
| ±20% | al salir | 99% | 1 | 67.35 $ | -6.11% (-57%/año) | -1.01% (-13%/año) |
| ±20% | tras 24 h | 95% | 1 | 54.53 $ | -8.02% (-67%/año) | -0.78% (-10%/año) |

## ARB BTC 0.05
Precio 45,746.80 (-25.5% desde el inicio) · mitad/mitad sin LP: -12.76%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 144.25 $ | -23.09% (-97%/año) | -1.45% (-18%/año) |
| ±5% | tras 24 h | 73% | 3 | 87.42 $ | -18.15% (-93%/año) | -7.00% (-62%/año) |
| ±10% | al salir | 95% | 4 | 84.56 $ | -19.60% (-95%/año) | -4.28% (-44%/año) |
| ±10% | tras 24 h | 87% | 2 | 57.22 $ | -17.95% (-93%/año) | -5.79% (-55%/año) |
| ±20% | al salir | 99% | 1 | 52.34 $ | -13.96% (-86%/año) | -2.48% (-28%/año) |
| ±20% | tras 24 h | 94% | 1 | 30.58 $ | -22.50% (-97%/año) | -2.39% (-28%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
