# Prueba en vivo de LP concentrado

**Actualizado:** 23/12/2026 20:05 UTC · **33.3 días de datos** · 96 lecturas · huecos: 376

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,513.76 (-12.6% desde el inicio) · mitad/mitad sin LP: -6.28%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 286.44 $ | -5.85% (-48%/año) | +1.82% (+22%/año) |
| ±5% | tras 24 h | 74% | 3 | 185.07 $ | -0.12% (-1%/año) | +0.16% (+2%/año) |
| ±10% | al salir | 97% | 3 | 184.27 $ | -0.74% (-8%/año) | +3.32% (+43%/año) |
| ±10% | tras 24 h | 83% | 3 | 146.72 $ | -2.35% (-23%/año) | +1.73% (+21%/año) |
| ±20% | al salir | 100% | 1 | 96.58 $ | -2.64% (-25%/año) | +1.37% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 74.21 $ | -5.34% (-45%/año) | +0.68% (+8%/año) |

## BASE ETH 0.05
Precio 1,516.35 (-12.4% desde el inicio) · mitad/mitad sin LP: -6.19%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 300.17 $ | -1.48% (-15%/año) | +1.58% (+19%/año) |
| ±5% | tras 24 h | 62% | 5 | 172.03 $ | -5.29% (-45%/año) | -0.65% (-7%/año) |
| ±10% | al salir | 97% | 3 | 182.43 $ | -0.42% (-5%/año) | +2.85% (+36%/año) |
| ±10% | tras 24 h | 87% | 3 | 119.24 $ | -2.63% (-25%/año) | -1.72% (-17%/año) |
| ±20% | al salir | 100% | 1 | 95.69 $ | -2.43% (-24%/año) | +0.98% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 73.67 $ | -5.20% (-44%/año) | +0.28% (+3%/año) |

## ARB ETH 0.05
Precio 1,516.48 (-12.4% desde el inicio) · mitad/mitad sin LP: -6.19%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 234.74 $ | -7.52% (-58%/año) | -3.85% (-35%/año) |
| ±5% | tras 24 h | 62% | 5 | 127.39 $ | -9.55% (-67%/año) | -4.82% (-42%/año) |
| ±10% | al salir | 97% | 3 | 138.77 $ | -4.90% (-42%/año) | -1.22% (-13%/año) |
| ±10% | tras 24 h | 83% | 3 | 100.90 $ | -6.54% (-52%/año) | -2.84% (-27%/año) |
| ±20% | al salir | 100% | 1 | 74.77 $ | -4.45% (-39%/año) | -1.02% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 61.91 $ | -6.46% (-52%/año) | -0.84% (-9%/año) |

## ARB BTC 0.05
Precio 47,098.03 (-23.3% desde el inicio) · mitad/mitad sin LP: -11.66%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 159.27 $ | -21.53% (-93%/año) | -1.64% (-17%/año) |
| ±5% | tras 24 h | 78% | 3 | 103.61 $ | -15.17% (-83%/año) | -7.20% (-56%/año) |
| ±10% | al salir | 96% | 4 | 92.95 $ | -17.97% (-89%/año) | -4.38% (-39%/año) |
| ±10% | tras 24 h | 89% | 2 | 65.67 $ | -16.52% (-86%/año) | -5.88% (-48%/año) |
| ±20% | al salir | 99% | 1 | 57.05 $ | -11.74% (-75%/año) | -2.53% (-24%/año) |
| ±20% | tras 24 h | 95% | 1 | 34.90 $ | -21.50% (-93%/año) | -2.41% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
