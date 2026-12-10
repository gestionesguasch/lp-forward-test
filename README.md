# Prueba en vivo de LP concentrado

**Actualizado:** 10/12/2026 11:27 UTC · **20.0 días de datos** · 54 lecturas · huecos: 208

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,471.19 (-15.0% desde el inicio) · mitad/mitad sin LP: -7.51%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 229.12 $ | -3.94% (-52%/año) | +2.40% (+54%/año) |
| ±5% | tras 24 h | 70% | 2 | 137.14 $ | -3.03% (-43%/año) | +0.85% (+17%/año) |
| ±10% | al salir | 95% | 3 | 150.81 $ | -4.96% (-61%/año) | +3.61% (+91%/año) |
| ±10% | tras 24 h | 86% | 1 | 120.76 $ | +0.41% (+8%/año) | +2.63% (+61%/año) |
| ±20% | al salir | 99% | 1 | 79.26 $ | -5.29% (-63%/año) | +1.47% (+31%/año) |
| ±20% | tras 24 h | 94% | 1 | 56.95 $ | -7.94% (-78%/año) | +0.78% (+15%/año) |

## BASE ETH 0.05
Precio 1,472.08 (-14.9% desde el inicio) · mitad/mitad sin LP: -7.47%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 224.57 $ | -2.07% (-32%/año) | +0.88% (+17%/año) |
| ±5% | tras 24 h | 66% | 2 | 127.19 $ | -4.05% (-53%/año) | -0.06% (-1%/año) |
| ±10% | al salir | 95% | 3 | 141.45 $ | -5.40% (-64%/año) | +2.54% (+58%/año) |
| ±10% | tras 24 h | 85% | 2 | 80.87 $ | -5.83% (-67%/año) | -2.00% (-31%/año) |
| ±20% | al salir | 99% | 1 | 74.05 $ | -5.55% (-65%/año) | +0.72% (+14%/año) |
| ±20% | tras 24 h | 94% | 1 | 52.18 $ | -8.22% (-79%/año) | +0.02% (+0%/año) |

## ARB ETH 0.05
Precio 1,472.16 (-14.9% desde el inicio) · mitad/mitad sin LP: -7.47%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 162.88 $ | -8.10% (-79%/año) | -4.56% (-57%/año) |
| ±5% | tras 24 h | 66% | 2 | 95.80 $ | -7.20% (-74%/año) | -3.05% (-43%/año) |
| ±10% | al salir | 95% | 3 | 100.00 $ | -9.62% (-84%/año) | -1.48% (-24%/año) |
| ±10% | tras 24 h | 86% | 1 | 77.72 $ | -3.56% (-48%/año) | -1.97% (-31%/año) |
| ±20% | al salir | 99% | 1 | 53.60 $ | -7.52% (-76%/año) | -1.31% (-21%/año) |
| ±20% | tras 24 h | 94% | 1 | 40.86 $ | -9.42% (-84%/año) | -1.08% (-18%/año) |

## ARB BTC 0.05
Precio 48,212.91 (-21.5% desde el inicio) · mitad/mitad sin LP: -10.75%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 125.06 $ | -20.18% (-98%/año) | -1.13% (-19%/año) |
| ±5% | tras 24 h | 70% | 3 | 70.03 $ | -17.92% (-97%/año) | -6.61% (-71%/año) |
| ±10% | al salir | 95% | 3 | 72.81 $ | -16.34% (-96%/año) | -4.16% (-54%/año) |
| ±10% | tras 24 h | 82% | 2 | 44.82 $ | -18.39% (-98%/año) | -5.82% (-67%/año) |
| ±20% | al salir | 98% | 1 | 45.44 $ | -11.60% (-89%/año) | -2.51% (-37%/año) |
| ±20% | tras 24 h | 91% | 1 | 24.24 $ | -22.23% (-99%/año) | -2.41% (-36%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
