# Prueba en vivo de LP concentrado

**Actualizado:** 03/12/2026 13:17 UTC · **13.0 días de datos** · 37 lecturas · huecos: 140

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,528.74 (-11.7% desde el inicio) · mitad/mitad sin LP: -5.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 3 | 78.32 $ | -5.88% (-82%/año) | -2.01% (-43%/año) |
| ±5% | tras 24 h | 77% | 0 | 63.71 $ | -4.35% (-71%/año) | -0.99% (-24%/año) |
| ±10% | al salir | 96% | 1 | 44.05 $ | -5.38% (-79%/año) | -1.58% (-36%/año) |
| ±10% | tras 24 h | 96% | 0 | 44.05 $ | -5.22% (-78%/año) | -1.43% (-33%/año) |
| ±20% | al salir | 100% | 0 | 29.08 $ | -5.18% (-77%/año) | -0.37% (-10%/año) |
| ±20% | tras 24 h | 100% | 0 | 29.08 $ | -5.18% (-77%/año) | -0.37% (-10%/año) |

## BASE ETH 0.05
Precio 1,526.76 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.89%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 3 | 74.47 $ | -5.76% (-81%/año) | -2.52% (-51%/año) |
| ±5% | tras 24 h | 77% | 0 | 61.12 $ | -4.61% (-73%/año) | -1.19% (-28%/año) |
| ±10% | al salir | 96% | 1 | 42.12 $ | -5.46% (-79%/año) | -1.91% (-42%/año) |
| ±10% | tras 24 h | 96% | 0 | 42.12 $ | -5.43% (-79%/año) | -1.87% (-41%/año) |
| ±20% | al salir | 100% | 0 | 27.28 $ | -5.30% (-78%/año) | -0.44% (-12%/año) |
| ±20% | tras 24 h | 100% | 0 | 27.28 $ | -5.30% (-78%/año) | -0.44% (-12%/año) |

## ARB ETH 0.05
Precio 1,526.90 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.89%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 3 | 65.78 $ | -6.64% (-85%/año) | -3.41% (-62%/año) |
| ±5% | tras 24 h | 77% | 0 | 52.81 $ | -5.44% (-79%/año) | -2.03% (-44%/año) |
| ±10% | al salir | 96% | 1 | 37.48 $ | -5.93% (-82%/año) | -2.39% (-49%/año) |
| ±10% | tras 24 h | 96% | 0 | 37.48 $ | -5.89% (-82%/año) | -2.35% (-49%/año) |
| ±20% | al salir | 100% | 0 | 22.05 $ | -5.83% (-81%/año) | -0.97% (-24%/año) |
| ±20% | tras 24 h | 100% | 0 | 22.05 $ | -5.83% (-81%/año) | -0.97% (-24%/año) |

## ARB BTC 0.05
Precio 52,131.23 (-15.1% desde el inicio) · mitad/mitad sin LP: -7.56%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 44.19 $ | -12.78% (-98%/año) | -2.83% (-55%/año) |
| ±5% | tras 24 h | 88% | 0 | 39.15 $ | -10.17% (-95%/año) | -3.52% (-63%/año) |
| ±10% | al salir | 96% | 1 | 24.33 $ | -10.69% (-96%/año) | -3.76% (-66%/año) |
| ±10% | tras 24 h | 96% | 0 | 24.33 $ | -10.65% (-96%/año) | -3.73% (-65%/año) |
| ±20% | al salir | 100% | 0 | 14.75 $ | -9.67% (-94%/año) | -2.30% (-48%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.75 $ | -9.67% (-94%/año) | -2.30% (-48%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
