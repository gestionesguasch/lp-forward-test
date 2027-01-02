# Prueba en vivo de LP concentrado

**Actualizado:** 02/01/2027 00:11 UTC · **42.5 días de datos** · 132 lecturas · huecos: 520

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,542.84 (-10.9% desde el inicio) · mitad/mitad sin LP: -5.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 313.17 $ | -3.81% (-28%/año) | -0.76% (-6%/año) |
| ±5% | tras 24 h | 78% | 3 | 212.91 $ | +3.92% (+39%/año) | -2.58% (-20%/año) |
| ±10% | al salir | 98% | 4 | 199.82 $ | -0.50% (-4%/año) | +1.86% (+17%/año) |
| ±10% | tras 24 h | 86% | 3 | 162.30 $ | +0.34% (+3%/año) | +0.47% (+4%/año) |
| ±20% | al salir | 100% | 1 | 104.72 $ | -1.32% (-11%/año) | +0.67% (+6%/año) |
| ±20% | tras 24 h | 97% | 1 | 82.32 $ | -4.05% (-30%/año) | -0.02% (-0%/año) |

## BASE ETH 0.05
Precio 1,540.11 (-11.0% desde el inicio) · mitad/mitad sin LP: -5.51%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 336.64 $ | +1.25% (+11%/año) | -0.92% (-8%/año) |
| ±5% | tras 24 h | 69% | 5 | 205.19 $ | -1.16% (-10%/año) | -2.58% (-20%/año) |
| ±10% | al salir | 97% | 4 | 201.24 $ | +0.23% (+2%/año) | +1.47% (+13%/año) |
| ±10% | tras 24 h | 90% | 3 | 138.40 $ | +0.13% (+1%/año) | -2.97% (-23%/año) |
| ±20% | al salir | 100% | 1 | 105.63 $ | -1.03% (-8%/año) | +0.34% (+3%/año) |
| ±20% | tras 24 h | 97% | 1 | 83.54 $ | -3.84% (-29%/año) | -0.34% (-3%/año) |

## ARB ETH 0.05
Precio 1,540.10 (-11.0% desde el inicio) · mitad/mitad sin LP: -5.51%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 260.89 $ | -5.79% (-40%/año) | -6.94% (-46%/año) |
| ±5% | tras 24 h | 69% | 5 | 151.46 $ | -6.37% (-43%/año) | -7.44% (-49%/año) |
| ±10% | al salir | 97% | 4 | 152.56 $ | -4.70% (-34%/año) | -2.95% (-23%/año) |
| ±10% | tras 24 h | 86% | 3 | 115.04 $ | -4.24% (-31%/año) | -4.46% (-32%/año) |
| ±20% | al salir | 100% | 1 | 82.30 $ | -3.28% (-25%/año) | -1.89% (-15%/año) |
| ±20% | tras 24 h | 97% | 1 | 69.40 $ | -5.34% (-38%/año) | -1.69% (-14%/año) |

## ARB BTC 0.05
Precio 47,131.72 (-23.3% desde el inicio) · mitad/mitad sin LP: -11.63%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 176.80 $ | -21.82% (-88%/año) | -3.95% (-29%/año) |
| ±5% | tras 24 h | 77% | 4 | 118.11 $ | -17.20% (-80%/año) | -9.76% (-59%/año) |
| ±10% | al salir | 96% | 5 | 102.60 $ | -19.07% (-84%/año) | -5.62% (-39%/año) |
| ±10% | tras 24 h | 89% | 3 | 73.95 $ | -17.91% (-82%/año) | -7.22% (-47%/año) |
| ±20% | al salir | 99% | 1 | 62.55 $ | -11.14% (-64%/año) | -3.06% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 39.50 $ | -21.02% (-87%/año) | -3.04% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
