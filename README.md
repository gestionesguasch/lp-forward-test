# Prueba en vivo de LP concentrado

**Actualizado:** 31/12/2026 01:22 UTC · **40.5 días de datos** · 125 lecturas · huecos: 492

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,648.37 (-4.8% desde el inicio) · mitad/mitad sin LP: -2.39%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 307.52 $ | -2.19% (-18%/año) | +0.28% (+3%/año) |
| ±5% | tras 24 h | 78% | 3 | 208.16 $ | +5.14% (+57%/año) | -1.36% (-12%/año) |
| ±10% | al salir | 98% | 4 | 196.55 $ | +2.43% (+24%/año) | +2.38% (+24%/año) |
| ±10% | tras 24 h | 86% | 3 | 159.05 $ | +2.67% (+27%/año) | +0.99% (+9%/año) |
| ±20% | al salir | 100% | 1 | 103.03 $ | -0.41% (-4%/año) | +0.98% (+9%/año) |
| ±20% | tras 24 h | 97% | 1 | 80.63 $ | -3.25% (-26%/año) | +0.29% (+3%/año) |

## BASE ETH 0.05
Precio 1,650.69 (-4.6% desde el inicio) · mitad/mitad sin LP: -2.31%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 329.60 $ | +2.98% (+30%/año) | +0.34% (+3%/año) |
| ±5% | tras 24 h | 69% | 5 | 200.18 $ | -0.58% (-5%/año) | -1.58% (-13%/año) |
| ±10% | al salir | 97% | 4 | 197.57 $ | +3.16% (+32%/año) | +2.12% (+21%/año) |
| ±10% | tras 24 h | 90% | 3 | 134.80 $ | +2.12% (+21%/año) | -2.33% (-19%/año) |
| ±20% | al salir | 100% | 1 | 103.76 $ | -0.10% (-1%/año) | +0.67% (+6%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.69 $ | -3.08% (-25%/año) | -0.01% (-0%/año) |

## ARB ETH 0.05
Precio 1,650.66 (-4.6% desde el inicio) · mitad/mitad sin LP: -2.31%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 255.38 $ | -4.01% (-31%/año) | -5.67% (-41%/año) |
| ±5% | tras 24 h | 69% | 5 | 147.45 $ | -5.73% (-41%/año) | -6.40% (-45%/año) |
| ±10% | al salir | 97% | 4 | 149.61 $ | -1.86% (-16%/año) | -2.27% (-19%/año) |
| ±10% | tras 24 h | 86% | 3 | 112.12 $ | -1.89% (-16%/año) | -3.79% (-29%/año) |
| ±20% | al salir | 100% | 1 | 80.74 $ | -2.30% (-19%/año) | -1.53% (-13%/año) |
| ±20% | tras 24 h | 97% | 1 | 67.85 $ | -4.58% (-34%/año) | -1.33% (-11%/año) |

## ARB BTC 0.05
Precio 51,429.87 (-16.3% desde el inicio) · mitad/mitad sin LP: -8.13%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 173.61 $ | -18.21% (-84%/año) | -2.93% (-23%/año) |
| ±5% | tras 24 h | 76% | 4 | 114.73 $ | -12.53% (-70%/año) | -8.79% (-56%/año) |
| ±10% | al salir | 96% | 5 | 100.66 $ | -15.44% (-78%/año) | -5.08% (-37%/año) |
| ±10% | tras 24 h | 88% | 3 | 71.98 $ | -14.34% (-75%/año) | -6.72% (-47%/año) |
| ±20% | al salir | 99% | 1 | 61.46 $ | -6.96% (-48%/año) | -2.79% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 38.79 $ | -20.47% (-87%/año) | -2.78% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
