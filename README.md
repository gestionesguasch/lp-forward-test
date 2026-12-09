# Prueba en vivo de LP concentrado

**Actualizado:** 09/12/2026 23:23 UTC · **19.5 días de datos** · 53 lecturas · huecos: 204

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,508.13 (-12.9% desde el inicio) · mitad/mitad sin LP: -6.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 227.07 $ | -2.65% (-40%/año) | +2.49% (+59%/año) |
| ±5% | tras 24 h | 70% | 2 | 136.18 $ | -3.11% (-45%/año) | +0.76% (+15%/año) |
| ±10% | al salir | 95% | 3 | 149.73 $ | -4.29% (-56%/año) | +3.66% (+96%/año) |
| ±10% | tras 24 h | 85% | 1 | 119.68 $ | +1.94% (+43%/año) | +2.68% (+64%/año) |
| ±20% | al salir | 99% | 1 | 78.71 $ | -4.54% (-58%/año) | +1.50% (+32%/año) |
| ±20% | tras 24 h | 93% | 1 | 56.40 $ | -7.22% (-75%/año) | +0.81% (+16%/año) |

## BASE ETH 0.05
Precio 1,509.09 (-12.8% desde el inicio) · mitad/mitad sin LP: -6.40%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 222.42 $ | -1.26% (-21%/año) | +0.98% (+20%/año) |
| ±5% | tras 24 h | 68% | 2 | 127.19 $ | -4.05% (-54%/año) | -0.06% (-1%/año) |
| ±10% | al salir | 95% | 3 | 140.36 $ | -4.74% (-60%/año) | +2.59% (+61%/año) |
| ±10% | tras 24 h | 85% | 2 | 79.78 $ | -5.56% (-66%/año) | -1.95% (-31%/año) |
| ±20% | al salir | 99% | 1 | 73.48 $ | -4.80% (-60%/año) | +0.74% (+15%/año) |
| ±20% | tras 24 h | 93% | 1 | 51.60 $ | -7.53% (-77%/año) | +0.04% (+1%/año) |

## ARB ETH 0.05
Precio 1,509.09 (-12.8% desde el inicio) · mitad/mitad sin LP: -6.40%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 161.08 $ | -7.33% (-76%/año) | -4.44% (-57%/año) |
| ±5% | tras 24 h | 68% | 2 | 95.80 $ | -7.20% (-75%/año) | -3.05% (-44%/año) |
| ±10% | al salir | 95% | 3 | 99.07 $ | -8.99% (-83%/año) | -1.43% (-24%/año) |
| ±10% | tras 24 h | 85% | 1 | 76.75 $ | -2.01% (-32%/año) | -1.92% (-30%/año) |
| ±20% | al salir | 99% | 1 | 53.09 $ | -6.76% (-73%/año) | -1.28% (-21%/año) |
| ±20% | tras 24 h | 93% | 1 | 40.35 $ | -8.74% (-82%/año) | -1.05% (-18%/año) |

## ARB BTC 0.05
Precio 50,318.96 (-18.1% desde el inicio) · mitad/mitad sin LP: -9.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 7 | 123.38 $ | -17.87% (-98%/año) | -0.53% (-10%/año) |
| ±5% | tras 24 h | 71% | 3 | 69.17 $ | -17.85% (-97%/año) | -6.53% (-72%/año) |
| ±10% | al salir | 95% | 3 | 71.89 $ | -14.23% (-94%/año) | -3.83% (-52%/año) |
| ±10% | tras 24 h | 83% | 2 | 44.37 $ | -18.41% (-98%/año) | -5.84% (-68%/año) |
| ±20% | al salir | 98% | 1 | 44.93 $ | -9.54% (-85%/año) | -2.33% (-36%/año) |
| ±20% | tras 24 h | 91% | 1 | 23.78 $ | -21.98% (-99%/año) | -2.24% (-35%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
