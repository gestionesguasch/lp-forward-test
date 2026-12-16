# Prueba en vivo de LP concentrado

**Actualizado:** 16/12/2026 20:40 UTC · **26.4 días de datos** · 64 lecturas · huecos: 248

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,352.30 (-21.9% desde el inicio) · mitad/mitad sin LP: -10.94%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 253.92 $ | -8.34% (-70%/año) | +2.61% (+43%/año) |
| ±5% | tras 24 h | 74% | 2 | 159.83 $ | -4.12% (-44%/año) | +0.73% (+11%/año) |
| ±10% | al salir | 96% | 3 | 164.97 $ | -8.27% (-70%/año) | +3.55% (+62%/año) |
| ±10% | tras 24 h | 82% | 2 | 129.99 $ | -5.29% (-53%/año) | +2.03% (+32%/año) |
| ±20% | al salir | 99% | 1 | 86.59 $ | -8.31% (-70%/año) | +1.44% (+22%/año) |
| ±20% | tras 24 h | 95% | 1 | 64.25 $ | -10.82% (-80%/año) | +0.75% (+11%/año) |

## BASE ETH 0.05
Precio 1,349.02 (-22.1% desde el inicio) · mitad/mitad sin LP: -11.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 256.63 $ | -5.35% (-53%/año) | +1.37% (+21%/año) |
| ±5% | tras 24 h | 60% | 4 | 143.24 $ | -9.46% (-75%/año) | -1.19% (-15%/año) |
| ±10% | al salir | 96% | 3 | 159.01 $ | -8.50% (-71%/año) | +2.80% (+47%/año) |
| ±10% | tras 24 h | 89% | 2 | 98.41 $ | -7.69% (-67%/año) | -1.74% (-22%/año) |
| ±20% | al salir | 99% | 1 | 83.32 $ | -8.54% (-71%/año) | +0.92% (+14%/año) |
| ±20% | tras 24 h | 95% | 1 | 61.39 $ | -11.01% (-80%/año) | +0.22% (+3%/año) |

## ARB ETH 0.05
Precio 1,349.00 (-22.1% desde el inicio) · mitad/mitad sin LP: -11.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 204.94 $ | -10.00% (-77%/año) | -2.92% (-34%/año) |
| ±5% | tras 24 h | 60% | 4 | 107.46 $ | -12.81% (-85%/año) | -4.55% (-48%/año) |
| ±10% | al salir | 96% | 3 | 122.46 $ | -12.02% (-83%/año) | -0.67% (-9%/año) |
| ±10% | tras 24 h | 82% | 2 | 86.63 $ | -9.38% (-74%/año) | -2.35% (-28%/año) |
| ±20% | al salir | 99% | 1 | 65.86 $ | -10.21% (-78%/año) | -0.80% (-11%/año) |
| ±20% | tras 24 h | 95% | 1 | 53.05 $ | -11.86% (-83%/año) | -0.57% (-8%/año) |

## ARB BTC 0.05
Precio 43,754.62 (-28.8% desde el inicio) · mitad/mitad sin LP: -14.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 140.82 $ | -24.77% (-98%/año) | -1.25% (-16%/año) |
| ±5% | tras 24 h | 73% | 3 | 84.22 $ | -21.66% (-97%/año) | -7.01% (-63%/año) |
| ±10% | al salir | 95% | 4 | 82.69 $ | -21.64% (-97%/año) | -4.20% (-45%/año) |
| ±10% | tras 24 h | 86% | 2 | 55.34 $ | -19.69% (-95%/año) | -5.74% (-56%/año) |
| ±20% | al salir | 98% | 1 | 51.29 $ | -17.05% (-92%/año) | -2.50% (-30%/año) |
| ±20% | tras 24 h | 93% | 1 | 29.62 $ | -23.78% (-98%/año) | -2.35% (-28%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
