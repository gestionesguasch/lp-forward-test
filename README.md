# Prueba en vivo de LP concentrado

**Actualizado:** 01/01/2027 18:35 UTC · **42.3 días de datos** · 131 lecturas · huecos: 516

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,616.01 (-6.7% desde el inicio) · mitad/mitad sin LP: -3.33%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 311.40 $ | -2.06% (-16%/año) | +0.03% (+0%/año) |
| ±5% | tras 24 h | 78% | 3 | 210.93 $ | +5.35% (+57%/año) | -1.70% (-14%/año) |
| ±10% | al salir | 98% | 4 | 198.80 $ | +1.90% (+18%/año) | +2.24% (+21%/año) |
| ±10% | tras 24 h | 86% | 3 | 161.29 $ | +2.32% (+22%/año) | +0.85% (+8%/año) |
| ±20% | al salir | 100% | 1 | 104.19 $ | -0.50% (-4%/año) | +0.90% (+8%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.79 $ | -3.30% (-25%/año) | +0.21% (+2%/año) |

## BASE ETH 0.05
Precio 1,614.76 (-6.7% desde el inicio) · mitad/mitad sin LP: -3.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 334.66 $ | +3.24% (+32%/año) | +0.02% (+0%/año) |
| ±5% | tras 24 h | 69% | 5 | 203.30 $ | -0.27% (-2%/año) | -1.67% (-14%/año) |
| ±10% | al salir | 97% | 4 | 200.21 $ | +2.63% (+25%/año) | +1.96% (+18%/año) |
| ±10% | tras 24 h | 90% | 3 | 137.39 $ | +1.89% (+18%/año) | -2.49% (-20%/año) |
| ±20% | al salir | 100% | 1 | 105.10 $ | -0.19% (-2%/año) | +0.59% (+5%/año) |
| ±20% | tras 24 h | 97% | 1 | 83.02 $ | -3.11% (-24%/año) | -0.09% (-1%/año) |

## ARB ETH 0.05
Precio 1,614.70 (-6.7% desde el inicio) · mitad/mitad sin LP: -3.35%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 259.54 $ | -3.85% (-29%/año) | -6.02% (-42%/año) |
| ±5% | tras 24 h | 69% | 5 | 150.13 $ | -5.46% (-38%/año) | -6.52% (-44%/año) |
| ±10% | al salir | 97% | 4 | 151.84 $ | -2.39% (-19%/año) | -2.45% (-19%/año) |
| ±10% | tras 24 h | 86% | 3 | 114.33 $ | -2.26% (-18%/año) | -3.97% (-30%/año) |
| ±20% | al salir | 100% | 1 | 81.92 $ | -2.41% (-19%/año) | -1.63% (-13%/año) |
| ±20% | tras 24 h | 97% | 1 | 69.02 $ | -4.62% (-34%/año) | -1.43% (-12%/año) |

## ARB BTC 0.05
Precio 49,114.22 (-20.0% desde el inicio) · mitad/mitad sin LP: -10.01%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 11 | 176.37 $ | -19.26% (-84%/año) | -3.27% (-25%/año) |
| ±5% | tras 24 h | 77% | 4 | 117.66 $ | -14.15% (-73%/año) | -9.15% (-56%/año) |
| ±10% | al salir | 96% | 5 | 102.14 $ | -16.93% (-80%/año) | -5.24% (-37%/año) |
| ±10% | tras 24 h | 89% | 3 | 73.48 $ | -15.80% (-77%/año) | -6.89% (-46%/año) |
| ±20% | al salir | 99% | 1 | 62.29 $ | -8.95% (-56%/año) | -2.85% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 39.26 $ | -20.55% (-86%/año) | -2.87% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
