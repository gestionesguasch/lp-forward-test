# Prueba en vivo de LP concentrado

**Actualizado:** 01/01/2027 10:44 UTC · **41.9 días de datos** · 130 lecturas · huecos: 512

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,610.78 (-7.0% desde el inicio) · mitad/mitad sin LP: -3.48%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 310.54 $ | -2.22% (-18%/año) | -0.05% (-0%/año) |
| ±5% | tras 24 h | 78% | 3 | 209.96 $ | +5.20% (+55%/año) | -1.79% (-15%/año) |
| ±10% | al salir | 98% | 4 | 198.30 $ | +1.71% (+16%/año) | +2.19% (+21%/año) |
| ±10% | tras 24 h | 86% | 3 | 160.79 $ | +2.15% (+20%/año) | +0.80% (+7%/año) |
| ±20% | al salir | 100% | 1 | 103.94 $ | -0.57% (-5%/año) | +0.88% (+8%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.53 $ | -3.37% (-26%/año) | +0.19% (+2%/año) |

## BASE ETH 0.05
Precio 1,614.20 (-6.7% desde el inicio) · mitad/mitad sin LP: -3.36%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 333.76 $ | +3.14% (+31%/año) | -0.07% (-1%/año) |
| ±5% | tras 24 h | 69% | 5 | 202.44 $ | -0.35% (-3%/año) | -1.75% (-14%/año) |
| ±10% | al salir | 97% | 4 | 199.73 $ | +2.57% (+25%/año) | +1.92% (+18%/año) |
| ±10% | tras 24 h | 90% | 3 | 136.93 $ | +1.84% (+17%/año) | -2.53% (-20%/año) |
| ±20% | al salir | 100% | 1 | 104.86 $ | -0.21% (-2%/año) | +0.56% (+5%/año) |
| ±20% | tras 24 h | 97% | 1 | 82.78 $ | -3.14% (-24%/año) | -0.11% (-1%/año) |

## ARB ETH 0.05
Precio 1,614.19 (-6.7% desde el inicio) · mitad/mitad sin LP: -3.37%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 258.82 $ | -3.93% (-29%/año) | -6.09% (-42%/año) |
| ±5% | tras 24 h | 69% | 5 | 149.42 $ | -5.53% (-39%/año) | -6.59% (-45%/año) |
| ±10% | al salir | 97% | 4 | 151.45 $ | -2.44% (-19%/año) | -2.49% (-20%/año) |
| ±10% | tras 24 h | 86% | 3 | 113.94 $ | -2.31% (-18%/año) | -4.01% (-30%/año) |
| ±20% | al salir | 100% | 1 | 81.72 $ | -2.43% (-19%/año) | -1.65% (-13%/año) |
| ±20% | tras 24 h | 97% | 1 | 68.82 $ | -4.65% (-34%/año) | -1.45% (-12%/año) |

## ARB BTC 0.05
Precio 49,513.15 (-19.4% desde el inicio) · mitad/mitad sin LP: -9.69%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 11 | 175.97 $ | -18.94% (-84%/año) | -3.28% (-25%/año) |
| ±5% | tras 24 h | 77% | 4 | 117.24 $ | -13.73% (-72%/año) | -9.16% (-57%/año) |
| ±10% | al salir | 96% | 5 | 101.93 $ | -16.60% (-79%/año) | -5.26% (-38%/año) |
| ±10% | tras 24 h | 89% | 3 | 73.26 $ | -15.47% (-77%/año) | -6.90% (-46%/año) |
| ±20% | al salir | 99% | 1 | 62.17 $ | -8.57% (-54%/año) | -2.87% (-22%/año) |
| ±20% | tras 24 h | 95% | 1 | 39.15 $ | -20.51% (-86%/año) | -2.87% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
