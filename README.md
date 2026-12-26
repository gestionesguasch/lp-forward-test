# Prueba en vivo de LP concentrado

**Actualizado:** 26/12/2026 20:28 UTC · **36.3 días de datos** · 109 lecturas · huecos: 428

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,578.60 (-8.8% desde el inicio) · mitad/mitad sin LP: -4.41%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 295.31 $ | -4.41% (-36%/año) | +1.60% (+17%/año) |
| ±5% | tras 24 h | 76% | 3 | 195.42 $ | +3.23% (+38%/año) | +0.13% (+1%/año) |
| ±10% | al salir | 97% | 4 | 189.46 $ | -0.17% (-2%/año) | +3.11% (+36%/año) |
| ±10% | tras 24 h | 84% | 3 | 152.03 $ | +0.47% (+5%/año) | +1.72% (+19%/año) |
| ±20% | al salir | 100% | 1 | 99.35 $ | -1.36% (-13%/año) | +1.37% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.97 $ | -4.12% (-34%/año) | +0.67% (+7%/año) |

## BASE ETH 0.05
Precio 1,576.00 (-8.9% desde el inicio) · mitad/mitad sin LP: -4.47%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 313.23 $ | +0.24% (+2%/año) | +1.71% (+19%/año) |
| ±5% | tras 24 h | 66% | 5 | 185.43 $ | -2.34% (-21%/año) | -0.44% (-4%/año) |
| ±10% | al salir | 97% | 4 | 189.03 $ | +0.36% (+4%/año) | +2.86% (+33%/año) |
| ±10% | tras 24 h | 89% | 3 | 126.43 $ | -0.02% (-0%/año) | -1.59% (-15%/año) |
| ±20% | al salir | 100% | 1 | 99.42 $ | -1.14% (-11%/año) | +1.05% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 77.37 $ | -4.00% (-34%/año) | +0.34% (+4%/año) |

## ARB ETH 0.05
Precio 1,575.98 (-8.9% desde el inicio) · mitad/mitad sin LP: -4.47%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 243.52 $ | -6.26% (-48%/año) | -4.07% (-34%/año) |
| ±5% | tras 24 h | 66% | 5 | 136.54 $ | -7.10% (-52%/año) | -4.98% (-40%/año) |
| ±10% | al salir | 97% | 4 | 143.26 $ | -4.34% (-36%/año) | -1.38% (-13%/año) |
| ±10% | tras 24 h | 84% | 3 | 105.82 $ | -4.03% (-34%/año) | -2.92% (-26%/año) |
| ±20% | al salir | 100% | 1 | 77.39 $ | -3.26% (-28%/año) | -1.06% (-10%/año) |
| ±20% | tras 24 h | 96% | 1 | 64.52 $ | -5.39% (-43%/año) | -0.88% (-9%/año) |

## ARB BTC 0.05
Precio 49,345.16 (-19.7% desde el inicio) · mitad/mitad sin LP: -9.83%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 165.67 $ | -20.12% (-90%/año) | -1.60% (-15%/año) |
| ±5% | tras 24 h | 76% | 3 | 107.45 $ | -14.02% (-78%/año) | -7.30% (-53%/año) |
| ±10% | al salir | 96% | 5 | 96.41 $ | -17.30% (-85%/año) | -4.36% (-36%/año) |
| ±10% | tras 24 h | 87% | 3 | 67.66 $ | -16.18% (-83%/año) | -5.98% (-46%/año) |
| ±20% | al salir | 99% | 1 | 59.06 $ | -9.05% (-61%/año) | -2.48% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.75 $ | -20.77% (-90%/año) | -2.38% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
