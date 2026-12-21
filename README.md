# Prueba en vivo de LP concentrado

**Actualizado:** 21/12/2026 01:49 UTC · **30.6 días de datos** · 86 lecturas · huecos: 336

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,515.72 (-12.4% desde el inicio) · mitad/mitad sin LP: -6.22%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 274.11 $ | -5.62% (-50%/año) | +1.56% (+20%/año) |
| ±5% | tras 24 h | 73% | 3 | 174.02 $ | -1.13% (-13%/año) | -0.23% (-3%/año) |
| ±10% | al salir | 97% | 3 | 177.12 $ | -1.43% (-16%/año) | +3.07% (+43%/año) |
| ±10% | tras 24 h | 81% | 3 | 139.65 $ | -2.98% (-30%/año) | +1.45% (+19%/año) |
| ±20% | al salir | 100% | 1 | 92.88 $ | -2.97% (-30%/año) | +1.23% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.52 $ | -5.67% (-50%/año) | +0.54% (+7%/año) |

## BASE ETH 0.05
Precio 1,515.69 (-12.4% desde el inicio) · mitad/mitad sin LP: -6.21%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 285.72 $ | -1.58% (-17%/año) | +1.13% (+14%/año) |
| ±5% | tras 24 h | 60% | 5 | 158.52 $ | -6.67% (-56%/año) | -1.13% (-13%/año) |
| ±10% | al salir | 97% | 3 | 174.61 $ | -1.22% (-14%/año) | +2.63% (+36%/año) |
| ±10% | tras 24 h | 86% | 3 | 111.27 $ | -3.45% (-34%/año) | -1.99% (-21%/año) |
| ±20% | al salir | 100% | 1 | 91.56 $ | -2.86% (-29%/año) | +0.85% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.56 $ | -5.62% (-50%/año) | +0.14% (+2%/año) |

## ARB ETH 0.05
Precio 1,515.65 (-12.4% desde el inicio) · mitad/mitad sin LP: -6.21%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 223.95 $ | -7.33% (-60%/año) | -3.98% (-38%/año) |
| ±5% | tras 24 h | 60% | 5 | 117.16 $ | -10.61% (-74%/año) | -5.01% (-46%/año) |
| ±10% | al salir | 97% | 3 | 132.80 $ | -5.51% (-49%/año) | -1.29% (-14%/año) |
| ±10% | tras 24 h | 81% | 3 | 94.77 $ | -7.18% (-59%/año) | -2.95% (-30%/año) |
| ±20% | al salir | 100% | 1 | 71.51 $ | -4.79% (-44%/año) | -1.07% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 58.67 $ | -6.79% (-57%/año) | -0.89% (-10%/año) |

## ARB BTC 0.05
Precio 45,946.59 (-25.2% desde el inicio) · mitad/mitad sin LP: -12.59%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 151.94 $ | -23.45% (-96%/año) | -1.63% (-18%/año) |
| ±5% | tras 24 h | 76% | 3 | 95.88 $ | -17.06% (-89%/año) | -7.18% (-59%/año) |
| ±10% | al salir | 95% | 4 | 88.94 $ | -19.02% (-92%/año) | -4.37% (-41%/año) |
| ±10% | tras 24 h | 88% | 2 | 61.63 $ | -17.40% (-90%/año) | -5.87% (-51%/año) |
| ±20% | al salir | 99% | 1 | 54.80 $ | -13.45% (-82%/año) | -2.43% (-25%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.84 $ | -22.17% (-95%/año) | -2.41% (-25%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
