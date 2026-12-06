# Prueba en vivo de LP concentrado

**Actualizado:** 06/12/2026 20:56 UTC · **16.4 días de datos** · 46 lecturas · huecos: 176

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,453.42 (-16.0% desde el inicio) · mitad/mitad sin LP: -8.02%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 209.29 $ | -4.39% (-63%/año) | +2.55% (+75%/año) |
| ±5% | tras 24 h | 67% | 2 | 118.51 $ | -5.00% (-68%/año) | +0.67% (+16%/año) |
| ±10% | al salir | 94% | 3 | 137.93 $ | -6.74% (-79%/año) | +3.58% (+119%/año) |
| ±10% | tras 24 h | 82% | 1 | 107.91 $ | -1.77% (-33%/año) | +2.57% (+76%/año) |
| ±20% | al salir | 99% | 1 | 72.59 $ | -6.41% (-77%/año) | +1.44% (+38%/año) |
| ±20% | tras 24 h | 92% | 1 | 50.31 $ | -9.03% (-88%/año) | +0.76% (+18%/año) |

## BASE ETH 0.05
Precio 1,450.75 (-16.2% desde el inicio) · mitad/mitad sin LP: -8.09%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 201.65 $ | -4.13% (-61%/año) | +1.30% (+33%/año) |
| ±5% | tras 24 h | 67% | 2 | 112.12 $ | -5.62% (-72%/año) | -0.01% (-0%/año) |
| ±10% | al salir | 94% | 3 | 128.99 $ | -7.22% (-81%/año) | +2.67% (+80%/año) |
| ±10% | tras 24 h | 82% | 2 | 68.42 $ | -7.44% (-82%/año) | -1.86% (-34%/año) |
| ±20% | al salir | 99% | 1 | 67.48 $ | -6.74% (-79%/año) | +0.77% (+19%/año) |
| ±20% | tras 24 h | 92% | 1 | 45.64 $ | -9.38% (-89%/año) | +0.07% (+2%/año) |

## ARB ETH 0.05
Precio 1,450.73 (-16.2% desde el inicio) · mitad/mitad sin LP: -8.09%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 142.64 $ | -9.91% (-90%/año) | -4.04% (-60%/año) |
| ±5% | tras 24 h | 67% | 2 | 82.07 $ | -8.63% (-87%/año) | -2.94% (-49%/año) |
| ±10% | al salir | 94% | 3 | 88.86 $ | -11.29% (-93%/año) | -1.28% (-25%/año) |
| ±10% | tras 24 h | 82% | 1 | 66.10 $ | -5.81% (-74%/año) | -1.79% (-33%/año) |
| ±20% | al salir | 99% | 1 | 47.52 $ | -8.67% (-87%/año) | -1.21% (-24%/año) |
| ±20% | tras 24 h | 92% | 1 | 34.81 $ | -10.53% (-92%/año) | -0.98% (-20%/año) |

## ARB BTC 0.05
Precio 46,643.00 (-24.1% desde el inicio) · mitad/mitad sin LP: -12.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 109.84 $ | -20.03% (-99%/año) | -0.87% (-18%/año) |
| ±5% | tras 24 h | 75% | 2 | 62.39 $ | -19.49% (-99%/año) | -6.26% (-76%/año) |
| ±10% | al salir | 96% | 2 | 64.59 $ | -15.76% (-98%/año) | -3.82% (-58%/año) |
| ±10% | tras 24 h | 82% | 2 | 37.17 $ | -19.52% (-99%/año) | -6.09% (-75%/año) |
| ±20% | al salir | 98% | 1 | 40.27 $ | -13.98% (-97%/año) | -2.30% (-41%/año) |
| ±20% | tras 24 h | 89% | 1 | 19.50 $ | -23.21% (-100%/año) | -2.30% (-41%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
