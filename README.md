# Prueba en vivo de LP concentrado

**Actualizado:** 27/12/2026 05:28 UTC · **36.7 días de datos** · 111 lecturas · huecos: 436

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,577.75 (-8.9% desde el inicio) · mitad/mitad sin LP: -4.43%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 295.67 $ | -4.40% (-36%/año) | +1.64% (+18%/año) |
| ±5% | tras 24 h | 76% | 3 | 195.82 $ | +3.25% (+37%/año) | +0.17% (+2%/año) |
| ±10% | al salir | 97% | 4 | 189.67 $ | -0.18% (-2%/año) | +3.13% (+36%/año) |
| ±10% | tras 24 h | 84% | 3 | 152.23 $ | +0.46% (+5%/año) | +1.74% (+19%/año) |
| ±20% | al salir | 100% | 1 | 99.46 $ | -1.36% (-13%/año) | +1.38% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 77.07 $ | -4.12% (-34%/año) | +0.68% (+7%/año) |

## BASE ETH 0.05
Precio 1,576.90 (-8.9% desde el inicio) · mitad/mitad sin LP: -4.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 313.69 $ | +0.32% (+3%/año) | +1.75% (+19%/año) |
| ±5% | tras 24 h | 66% | 5 | 185.87 $ | -2.29% (-21%/año) | -0.39% (-4%/año) |
| ±10% | al salir | 97% | 4 | 189.27 $ | +0.42% (+4%/año) | +2.88% (+33%/año) |
| ±10% | tras 24 h | 89% | 3 | 126.67 $ | +0.02% (+0%/año) | -1.57% (-15%/año) |
| ±20% | al salir | 100% | 1 | 99.54 $ | -1.12% (-11%/año) | +1.06% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 77.49 $ | -3.98% (-33%/año) | +0.36% (+4%/año) |

## ARB ETH 0.05
Precio 1,576.87 (-8.9% desde el inicio) · mitad/mitad sin LP: -4.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 243.89 $ | -6.20% (-47%/año) | -4.03% (-34%/año) |
| ±5% | tras 24 h | 66% | 5 | 136.91 $ | -7.05% (-52%/año) | -4.95% (-40%/año) |
| ±10% | al salir | 97% | 4 | 143.46 $ | -4.29% (-35%/año) | -1.36% (-13%/año) |
| ±10% | tras 24 h | 84% | 3 | 106.02 $ | -3.99% (-33%/año) | -2.90% (-25%/año) |
| ±20% | al salir | 100% | 1 | 77.50 $ | -3.24% (-28%/año) | -1.05% (-10%/año) |
| ±20% | tras 24 h | 96% | 1 | 64.62 $ | -5.37% (-42%/año) | -0.87% (-8%/año) |

## ARB BTC 0.05
Precio 49,177.56 (-19.9% desde el inicio) · mitad/mitad sin LP: -9.96%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 165.97 $ | -20.24% (-89%/año) | -1.56% (-14%/año) |
| ±5% | tras 24 h | 75% | 3 | 107.45 $ | -14.02% (-78%/año) | -7.30% (-53%/año) |
| ±10% | al salir | 96% | 5 | 96.57 $ | -17.43% (-85%/año) | -4.35% (-36%/año) |
| ±10% | tras 24 h | 87% | 3 | 67.82 $ | -16.31% (-83%/año) | -5.96% (-46%/año) |
| ±20% | al salir | 99% | 1 | 59.15 $ | -9.20% (-62%/año) | -2.46% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.84 $ | -20.78% (-90%/año) | -2.37% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
