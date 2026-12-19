# Prueba en vivo de LP concentrado

**Actualizado:** 19/12/2026 02:12 UTC · **28.6 días de datos** · 75 lecturas · huecos: 292

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,564.58 (-9.6% desde el inicio) · mitad/mitad sin LP: -4.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 266.84 $ | -3.71% (-38%/año) | +1.59% (+22%/año) |
| ±5% | tras 24 h | 74% | 2 | 168.75 $ | +0.14% (+2%/año) | -0.13% (-2%/año) |
| ±10% | al salir | 97% | 3 | 172.93 $ | -1.36% (-16%/año) | +3.02% (+46%/año) |
| ±10% | tras 24 h | 83% | 2 | 137.05 $ | -1.39% (-16%/año) | +1.58% (+22%/año) |
| ±20% | al salir | 100% | 1 | 90.71 $ | -2.40% (-27%/año) | +1.17% (+16%/año) |
| ±20% | tras 24 h | 95% | 1 | 68.36 $ | -5.15% (-49%/año) | +0.49% (+6%/año) |

## BASE ETH 0.05
Precio 1,562.33 (-9.7% desde el inicio) · mitad/mitad sin LP: -4.86%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 275.69 $ | +0.09% (+1%/año) | +0.88% (+12%/año) |
| ±5% | tras 24 h | 60% | 4 | 151.41 $ | -6.57% (-58%/año) | -1.31% (-15%/año) |
| ±10% | al salir | 97% | 3 | 169.34 $ | -1.28% (-15%/año) | +2.47% (+37%/año) |
| ±10% | tras 24 h | 89% | 2 | 108.10 $ | -2.64% (-29%/año) | -2.07% (-23%/año) |
| ±20% | al salir | 100% | 1 | 88.78 $ | -2.38% (-26%/año) | +0.76% (+10%/año) |
| ±20% | tras 24 h | 95% | 1 | 66.80 $ | -5.22% (-50%/año) | +0.05% (+1%/año) |

## ARB ETH 0.05
Precio 1,562.27 (-9.7% desde el inicio) · mitad/mitad sin LP: -4.87%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 217.39 $ | -5.45% (-51%/año) | -3.93% (-40%/año) |
| ±5% | tras 24 h | 60% | 4 | 112.59 $ | -10.28% (-75%/año) | -4.95% (-48%/año) |
| ±10% | al salir | 97% | 3 | 129.26 $ | -5.43% (-51%/año) | -1.29% (-15%/año) |
| ±10% | tras 24 h | 83% | 2 | 92.57 $ | -5.66% (-52%/año) | -2.91% (-31%/año) |
| ±20% | al salir | 100% | 1 | 69.58 $ | -4.22% (-42%/año) | -1.08% (-13%/año) |
| ±20% | tras 24 h | 95% | 1 | 56.75 $ | -6.32% (-57%/año) | -0.90% (-11%/año) |

## ARB BTC 0.05
Precio 47,121.77 (-23.3% desde el inicio) · mitad/mitad sin LP: -11.64%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 10 | 148.16 $ | -22.62% (-96%/año) | -1.61% (-19%/año) |
| ±5% | tras 24 h | 74% | 3 | 91.90 $ | -16.32% (-90%/año) | -7.17% (-61%/año) |
| ±10% | al salir | 95% | 4 | 86.88 $ | -18.57% (-93%/año) | -4.36% (-43%/año) |
| ±10% | tras 24 h | 87% | 2 | 59.56 $ | -17.12% (-91%/año) | -5.87% (-54%/año) |
| ±20% | al salir | 99% | 1 | 53.64 $ | -12.05% (-81%/año) | -2.52% (-28%/año) |
| ±20% | tras 24 h | 94% | 1 | 31.78 $ | -21.80% (-96%/año) | -2.41% (-27%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
