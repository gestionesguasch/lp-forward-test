# Prueba en vivo de LP concentrado

**Actualizado:** 30/12/2026 20:43 UTC · **40.4 días de datos** · 124 lecturas · huecos: 488

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,561.17 (-9.8% desde el inicio) · mitad/mitad sin LP: -4.91%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 305.80 $ | -3.88% (-30%/año) | +1.47% (+14%/año) |
| ±5% | tras 24 h | 78% | 3 | 207.19 $ | +3.96% (+42%/año) | +0.04% (+0%/año) |
| ±10% | al salir | 97% | 4 | 195.54 $ | -0.20% (-2%/año) | +3.07% (+31%/año) |
| ±10% | tras 24 h | 86% | 3 | 158.06 $ | +0.54% (+5%/año) | +1.67% (+16%/año) |
| ±20% | al salir | 100% | 1 | 102.51 $ | -1.27% (-11%/año) | +1.34% (+13%/año) |
| ±20% | tras 24 h | 97% | 1 | 80.11 $ | -4.01% (-31%/año) | +0.64% (+6%/año) |

## BASE ETH 0.05
Precio 1,561.40 (-9.8% desde el inicio) · mitad/mitad sin LP: -4.89%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 327.80 $ | +1.22% (+12%/año) | +1.80% (+18%/año) |
| ±5% | tras 24 h | 69% | 5 | 199.32 $ | -1.22% (-10%/año) | -0.34% (-3%/año) |
| ±10% | al salir | 97% | 4 | 196.63 $ | +0.60% (+6%/año) | +2.88% (+29%/año) |
| ±10% | tras 24 h | 90% | 3 | 133.88 $ | +0.33% (+3%/año) | -1.58% (-13%/año) |
| ±20% | al salir | 100% | 1 | 103.28 $ | -0.94% (-8%/año) | +1.06% (+10%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.21 $ | -3.79% (-29%/año) | +0.38% (+3%/año) |

## ARB ETH 0.05
Precio 1,561.31 (-9.8% desde el inicio) · mitad/mitad sin LP: -4.89%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 253.80 $ | -5.69% (-41%/año) | -4.30% (-33%/año) |
| ±5% | tras 24 h | 69% | 5 | 146.67 $ | -6.34% (-45%/año) | -5.21% (-38%/año) |
| ±10% | al salir | 97% | 4 | 148.76 $ | -4.29% (-33%/año) | -1.54% (-13%/año) |
| ±10% | tras 24 h | 86% | 3 | 111.28 $ | -3.91% (-30%/año) | -3.06% (-25%/año) |
| ±20% | al salir | 100% | 1 | 80.30 $ | -3.16% (-25%/año) | -1.14% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 67.41 $ | -5.26% (-39%/año) | -0.95% (-8%/año) |

## ARB BTC 0.05
Precio 48,330.72 (-21.3% desde el inicio) · mitad/mitad sin LP: -10.65%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 172.44 $ | -20.50% (-87%/año) | -1.40% (-12%/año) |
| ±5% | tras 24 h | 76% | 4 | 113.49 $ | -15.65% (-79%/año) | -7.18% (-49%/año) |
| ±10% | al salir | 96% | 5 | 100.04 $ | -17.92% (-83%/año) | -4.27% (-33%/año) |
| ±10% | tras 24 h | 88% | 3 | 71.34 $ | -16.78% (-81%/año) | -5.89% (-42%/año) |
| ±20% | al salir | 99% | 1 | 61.10 $ | -9.90% (-61%/año) | -2.44% (-20%/año) |
| ±20% | tras 24 h | 96% | 1 | 38.63 $ | -20.76% (-88%/año) | -2.36% (-19%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
