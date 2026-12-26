# Prueba en vivo de LP concentrado

**Actualizado:** 26/12/2026 23:57 UTC · **36.5 días de datos** · 110 lecturas · huecos: 432

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,574.14 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.54%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 295.57 $ | -4.51% (-37%/año) | +1.63% (+18%/año) |
| ±5% | tras 24 h | 76% | 3 | 195.71 $ | +3.16% (+36%/año) | +0.16% (+2%/año) |
| ±10% | al salir | 97% | 4 | 189.62 $ | -0.31% (-3%/año) | +3.13% (+36%/año) |
| ±10% | tras 24 h | 84% | 3 | 152.18 $ | +0.35% (+4%/año) | +1.74% (+19%/año) |
| ±20% | al salir | 100% | 1 | 99.43 $ | -1.40% (-13%/año) | +1.37% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 77.04 $ | -4.16% (-35%/año) | +0.68% (+7%/año) |

## BASE ETH 0.05
Precio 1,577.09 (-8.9% desde el inicio) · mitad/mitad sin LP: -4.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 313.45 $ | +0.30% (+3%/año) | +1.73% (+19%/año) |
| ±5% | tras 24 h | 66% | 5 | 185.64 $ | -2.31% (-21%/año) | -0.42% (-4%/año) |
| ±10% | al salir | 97% | 4 | 189.15 $ | +0.41% (+4%/año) | +2.87% (+33%/año) |
| ±10% | tras 24 h | 89% | 3 | 126.54 $ | +0.01% (+0%/año) | -1.58% (-15%/año) |
| ±20% | al salir | 100% | 1 | 99.48 $ | -1.12% (-11%/año) | +1.06% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 77.43 $ | -3.99% (-33%/año) | +0.35% (+4%/año) |

## ARB ETH 0.05
Precio 1,577.14 (-8.9% desde el inicio) · mitad/mitad sin LP: -4.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 243.72 $ | -6.21% (-47%/año) | -4.05% (-34%/año) |
| ±5% | tras 24 h | 66% | 5 | 136.74 $ | -7.06% (-52%/año) | -4.96% (-40%/año) |
| ±10% | al salir | 97% | 4 | 143.37 $ | -4.29% (-36%/año) | -1.37% (-13%/año) |
| ±10% | tras 24 h | 84% | 3 | 105.93 $ | -3.99% (-33%/año) | -2.91% (-26%/año) |
| ±20% | al salir | 100% | 1 | 77.45 $ | -3.24% (-28%/año) | -1.06% (-10%/año) |
| ±20% | tras 24 h | 96% | 1 | 64.58 $ | -5.37% (-42%/año) | -0.88% (-8%/año) |

## ARB BTC 0.05
Precio 49,256.47 (-19.8% desde el inicio) · mitad/mitad sin LP: -9.90%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 165.82 $ | -20.18% (-90%/año) | -1.58% (-15%/año) |
| ±5% | tras 24 h | 76% | 3 | 107.45 $ | -14.02% (-78%/año) | -7.30% (-53%/año) |
| ±10% | al salir | 96% | 5 | 96.49 $ | -17.37% (-85%/año) | -4.35% (-36%/año) |
| ±10% | tras 24 h | 87% | 3 | 67.74 $ | -16.25% (-83%/año) | -5.97% (-46%/año) |
| ±20% | al salir | 99% | 1 | 59.10 $ | -9.13% (-62%/año) | -2.47% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.79 $ | -20.78% (-90%/año) | -2.38% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
