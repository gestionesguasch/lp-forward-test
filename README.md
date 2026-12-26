# Prueba en vivo de LP concentrado

**Actualizado:** 26/12/2026 10:25 UTC · **35.9 días de datos** · 107 lecturas · huecos: 420

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,559.77 (-9.9% desde el inicio) · mitad/mitad sin LP: -4.95%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 294.88 $ | -5.02% (-41%/año) | +1.61% (+18%/año) |
| ±5% | tras 24 h | 76% | 3 | 194.93 $ | +2.69% (+31%/año) | +0.14% (+1%/año) |
| ±10% | al salir | 97% | 4 | 189.21 $ | -0.88% (-9%/año) | +3.12% (+37%/año) |
| ±10% | tras 24 h | 84% | 3 | 151.78 $ | -0.13% (-1%/año) | +1.72% (+19%/año) |
| ±20% | al salir | 100% | 1 | 99.22 $ | -1.61% (-15%/año) | +1.37% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.84 $ | -4.36% (-36%/año) | +0.68% (+7%/año) |

## BASE ETH 0.05
Precio 1,562.90 (-9.7% desde el inicio) · mitad/mitad sin LP: -4.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 312.46 $ | -0.26% (-3%/año) | +1.66% (+18%/año) |
| ±5% | tras 24 h | 65% | 5 | 184.69 $ | -2.65% (-24%/año) | -0.48% (-5%/año) |
| ±10% | al salir | 97% | 4 | 188.63 $ | -0.14% (-1%/año) | +2.83% (+33%/año) |
| ±10% | tras 24 h | 88% | 3 | 126.03 $ | -0.41% (-4%/año) | -1.62% (-15%/año) |
| ±20% | al salir | 100% | 1 | 99.21 $ | -1.33% (-13%/año) | +1.04% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 77.17 $ | -4.17% (-35%/año) | +0.33% (+3%/año) |

## ARB ETH 0.05
Precio 1,562.98 (-9.7% desde el inicio) · mitad/mitad sin LP: -4.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 242.98 $ | -6.72% (-51%/año) | -4.10% (-35%/año) |
| ±5% | tras 24 h | 65% | 5 | 136.01 $ | -7.37% (-54%/año) | -5.01% (-41%/año) |
| ±10% | al salir | 97% | 4 | 142.97 $ | -4.81% (-39%/año) | -1.42% (-14%/año) |
| ±10% | tras 24 h | 84% | 3 | 105.54 $ | -4.44% (-37%/año) | -2.94% (-26%/año) |
| ±20% | al salir | 100% | 1 | 77.24 $ | -3.44% (-30%/año) | -1.07% (-10%/año) |
| ±20% | tras 24 h | 96% | 1 | 64.37 $ | -5.55% (-44%/año) | -0.89% (-9%/año) |

## ARB BTC 0.05
Precio 48,889.48 (-20.4% desde el inicio) · mitad/mitad sin LP: -10.20%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 165.33 $ | -20.58% (-90%/año) | -1.61% (-15%/año) |
| ±5% | tras 24 h | 76% | 3 | 107.33 $ | -14.04% (-79%/año) | -7.29% (-54%/año) |
| ±10% | al salir | 96% | 5 | 96.23 $ | -17.74% (-86%/año) | -4.37% (-37%/año) |
| ±10% | tras 24 h | 87% | 3 | 67.47 $ | -16.61% (-84%/año) | -5.99% (-47%/año) |
| ±20% | al salir | 99% | 1 | 58.96 $ | -9.52% (-64%/año) | -2.48% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.66 $ | -20.85% (-91%/año) | -2.38% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
