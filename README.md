# Prueba en vivo de LP concentrado

**Actualizado:** 18/12/2026 23:08 UTC · **28.5 días de datos** · 74 lecturas · huecos: 288

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,517.99 (-12.3% desde el inicio) · mitad/mitad sin LP: -6.16%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 265.25 $ | -4.35% (-43%/año) | +1.86% (+27%/año) |
| ±5% | tras 24 h | 75% | 2 | 168.75 $ | +0.14% (+2%/año) | -0.13% (-2%/año) |
| ±10% | al salir | 97% | 3 | 172.03 $ | -1.90% (-22%/año) | +3.17% (+49%/año) |
| ±10% | tras 24 h | 83% | 2 | 137.05 $ | -1.39% (-16%/año) | +1.58% (+22%/año) |
| ±20% | al salir | 100% | 1 | 90.25 $ | -3.19% (-34%/año) | +1.25% (+17%/año) |
| ±20% | tras 24 h | 95% | 1 | 67.89 $ | -5.89% (-54%/año) | +0.56% (+7%/año) |

## BASE ETH 0.05
Precio 1,516.89 (-12.4% desde el inicio) · mitad/mitad sin LP: -6.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 273.12 $ | -0.65% (-8%/año) | +1.09% (+15%/año) |
| ±5% | tras 24 h | 60% | 4 | 151.41 $ | -6.57% (-58%/año) | -1.31% (-16%/año) |
| ±10% | al salir | 97% | 3 | 168.07 $ | -1.85% (-21%/año) | +2.57% (+38%/año) |
| ±10% | tras 24 h | 89% | 2 | 107.46 $ | -2.75% (-30%/año) | -1.98% (-23%/año) |
| ±20% | al salir | 100% | 1 | 88.11 $ | -3.18% (-34%/año) | +0.81% (+11%/año) |
| ±20% | tras 24 h | 95% | 1 | 66.13 $ | -5.94% (-54%/año) | +0.11% (+1%/año) |

## ARB ETH 0.05
Precio 1,516.74 (-12.4% desde el inicio) · mitad/mitad sin LP: -6.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 215.63 $ | -6.08% (-55%/año) | -3.66% (-38%/año) |
| ±5% | tras 24 h | 60% | 4 | 112.59 $ | -10.28% (-75%/año) | -4.95% (-48%/año) |
| ±10% | al salir | 97% | 3 | 128.38 $ | -5.94% (-54%/año) | -1.16% (-14%/año) |
| ±10% | tras 24 h | 83% | 2 | 92.57 $ | -5.66% (-53%/año) | -2.91% (-32%/año) |
| ±20% | al salir | 100% | 1 | 69.09 $ | -5.01% (-48%/año) | -1.01% (-12%/año) |
| ±20% | tras 24 h | 95% | 1 | 56.27 $ | -7.02% (-61%/año) | -0.83% (-10%/año) |

## ARB BTC 0.05
Precio 45,757.21 (-25.5% desde el inicio) · mitad/mitad sin LP: -12.75%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 147.80 $ | -22.73% (-96%/año) | -1.33% (-16%/año) |
| ±5% | tras 24 h | 74% | 3 | 91.14 $ | -17.77% (-92%/año) | -6.89% (-60%/año) |
| ±10% | al salir | 95% | 4 | 86.49 $ | -19.40% (-94%/año) | -4.22% (-42%/año) |
| ±10% | tras 24 h | 87% | 2 | 59.16 $ | -17.75% (-92%/año) | -5.72% (-53%/año) |
| ±20% | al salir | 99% | 1 | 53.42 $ | -13.84% (-85%/año) | -2.44% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 31.58 $ | -22.39% (-96%/año) | -2.34% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
