# Prueba en vivo de LP concentrado

**Actualizado:** 24/12/2026 14:15 UTC · **34.1 días de datos** · 99 lecturas · huecos: 388

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,568.17 (-9.4% desde el inicio) · mitad/mitad sin LP: -4.71%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 12 | 288.20 $ | -5.42% (-45%/año) | +1.62% (+19%/año) |
| ±5% | tras 24 h | 74% | 3 | 187.43 $ | +2.18% (+26%/año) | +0.15% (+2%/año) |
| ±10% | al salir | 97% | 3 | 185.49 $ | -0.08% (-1%/año) | +3.32% (+42%/año) |
| ±10% | tras 24 h | 83% | 3 | 147.93 $ | -0.25% (-3%/año) | +1.73% (+20%/año) |
| ±20% | al salir | 100% | 1 | 97.21 $ | -1.70% (-17%/año) | +1.37% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 74.83 $ | -4.45% (-39%/año) | +0.68% (+8%/año) |

## BASE ETH 0.05
Precio 1,572.11 (-9.2% desde el inicio) · mitad/mitad sin LP: -4.58%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 302.68 $ | -0.93% (-10%/año) | +1.58% (+18%/año) |
| ±5% | tras 24 h | 63% | 5 | 175.38 $ | -3.41% (-31%/año) | -0.56% (-6%/año) |
| ±10% | al salir | 97% | 3 | 184.19 $ | +0.24% (+3%/año) | +2.90% (+36%/año) |
| ±10% | tras 24 h | 88% | 3 | 121.04 $ | -0.66% (-7%/año) | -1.67% (-16%/año) |
| ±20% | al salir | 100% | 1 | 96.62 $ | -1.47% (-15%/año) | +1.01% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 74.59 $ | -4.32% (-38%/año) | +0.31% (+3%/año) |

## ARB ETH 0.05
Precio 1,572.26 (-9.2% desde el inicio) · mitad/mitad sin LP: -4.58%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 236.27 $ | -7.10% (-55%/año) | -3.94% (-35%/año) |
| ±5% | tras 24 h | 63% | 5 | 129.40 $ | -7.87% (-58%/año) | -4.85% (-41%/año) |
| ±10% | al salir | 97% | 3 | 139.83 $ | -4.33% (-38%/año) | -1.24% (-13%/año) |
| ±10% | tras 24 h | 83% | 3 | 101.98 $ | -4.52% (-39%/año) | -2.85% (-27%/año) |
| ±20% | al salir | 100% | 1 | 75.35 $ | -3.51% (-32%/año) | -1.03% (-10%/año) |
| ±20% | tras 24 h | 96% | 1 | 62.48 $ | -5.63% (-46%/año) | -0.85% (-9%/año) |

## ARB BTC 0.05
Precio 48,538.74 (-21.0% desde el inicio) · mitad/mitad sin LP: -10.48%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 160.50 $ | -20.58% (-92%/año) | -1.70% (-17%/año) |
| ±5% | tras 24 h | 79% | 3 | 104.90 $ | -14.34% (-81%/año) | -7.31% (-56%/año) |
| ±10% | al salir | 96% | 4 | 93.62 $ | -17.45% (-87%/año) | -4.41% (-38%/año) |
| ±10% | tras 24 h | 90% | 2 | 66.34 $ | -16.21% (-85%/año) | -5.94% (-48%/año) |
| ±20% | al salir | 99% | 1 | 57.42 $ | -10.04% (-68%/año) | -2.56% (-24%/año) |
| ±20% | tras 24 h | 95% | 1 | 35.25 $ | -21.06% (-92%/año) | -2.43% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
