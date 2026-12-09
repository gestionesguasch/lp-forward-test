# Prueba en vivo de LP concentrado

**Actualizado:** 09/12/2026 08:01 UTC · **18.8 días de datos** · 52 lecturas · huecos: 200

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,436.75 (-17.0% desde el inicio) · mitad/mitad sin LP: -8.51%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 6 | 223.51 $ | -3.19% (-47%/año) | +3.19% (+84%/año) |
| ±5% | tras 24 h | 71% | 2 | 132.64 $ | -3.81% (-53%/año) | +1.30% (+29%/año) |
| ±10% | al salir | 95% | 3 | 145.80 $ | -6.48% (-73%/año) | +3.94% (+111%/año) |
| ±10% | tras 24 h | 85% | 1 | 115.76 $ | -1.89% (-31%/año) | +2.96% (+76%/año) |
| ±20% | al salir | 99% | 1 | 76.67 $ | -6.45% (-73%/año) | +1.64% (+37%/año) |
| ±20% | tras 24 h | 93% | 1 | 54.37 $ | -9.06% (-84%/año) | +0.95% (+20%/año) |

## BASE ETH 0.05
Precio 1,435.71 (-17.0% desde el inicio) · mitad/mitad sin LP: -8.52%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 215.36 $ | -4.60% (-60%/año) | +1.70% (+39%/año) |
| ±5% | tras 24 h | 68% | 2 | 123.67 $ | -4.63% (-60%/año) | +0.45% (+9%/año) |
| ±10% | al salir | 95% | 3 | 136.78 $ | -6.92% (-75%/año) | +2.95% (+76%/año) |
| ±10% | tras 24 h | 84% | 2 | 76.21 $ | -6.98% (-75%/año) | -1.58% (-27%/año) |
| ±20% | al salir | 99% | 1 | 71.59 $ | -6.75% (-74%/año) | +0.94% (+20%/año) |
| ±20% | tras 24 h | 93% | 1 | 49.73 $ | -9.36% (-85%/año) | +0.24% (+5%/año) |

## ARB ETH 0.05
Precio 1,435.66 (-17.0% desde el inicio) · mitad/mitad sin LP: -8.52%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 155.21 $ | -10.39% (-88%/año) | -3.69% (-52%/año) |
| ±5% | tras 24 h | 68% | 2 | 92.81 $ | -7.72% (-79%/año) | -2.53% (-39%/año) |
| ±10% | al salir | 95% | 3 | 96.04 $ | -11.03% (-90%/año) | -1.04% (-18%/año) |
| ±10% | tras 24 h | 85% | 1 | 73.59 $ | -5.90% (-69%/año) | -1.50% (-25%/año) |
| ±20% | al salir | 99% | 1 | 51.44 $ | -8.69% (-83%/año) | -1.06% (-19%/año) |
| ±20% | tras 24 h | 93% | 1 | 38.71 $ | -10.52% (-88%/año) | -0.83% (-15%/año) |

## ARB BTC 0.05
Precio 48,174.34 (-21.6% desde el inicio) · mitad/mitad sin LP: -10.78%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 6 | 121.15 $ | -18.13% (-98%/año) | -0.29% (-5%/año) |
| ±5% | tras 24 h | 71% | 3 | 66.90 $ | -18.25% (-98%/año) | -6.16% (-71%/año) |
| ±10% | al salir | 96% | 2 | 70.69 $ | -14.51% (-95%/año) | -3.51% (-50%/año) |
| ±10% | tras 24 h | 84% | 2 | 43.18 $ | -18.55% (-98%/año) | -5.78% (-68%/año) |
| ±20% | al salir | 98% | 1 | 43.62 $ | -11.82% (-91%/año) | -2.11% (-34%/año) |
| ±20% | tras 24 h | 91% | 1 | 22.57 $ | -22.41% (-99%/año) | -2.14% (-34%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
