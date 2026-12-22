# Prueba en vivo de LP concentrado

**Actualizado:** 22/12/2026 06:32 UTC · **31.8 días de datos** · 90 lecturas · huecos: 352

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,462.09 (-15.5% desde el inicio) · mitad/mitad sin LP: -7.77%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 278.05 $ | -8.17% (-62%/año) | +1.42% (+18%/año) |
| ±5% | tras 24 h | 74% | 3 | 178.22 $ | -3.88% (-37%/año) | -0.17% (-2%/año) |
| ±10% | al salir | 97% | 3 | 179.68 $ | -2.32% (-24%/año) | +3.10% (+42%/año) |
| ±10% | tras 24 h | 82% | 3 | 142.18 $ | -5.29% (-46%/año) | +1.50% (+19%/año) |
| ±20% | al salir | 100% | 1 | 94.21 $ | -4.02% (-38%/año) | +1.25% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 71.84 $ | -6.66% (-55%/año) | +0.56% (+7%/año) |

## BASE ETH 0.05
Precio 1,460.03 (-15.6% desde el inicio) · mitad/mitad sin LP: -7.82%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 289.94 $ | -4.16% (-39%/año) | +1.15% (+14%/año) |
| ±5% | tras 24 h | 61% | 5 | 162.93 $ | -9.08% (-67%/año) | -1.03% (-11%/año) |
| ±10% | al salir | 97% | 3 | 177.25 $ | -2.13% (-22%/año) | +2.63% (+35%/año) |
| ±10% | tras 24 h | 87% | 3 | 113.97 $ | -5.67% (-49%/año) | -1.95% (-20%/año) |
| ±20% | al salir | 100% | 1 | 92.96 $ | -3.95% (-37%/año) | +0.87% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.95 $ | -6.63% (-55%/año) | +0.16% (+2%/año) |

## ARB ETH 0.05
Precio 1,460.06 (-15.6% desde el inicio) · mitad/mitad sin LP: -7.82%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 227.47 $ | -9.81% (-69%/año) | -4.02% (-38%/año) |
| ±5% | tras 24 h | 61% | 5 | 120.86 $ | -12.97% (-80%/año) | -4.96% (-44%/año) |
| ±10% | al salir | 97% | 3 | 135.03 $ | -6.42% (-53%/año) | -1.32% (-14%/año) |
| ±10% | tras 24 h | 82% | 3 | 97.06 $ | -9.54% (-68%/año) | -2.94% (-29%/año) |
| ±20% | al salir | 100% | 1 | 72.73 $ | -5.90% (-50%/año) | -1.07% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 59.88 $ | -7.79% (-61%/año) | -0.89% (-10%/año) |

## ARB BTC 0.05
Precio 44,851.88 (-27.0% desde el inicio) · mitad/mitad sin LP: -13.49%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 154.55 $ | -24.78% (-96%/año) | -1.55% (-16%/año) |
| ±5% | tras 24 h | 77% | 3 | 98.63 $ | -18.32% (-90%/año) | -7.11% (-57%/año) |
| ±10% | al salir | 95% | 4 | 90.37 $ | -19.75% (-92%/año) | -4.33% (-40%/año) |
| ±10% | tras 24 h | 89% | 2 | 63.07 $ | -17.96% (-90%/año) | -5.83% (-50%/año) |
| ±20% | al salir | 99% | 1 | 55.60 $ | -14.92% (-84%/año) | -2.46% (-25%/año) |
| ±20% | tras 24 h | 95% | 1 | 33.58 $ | -22.68% (-95%/año) | -2.39% (-24%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
