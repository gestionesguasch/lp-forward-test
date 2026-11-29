# Prueba en vivo de LP concentrado

**Actualizado:** 29/11/2026 11:03 UTC · **9.0 días de datos** · 30 lecturas · huecos: 112

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,623.05 (-6.2% desde el inicio) · mitad/mitad sin LP: -3.12%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 48.68 $ | -3.30% (-75%/año) | -1.47% (-45%/año) |
| ±5% | tras 24 h | 74% | 0 | 34.08 $ | -1.81% (-52%/año) | -2.11% (-58%/año) |
| ±10% | al salir | 100% | 0 | 28.21 $ | -1.52% (-46%/año) | -0.83% (-29%/año) |
| ±10% | tras 24 h | 100% | 0 | 28.21 $ | -1.52% (-46%/año) | -0.83% (-29%/año) |
| ±20% | al salir | 100% | 0 | 15.58 $ | -2.31% (-61%/año) | -0.51% (-19%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.58 $ | -2.31% (-61%/año) | -0.51% (-19%/año) |

## BASE ETH 0.05
Precio 1,627.18 (-6.0% desde el inicio) · mitad/mitad sin LP: -2.99%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 46.23 $ | -2.88% (-70%/año) | -1.75% (-51%/año) |
| ±5% | tras 24 h | 74% | 0 | 33.14 $ | -1.54% (-47%/año) | -2.35% (-62%/año) |
| ±10% | al salir | 100% | 0 | 27.13 $ | -1.29% (-41%/año) | -1.07% (-36%/año) |
| ±10% | tras 24 h | 100% | 0 | 27.13 $ | -1.29% (-41%/año) | -1.07% (-36%/año) |
| ±20% | al salir | 100% | 0 | 14.54 $ | -2.10% (-58%/año) | -0.52% (-19%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.54 $ | -2.10% (-58%/año) | -0.52% (-19%/año) |

## ARB ETH 0.05
Precio 1,627.14 (-6.0% desde el inicio) · mitad/mitad sin LP: -2.99%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 47.10 $ | -2.81% (-69%/año) | -1.68% (-50%/año) |
| ±5% | tras 24 h | 74% | 0 | 34.57 $ | -1.40% (-44%/año) | -2.22% (-60%/año) |
| ±10% | al salir | 100% | 0 | 27.56 $ | -1.26% (-40%/año) | -1.04% (-35%/año) |
| ±10% | tras 24 h | 100% | 0 | 27.56 $ | -1.26% (-40%/año) | -1.04% (-35%/año) |
| ±20% | al salir | 100% | 0 | 14.77 $ | -2.08% (-58%/año) | -0.50% (-19%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.77 $ | -2.08% (-58%/año) | -0.50% (-19%/año) |

## ARB BTC 0.05
Precio 58,845.01 (-4.2% desde el inicio) · mitad/mitad sin LP: -2.09%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 30.07 $ | -3.14% (-73%/año) | -1.40% (-44%/año) |
| ±5% | tras 24 h | 89% | 0 | 25.00 $ | -0.55% (-20%/año) | -1.46% (-45%/año) |
| ±10% | al salir | 100% | 0 | 16.91 $ | -0.92% (-32%/año) | -0.67% (-24%/año) |
| ±10% | tras 24 h | 100% | 0 | 16.91 $ | -0.92% (-32%/año) | -0.67% (-24%/año) |
| ±20% | al salir | 100% | 0 | 9.04 $ | -1.49% (-46%/año) | -0.22% (-9%/año) |
| ±20% | tras 24 h | 100% | 0 | 9.04 $ | -1.49% (-46%/año) | -0.22% (-9%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
