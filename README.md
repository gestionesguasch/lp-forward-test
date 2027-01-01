# Prueba en vivo de LP concentrado

**Actualizado:** 01/01/2027 02:53 UTC · **41.6 días de datos** · 129 lecturas · huecos: 508

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,589.10 (-8.2% desde el inicio) · mitad/mitad sin LP: -4.11%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 310.23 $ | -2.66% (-21%/año) | +0.00% (+0%/año) |
| ±5% | tras 24 h | 78% | 3 | 209.61 $ | +4.86% (+52%/año) | -1.73% (-14%/año) |
| ±10% | al salir | 98% | 4 | 198.11 $ | +1.04% (+9%/año) | +2.22% (+21%/año) |
| ±10% | tras 24 h | 86% | 3 | 160.61 $ | +1.61% (+15%/año) | +0.83% (+8%/año) |
| ±20% | al salir | 100% | 1 | 103.84 $ | -0.79% (-7%/año) | +0.90% (+8%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.44 $ | -3.56% (-27%/año) | +0.21% (+2%/año) |

## BASE ETH 0.05
Precio 1,591.76 (-8.0% desde el inicio) · mitad/mitad sin LP: -4.01%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 333.38 $ | +2.68% (+26%/año) | +0.00% (+0%/año) |
| ±5% | tras 24 h | 69% | 5 | 202.08 $ | -0.49% (-4%/año) | -1.69% (-14%/año) |
| ±10% | al salir | 97% | 4 | 199.54 $ | +1.92% (+18%/año) | +1.95% (+18%/año) |
| ±10% | tras 24 h | 90% | 3 | 136.74 $ | +1.38% (+13%/año) | -2.50% (-20%/año) |
| ±20% | al salir | 100% | 1 | 104.76 $ | -0.43% (-4%/año) | +0.58% (+5%/año) |
| ±20% | tras 24 h | 97% | 1 | 82.68 $ | -3.32% (-26%/año) | -0.09% (-1%/año) |

## ARB ETH 0.05
Precio 1,591.46 (-8.0% desde el inicio) · mitad/mitad sin LP: -4.02%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 258.47 $ | -4.38% (-32%/año) | -6.03% (-42%/año) |
| ±5% | tras 24 h | 69% | 5 | 149.07 $ | -5.67% (-40%/año) | -6.53% (-45%/año) |
| ±10% | al salir | 97% | 4 | 151.27 $ | -3.07% (-24%/año) | -2.45% (-20%/año) |
| ±10% | tras 24 h | 86% | 3 | 113.76 $ | -2.83% (-22%/año) | -3.98% (-30%/año) |
| ±20% | al salir | 100% | 1 | 81.62 $ | -2.66% (-21%/año) | -1.63% (-13%/año) |
| ±20% | tras 24 h | 97% | 1 | 68.72 $ | -4.82% (-35%/año) | -1.43% (-12%/año) |

## ARB BTC 0.05
Precio 49,270.94 (-19.8% desde el inicio) · mitad/mitad sin LP: -9.89%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 11 | 175.79 $ | -19.17% (-85%/año) | -3.29% (-25%/año) |
| ±5% | tras 24 h | 77% | 4 | 117.05 $ | -14.03% (-73%/año) | -9.17% (-57%/año) |
| ±10% | al salir | 96% | 5 | 101.83 $ | -16.82% (-80%/año) | -5.27% (-38%/año) |
| ±10% | tras 24 h | 88% | 3 | 73.17 $ | -15.69% (-78%/año) | -6.90% (-47%/año) |
| ±20% | al salir | 99% | 1 | 62.12 $ | -8.81% (-55%/año) | -2.87% (-23%/año) |
| ±20% | tras 24 h | 94% | 1 | 39.10 $ | -20.54% (-87%/año) | -2.87% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
