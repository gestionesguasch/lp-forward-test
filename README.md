# Prueba en vivo de LP concentrado

**Actualizado:** 27/12/2026 17:59 UTC · **37.2 días de datos** · 113 lecturas · huecos: 444

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,611.64 (-6.9% desde el inicio) · mitad/mitad sin LP: -3.45%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 297.10 $ | -3.55% (-30%/año) | +1.66% (+18%/año) |
| ±5% | tras 24 h | 77% | 3 | 197.43 $ | +3.96% (+46%/año) | +0.19% (+2%/año) |
| ±10% | al salir | 97% | 4 | 190.50 $ | +0.95% (+10%/año) | +3.15% (+35%/año) |
| ±10% | tras 24 h | 85% | 3 | 153.06 $ | +1.40% (+15%/año) | +1.75% (+19%/año) |
| ±20% | al salir | 100% | 1 | 99.89 $ | -0.96% (-9%/año) | +1.38% (+14%/año) |
| ±20% | tras 24 h | 97% | 1 | 77.50 $ | -3.76% (-31%/año) | +0.69% (+7%/año) |

## BASE ETH 0.05
Precio 1,611.54 (-6.9% desde el inicio) · mitad/mitad sin LP: -3.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 315.55 $ | +1.28% (+13%/año) | +1.78% (+19%/año) |
| ±5% | tras 24 h | 66% | 5 | 187.65 $ | -1.83% (-17%/año) | -0.35% (-3%/año) |
| ±10% | al salir | 97% | 4 | 190.24 $ | +1.55% (+16%/año) | +2.90% (+32%/año) |
| ±10% | tras 24 h | 89% | 3 | 127.62 $ | +0.86% (+9%/año) | -1.56% (-14%/año) |
| ±20% | al salir | 100% | 1 | 100.04 $ | -0.72% (-7%/año) | +1.07% (+11%/año) |
| ±20% | tras 24 h | 97% | 1 | 77.98 $ | -3.64% (-30%/año) | +0.36% (+4%/año) |

## ARB ETH 0.05
Precio 1,611.64 (-6.9% desde el inicio) · mitad/mitad sin LP: -3.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 245.22 $ | -5.33% (-42%/año) | -4.05% (-33%/año) |
| ±5% | tras 24 h | 66% | 5 | 138.22 $ | -6.65% (-49%/año) | -4.95% (-39%/año) |
| ±10% | al salir | 97% | 4 | 144.17 $ | -3.23% (-28%/año) | -1.38% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 106.73 $ | -3.08% (-26%/año) | -2.91% (-25%/año) |
| ±20% | al salir | 100% | 1 | 77.87 $ | -2.84% (-25%/año) | -1.06% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 65.00 $ | -5.04% (-40%/año) | -0.88% (-8%/año) |

## ARB BTC 0.05
Precio 50,183.38 (-18.3% desde el inicio) · mitad/mitad sin LP: -9.14%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 166.74 $ | -19.39% (-88%/año) | -1.57% (-14%/año) |
| ±5% | tras 24 h | 74% | 4 | 107.45 $ | -14.06% (-77%/año) | -7.36% (-53%/año) |
| ±10% | al salir | 96% | 5 | 96.98 $ | -16.57% (-83%/año) | -4.35% (-35%/año) |
| ±10% | tras 24 h | 87% | 3 | 68.24 $ | -15.46% (-81%/año) | -5.97% (-45%/año) |
| ±20% | al salir | 99% | 1 | 59.38 $ | -8.22% (-57%/año) | -2.49% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 37.05 $ | -20.66% (-90%/año) | -2.38% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
