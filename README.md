# Prueba en vivo de LP concentrado

**Actualizado:** 05/12/2026 22:48 UTC · **15.4 días de datos** · 43 lecturas · huecos: 164

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,330.13 (-23.2% desde el inicio) · mitad/mitad sin LP: -11.58%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 201.85 $ | -6.25% (-78%/año) | +3.04% (+103%/año) |
| ±5% | tras 24 h | 66% | 1 | 112.44 $ | -11.00% (-94%/año) | +0.67% (+17%/año) |
| ±10% | al salir | 95% | 2 | 134.03 $ | -8.26% (-87%/año) | +4.16% (+162%/año) |
| ±10% | tras 24 h | 84% | 1 | 105.38 $ | -9.59% (-91%/año) | +2.38% (+74%/año) |
| ±20% | al salir | 99% | 1 | 70.14 $ | -10.86% (-93%/año) | +1.65% (+47%/año) |
| ±20% | tras 24 h | 93% | 0 | 48.57 $ | -14.78% (-98%/año) | +0.87% (+23%/año) |

## BASE ETH 0.05
Precio 1,327.60 (-23.3% desde el inicio) · mitad/mitad sin LP: -11.64%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 192.42 $ | -6.29% (-78%/año) | +1.70% (+49%/año) |
| ±5% | tras 24 h | 66% | 1 | 104.35 $ | -11.83% (-95%/año) | -0.24% (-6%/año) |
| ±10% | al salir | 95% | 2 | 124.62 $ | -8.96% (-89%/año) | +3.13% (+107%/año) |
| ±10% | tras 24 h | 82% | 1 | 64.49 $ | -13.59% (-97%/año) | -1.95% (-37%/año) |
| ±20% | al salir | 99% | 1 | 64.70 $ | -11.29% (-94%/año) | +0.96% (+25%/año) |
| ±20% | tras 24 h | 93% | 0 | 43.58 $ | -15.28% (-98%/año) | +0.04% (+1%/año) |

## ARB ETH 0.05
Precio 1,327.71 (-23.3% desde el inicio) · mitad/mitad sin LP: -11.64%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 135.31 $ | -11.82% (-95%/año) | -3.52% (-57%/año) |
| ±5% | tras 24 h | 66% | 1 | 75.78 $ | -14.57% (-98%/año) | -3.02% (-52%/año) |
| ±10% | al salir | 95% | 2 | 85.26 $ | -12.89% (-96%/año) | -0.79% (-17%/año) |
| ±10% | tras 24 h | 84% | 1 | 63.57 $ | -13.64% (-97%/año) | -1.99% (-38%/año) |
| ±20% | al salir | 99% | 1 | 45.17 $ | -13.16% (-96%/año) | -0.99% (-21%/año) |
| ±20% | tras 24 h | 93% | 0 | 33.08 $ | -16.33% (-99%/año) | -0.97% (-21%/año) |

## ARB BTC 0.05
Precio 43,179.91 (-29.7% desde el inicio) · mitad/mitad sin LP: -14.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 104.14 $ | -21.06% (-100%/año) | -0.96% (-20%/año) |
| ±5% | tras 24 h | 75% | 1 | 58.70 $ | -22.67% (-100%/año) | -5.58% (-74%/año) |
| ±10% | al salir | 96% | 2 | 60.96 $ | -19.36% (-99%/año) | -3.53% (-57%/año) |
| ±10% | tras 24 h | 82% | 1 | 34.52 $ | -23.15% (-100%/año) | -5.79% (-76%/año) |
| ±20% | al salir | 97% | 1 | 38.28 $ | -19.30% (-99%/año) | -2.15% (-40%/año) |
| ±20% | tras 24 h | 89% | 1 | 17.67 $ | -25.40% (-100%/año) | -2.16% (-40%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
