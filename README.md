# Prueba en vivo de LP concentrado

**Actualizado:** 05/12/2026 16:31 UTC · **15.2 días de datos** · 42 lecturas · huecos: 160

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,285.38 (-25.8% desde el inicio) · mitad/mitad sin LP: -12.88%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 195.50 $ | -7.89% (-86%/año) | +2.96% (+102%/año) |
| ±5% | tras 24 h | 67% | 1 | 112.44 $ | -13.83% (-97%/año) | +0.66% (+17%/año) |
| ±10% | al salir | 95% | 2 | 130.79 $ | -9.85% (-92%/año) | +4.12% (+164%/año) |
| ±10% | tras 24 h | 85% | 1 | 105.38 $ | -12.42% (-96%/año) | +2.34% (+74%/año) |
| ±20% | al salir | 99% | 1 | 68.46 $ | -13.06% (-97%/año) | +1.62% (+47%/año) |
| ±20% | tras 24 h | 95% | 0 | 48.57 $ | -17.49% (-99%/año) | +0.86% (+23%/año) |

## BASE ETH 0.05
Precio 1,287.26 (-25.6% desde el inicio) · mitad/mitad sin LP: -12.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 186.37 $ | -7.89% (-86%/año) | +1.56% (+45%/año) |
| ±5% | tras 24 h | 67% | 1 | 104.35 $ | -14.38% (-98%/año) | -0.25% (-6%/año) |
| ±10% | al salir | 95% | 2 | 121.55 $ | -10.43% (-93%/año) | +3.05% (+106%/año) |
| ±10% | tras 24 h | 83% | 1 | 64.49 $ | -16.15% (-99%/año) | -1.96% (-38%/año) |
| ±20% | al salir | 99% | 1 | 63.12 $ | -13.30% (-97%/año) | +0.92% (+25%/año) |
| ±20% | tras 24 h | 95% | 0 | 43.58 $ | -17.72% (-99%/año) | +0.04% (+1%/año) |

## ARB ETH 0.05
Precio 1,287.36 (-25.6% desde el inicio) · mitad/mitad sin LP: -12.81%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 129.35 $ | -13.35% (-97%/año) | -3.68% (-59%/año) |
| ±5% | tras 24 h | 67% | 1 | 75.78 $ | -17.10% (-99%/año) | -3.02% (-52%/año) |
| ±10% | al salir | 95% | 2 | 82.18 $ | -14.31% (-98%/año) | -0.87% (-19%/año) |
| ±10% | tras 24 h | 85% | 1 | 63.57 $ | -16.18% (-99%/año) | -2.01% (-39%/año) |
| ±20% | al salir | 99% | 1 | 43.53 $ | -15.17% (-98%/año) | -1.04% (-22%/año) |
| ±20% | tras 24 h | 95% | 0 | 33.08 $ | -18.77% (-99%/año) | -0.97% (-21%/año) |

## ARB BTC 0.05
Precio 42,311.04 (-31.1% desde el inicio) · mitad/mitad sin LP: -15.55%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 5 | 100.14 $ | -22.09% (-100%/año) | -1.19% (-25%/año) |
| ±5% | tras 24 h | 77% | 1 | 58.70 $ | -24.18% (-100%/año) | -5.58% (-75%/año) |
| ±10% | al salir | 95% | 2 | 58.88 $ | -20.80% (-100%/año) | -3.66% (-59%/año) |
| ±10% | tras 24 h | 83% | 1 | 34.52 $ | -24.67% (-100%/año) | -5.79% (-76%/año) |
| ±20% | al salir | 97% | 1 | 37.14 $ | -20.92% (-100%/año) | -2.23% (-42%/año) |
| ±20% | tras 24 h | 89% | 1 | 16.63 $ | -26.22% (-100%/año) | -2.22% (-42%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
