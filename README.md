# Prueba en vivo de LP concentrado

**Actualizado:** 30/12/2026 05:58 UTC · **39.7 días de datos** · 122 lecturas · huecos: 480

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,571.80 (-9.2% desde el inicio) · mitad/mitad sin LP: -4.60%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 303.81 $ | -3.75% (-30%/año) | +1.31% (+13%/año) |
| ±5% | tras 24 h | 78% | 3 | 204.95 $ | +4.02% (+44%/año) | -0.13% (-1%/año) |
| ±10% | al salir | 97% | 4 | 194.39 $ | +0.08% (+1%/año) | +2.96% (+31%/año) |
| ±10% | tras 24 h | 86% | 3 | 156.91 $ | +0.76% (+7%/año) | +1.56% (+15%/año) |
| ±20% | al salir | 100% | 1 | 101.91 $ | -1.18% (-10%/año) | +1.28% (+12%/año) |
| ±20% | tras 24 h | 97% | 1 | 79.51 $ | -3.94% (-31%/año) | +0.59% (+6%/año) |

## BASE ETH 0.05
Precio 1,574.39 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.51%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 325.55 $ | +1.43% (+14%/año) | +1.64% (+16%/año) |
| ±5% | tras 24 h | 69% | 5 | 197.17 $ | -1.20% (-10%/año) | -0.49% (-4%/año) |
| ±10% | al salir | 97% | 4 | 195.45 $ | +0.95% (+9%/año) | +2.78% (+29%/año) |
| ±10% | tras 24 h | 89% | 3 | 132.73 $ | +0.56% (+5%/año) | -1.68% (-14%/año) |
| ±20% | al salir | 100% | 1 | 102.69 $ | -0.83% (-7%/año) | +1.00% (+10%/año) |
| ±20% | tras 24 h | 97% | 1 | 80.62 $ | -3.70% (-29%/año) | +0.33% (+3%/año) |

## ARB ETH 0.05
Precio 1,573.88 (-9.1% desde el inicio) · mitad/mitad sin LP: -4.53%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 251.98 $ | -5.48% (-40%/año) | -4.42% (-34%/año) |
| ±5% | tras 24 h | 69% | 5 | 144.88 $ | -6.30% (-45%/año) | -5.32% (-39%/año) |
| ±10% | al salir | 97% | 4 | 147.79 $ | -3.96% (-31%/año) | -1.62% (-14%/año) |
| ±10% | tras 24 h | 86% | 3 | 110.31 $ | -3.64% (-29%/año) | -3.15% (-25%/año) |
| ±20% | al salir | 100% | 1 | 79.78 $ | -3.04% (-25%/año) | -1.19% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 66.90 $ | -5.17% (-39%/año) | -0.98% (-9%/año) |

## ARB BTC 0.05
Precio 48,664.15 (-20.8% desde el inicio) · mitad/mitad sin LP: -10.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 171.39 $ | -20.22% (-87%/año) | -1.50% (-13%/año) |
| ±5% | tras 24 h | 76% | 4 | 112.37 $ | -15.27% (-78%/año) | -7.28% (-50%/año) |
| ±10% | al salir | 96% | 5 | 99.47 $ | -17.63% (-83%/año) | -4.32% (-33%/año) |
| ±10% | tras 24 h | 88% | 3 | 70.77 $ | -16.49% (-81%/año) | -5.94% (-43%/año) |
| ±20% | al salir | 99% | 1 | 60.78 $ | -9.57% (-60%/año) | -2.48% (-21%/año) |
| ±20% | tras 24 h | 96% | 1 | 38.34 $ | -20.72% (-88%/año) | -2.38% (-20%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
