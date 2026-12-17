# Prueba en vivo de LP concentrado

**Actualizado:** 17/12/2026 01:38 UTC · **26.6 días de datos** · 65 lecturas · huecos: 252

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,386.92 (-19.9% desde el inicio) · mitad/mitad sin LP: -9.94%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 254.73 $ | -6.95% (-63%/año) | +2.40% (+38%/año) |
| ±5% | tras 24 h | 75% | 2 | 160.60 $ | -2.41% (-29%/año) | +0.52% (+7%/año) |
| ±10% | al salir | 97% | 3 | 165.40 $ | -6.49% (-60%/año) | +3.44% (+59%/año) |
| ±10% | tras 24 h | 83% | 2 | 130.44 $ | -3.99% (-43%/año) | +1.91% (+30%/año) |
| ±20% | al salir | 99% | 1 | 86.81 $ | -7.01% (-63%/año) | +1.38% (+21%/año) |
| ±20% | tras 24 h | 95% | 1 | 64.47 $ | -9.56% (-75%/año) | +0.70% (+10%/año) |

## BASE ETH 0.05
Precio 1,389.85 (-19.7% desde el inicio) · mitad/mitad sin LP: -9.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 258.02 $ | -3.64% (-40%/año) | +1.07% (+16%/año) |
| ±5% | tras 24 h | 61% | 4 | 144.57 $ | -7.90% (-68%/año) | -1.48% (-19%/año) |
| ±10% | al salir | 97% | 3 | 159.69 $ | -6.41% (-60%/año) | +2.65% (+43%/año) |
| ±10% | tras 24 h | 89% | 2 | 99.10 $ | -6.01% (-57%/año) | -1.89% (-23%/año) |
| ±20% | al salir | 99% | 1 | 83.69 $ | -6.98% (-63%/año) | +0.84% (+12%/año) |
| ±20% | tras 24 h | 95% | 1 | 61.74 $ | -9.53% (-75%/año) | +0.14% (+2%/año) |

## ARB ETH 0.05
Precio 1,389.65 (-19.7% desde el inicio) · mitad/mitad sin LP: -9.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 8 | 205.79 $ | -8.45% (-70%/año) | -3.24% (-36%/año) |
| ±5% | tras 24 h | 61% | 4 | 108.31 $ | -11.34% (-81%/año) | -4.88% (-50%/año) |
| ±10% | al salir | 97% | 3 | 122.89 $ | -10.05% (-77%/año) | -0.83% (-11%/año) |
| ±10% | tras 24 h | 83% | 2 | 87.09 $ | -7.94% (-68%/año) | -2.53% (-30%/año) |
| ±20% | al salir | 99% | 1 | 66.10 $ | -8.68% (-71%/año) | -0.89% (-12%/año) |
| ±20% | tras 24 h | 95% | 1 | 53.29 $ | -10.41% (-78%/año) | -0.66% (-9%/año) |

## ARB BTC 0.05
Precio 45,085.41 (-26.6% desde el inicio) · mitad/mitad sin LP: -13.29%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 141.59 $ | -23.63% (-98%/año) | -1.53% (-19%/año) |
| ±5% | tras 24 h | 72% | 3 | 84.63 $ | -19.36% (-95%/año) | -7.02% (-63%/año) |
| ±10% | al salir | 95% | 4 | 83.11 $ | -20.27% (-96%/año) | -4.29% (-45%/año) |
| ±10% | tras 24 h | 87% | 2 | 55.76 $ | -18.52% (-94%/año) | -5.84% (-56%/año) |
| ±20% | al salir | 99% | 1 | 51.53 $ | -14.98% (-89%/año) | -2.50% (-29%/año) |
| ±20% | tras 24 h | 93% | 1 | 29.84 $ | -22.92% (-97%/año) | -2.40% (-28%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
