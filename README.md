# Prueba en vivo de LP concentrado

**Actualizado:** 23/12/2026 14:23 UTC · **33.1 días de datos** · 95 lecturas · huecos: 372

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,508.37 (-12.9% desde el inicio) · mitad/mitad sin LP: -6.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 285.27 $ | -6.07% (-50%/año) | +1.71% (+21%/año) |
| ±5% | tras 24 h | 74% | 3 | 183.84 $ | -0.51% (-6%/año) | +0.04% (+0%/año) |
| ±10% | al salir | 97% | 3 | 183.63 $ | -0.90% (-9%/año) | +3.26% (+42%/año) |
| ±10% | tras 24 h | 83% | 3 | 146.09 $ | -2.65% (-26%/año) | +1.66% (+20%/año) |
| ±20% | al salir | 100% | 1 | 96.25 $ | -2.78% (-27%/año) | +1.34% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 73.87 $ | -5.47% (-46%/año) | +0.65% (+7%/año) |

## BASE ETH 0.05
Precio 1,505.53 (-13.0% desde el inicio) · mitad/mitad sin LP: -6.50%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 299.01 $ | -1.80% (-18%/año) | +1.50% (+18%/año) |
| ±5% | tras 24 h | 62% | 5 | 170.91 $ | -5.85% (-49%/año) | -0.74% (-8%/año) |
| ±10% | al salir | 97% | 3 | 181.84 $ | -0.66% (-7%/año) | +2.80% (+36%/año) |
| ±10% | tras 24 h | 87% | 3 | 118.64 $ | -3.12% (-29%/año) | -1.77% (-18%/año) |
| ±20% | al salir | 100% | 1 | 95.38 $ | -2.68% (-26%/año) | +0.96% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 73.36 $ | -5.42% (-46%/año) | +0.25% (+3%/año) |

## ARB ETH 0.05
Precio 1,505.32 (-13.0% desde el inicio) · mitad/mitad sin LP: -6.51%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 233.74 $ | -7.82% (-59%/año) | -3.92% (-36%/año) |
| ±5% | tras 24 h | 62% | 5 | 126.41 $ | -10.10% (-69%/año) | -4.90% (-43%/año) |
| ±10% | al salir | 97% | 3 | 138.26 $ | -5.13% (-44%/año) | -1.26% (-13%/año) |
| ±10% | tras 24 h | 83% | 3 | 100.37 $ | -7.05% (-55%/año) | -2.89% (-28%/año) |
| ±20% | al salir | 100% | 1 | 74.49 $ | -4.69% (-41%/año) | -1.04% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 61.63 $ | -6.68% (-53%/año) | -0.86% (-9%/año) |

## ARB BTC 0.05
Precio 46,753.03 (-23.9% desde el inicio) · mitad/mitad sin LP: -11.94%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 158.62 $ | -21.90% (-93%/año) | -1.68% (-17%/año) |
| ±5% | tras 24 h | 78% | 3 | 102.92 $ | -15.52% (-84%/año) | -7.24% (-56%/año) |
| ±10% | al salir | 96% | 4 | 92.59 $ | -18.17% (-89%/año) | -4.40% (-39%/año) |
| ±10% | tras 24 h | 89% | 2 | 65.31 $ | -16.67% (-87%/año) | -5.90% (-49%/año) |
| ±20% | al salir | 99% | 1 | 56.85 $ | -12.18% (-76%/año) | -2.54% (-25%/año) |
| ±20% | tras 24 h | 95% | 1 | 34.72 $ | -21.64% (-93%/año) | -2.43% (-24%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
