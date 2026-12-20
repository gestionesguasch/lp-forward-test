# Prueba en vivo de LP concentrado

**Actualizado:** 20/12/2026 22:52 UTC · **30.4 días de datos** · 85 lecturas · huecos: 332

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,520.07 (-12.2% desde el inicio) · mitad/mitad sin LP: -6.10%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 273.51 $ | -5.46% (-49%/año) | +1.50% (+20%/año) |
| ±5% | tras 24 h | 73% | 3 | 173.39 $ | -0.98% (-11%/año) | -0.30% (-3%/año) |
| ±10% | al salir | 97% | 3 | 176.79 $ | -1.40% (-16%/año) | +3.04% (+43%/año) |
| ±10% | tras 24 h | 81% | 3 | 139.32 $ | -2.83% (-29%/año) | +1.42% (+18%/año) |
| ±20% | al salir | 100% | 1 | 92.71 $ | -2.91% (-30%/año) | +1.21% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.35 $ | -5.61% (-50%/año) | +0.52% (+6%/año) |

## BASE ETH 0.05
Precio 1,522.83 (-12.0% desde el inicio) · mitad/mitad sin LP: -6.00%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 285.18 $ | -1.24% (-14%/año) | +1.09% (+14%/año) |
| ±5% | tras 24 h | 60% | 5 | 158.02 $ | -6.45% (-55%/año) | -1.17% (-13%/año) |
| ±10% | al salir | 97% | 3 | 174.34 $ | -1.14% (-13%/año) | +2.61% (+36%/año) |
| ±10% | tras 24 h | 86% | 3 | 111.00 $ | -3.21% (-32%/año) | -2.01% (-22%/año) |
| ±20% | al salir | 100% | 1 | 91.42 $ | -2.74% (-28%/año) | +0.84% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.42 $ | -5.52% (-49%/año) | +0.13% (+2%/año) |

## ARB ETH 0.05
Precio 1,522.87 (-12.0% desde el inicio) · mitad/mitad sin LP: -6.00%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 223.46 $ | -7.00% (-58%/año) | -4.02% (-39%/año) |
| ±5% | tras 24 h | 60% | 5 | 116.69 $ | -10.39% (-73%/año) | -5.04% (-46%/año) |
| ±10% | al salir | 97% | 3 | 132.56 $ | -5.44% (-49%/año) | -1.30% (-15%/año) |
| ±10% | tras 24 h | 81% | 3 | 94.52 $ | -6.92% (-58%/año) | -2.97% (-30%/año) |
| ±20% | al salir | 100% | 1 | 71.38 $ | -4.67% (-44%/año) | -1.08% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 58.53 $ | -6.69% (-56%/año) | -0.90% (-10%/año) |

## ARB BTC 0.05
Precio 45,956.75 (-25.2% desde el inicio) · mitad/mitad sin LP: -12.59%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 151.66 $ | -23.47% (-96%/año) | -1.66% (-18%/año) |
| ±5% | tras 24 h | 76% | 3 | 95.59 $ | -17.08% (-89%/año) | -7.21% (-59%/año) |
| ±10% | al salir | 95% | 4 | 88.79 $ | -19.03% (-92%/año) | -4.39% (-42%/año) |
| ±10% | tras 24 h | 88% | 2 | 61.48 $ | -17.41% (-90%/año) | -5.88% (-52%/año) |
| ±20% | al salir | 99% | 1 | 54.71 $ | -13.44% (-82%/año) | -2.43% (-26%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.76 $ | -22.18% (-95%/año) | -2.42% (-25%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
