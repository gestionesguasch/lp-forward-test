# Prueba en vivo de LP concentrado

**Actualizado:** 11/12/2026 04:40 UTC · **20.7 días de datos** · 55 lecturas · huecos: 212

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,455.09 (-16.0% desde el inicio) · mitad/mitad sin LP: -7.98%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 233.21 $ | -4.37% (-55%/año) | +2.76% (+62%/año) |
| ±5% | tras 24 h | 71% | 2 | 140.98 $ | -2.74% (-39%/año) | +1.18% (+23%/año) |
| ±10% | al salir | 96% | 3 | 152.95 $ | -5.19% (-61%/año) | +3.80% (+93%/año) |
| ±10% | tras 24 h | 86% | 1 | 122.89 $ | -0.18% (-3%/año) | +2.83% (+64%/año) |
| ±20% | al salir | 99% | 1 | 80.37 $ | -5.58% (-64%/año) | +1.57% (+32%/año) |
| ±20% | tras 24 h | 94% | 1 | 58.05 $ | -8.21% (-78%/año) | +0.88% (+17%/año) |

## BASE ETH 0.05
Precio 1,456.75 (-15.8% desde el inicio) · mitad/mitad sin LP: -7.91%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 228.90 $ | -2.24% (-33%/año) | +1.27% (+25%/año) |
| ±5% | tras 24 h | 65% | 2 | 129.36 $ | -3.86% (-50%/año) | +0.13% (+2%/año) |
| ±10% | al salir | 96% | 3 | 143.64 $ | -5.58% (-64%/año) | +2.74% (+61%/año) |
| ±10% | tras 24 h | 85% | 2 | 83.06 $ | -5.87% (-66%/año) | -1.80% (-27%/año) |
| ±20% | al salir | 99% | 1 | 75.21 $ | -5.81% (-65%/año) | +0.82% (+16%/año) |
| ±20% | tras 24 h | 94% | 1 | 53.33 $ | -8.47% (-79%/año) | +0.12% (+2%/año) |

## ARB ETH 0.05
Precio 1,456.75 (-15.8% desde el inicio) · mitad/mitad sin LP: -7.92%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 166.95 $ | -8.27% (-78%/año) | -4.19% (-53%/año) |
| ±5% | tras 24 h | 65% | 2 | 97.88 $ | -7.02% (-72%/año) | -2.87% (-40%/año) |
| ±10% | al salir | 96% | 3 | 102.10 $ | -9.80% (-84%/año) | -1.29% (-21%/año) |
| ±10% | tras 24 h | 86% | 1 | 79.91 $ | -4.11% (-52%/año) | -1.77% (-27%/año) |
| ±20% | al salir | 99% | 1 | 54.75 $ | -7.79% (-76%/año) | -1.20% (-19%/año) |
| ±20% | tras 24 h | 94% | 1 | 42.00 $ | -9.66% (-83%/año) | -0.97% (-16%/año) |

## ARB BTC 0.05
Precio 46,909.85 (-23.6% desde el inicio) · mitad/mitad sin LP: -11.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 90% | 8 | 126.74 $ | -22.19% (-99%/año) | -1.14% (-18%/año) |
| ±5% | tras 24 h | 71% | 3 | 73.47 $ | -18.33% (-97%/año) | -6.59% (-70%/año) |
| ±10% | al salir | 95% | 3 | 74.63 $ | -17.94% (-97%/año) | -4.14% (-53%/año) |
| ±10% | tras 24 h | 83% | 2 | 46.61 $ | -18.48% (-97%/año) | -5.81% (-65%/año) |
| ±20% | al salir | 98% | 1 | 46.43 $ | -13.03% (-91%/año) | -2.50% (-36%/año) |
| ±20% | tras 24 h | 92% | 1 | 25.16 $ | -22.54% (-99%/año) | -2.40% (-35%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
