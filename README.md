# Prueba en vivo de LP concentrado

**Actualizado:** 19/12/2026 08:01 UTC · **28.8 días de datos** · 76 lecturas · huecos: 296

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,575.55 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.50%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 267.26 $ | -3.83% (-39%/año) | +1.44% (+20%/año) |
| ±5% | tras 24 h | 74% | 2 | 168.75 $ | +0.14% (+2%/año) | -0.13% (-2%/año) |
| ±10% | al salir | 97% | 3 | 173.41 $ | -1.27% (-15%/año) | +3.05% (+46%/año) |
| ±10% | tras 24 h | 82% | 2 | 137.05 $ | -1.39% (-16%/año) | +1.58% (+22%/año) |
| ±20% | al salir | 100% | 1 | 90.96 $ | -2.23% (-25%/año) | +1.19% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 68.61 $ | -4.99% (-48%/año) | +0.50% (+7%/año) |

## BASE ETH 0.05
Precio 1,574.98 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.50%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 276.24 $ | +0.10% (+1%/año) | +0.87% (+12%/año) |
| ±5% | tras 24 h | 59% | 4 | 151.41 $ | -6.57% (-58%/año) | -1.31% (-15%/año) |
| ±10% | al salir | 97% | 3 | 169.89 $ | -1.18% (-14%/año) | +2.51% (+37%/año) |
| ±10% | tras 24 h | 89% | 2 | 108.10 $ | -2.64% (-29%/año) | -2.07% (-23%/año) |
| ±20% | al salir | 100% | 1 | 89.07 $ | -2.19% (-24%/año) | +0.78% (+10%/año) |
| ±20% | tras 24 h | 96% | 1 | 67.09 $ | -5.04% (-48%/año) | +0.07% (+1%/año) |

## ARB ETH 0.05
Precio 1,575.15 (-9.0% desde el inicio) · mitad/mitad sin LP: -4.49%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 217.87 $ | -5.44% (-51%/año) | -3.95% (-40%/año) |
| ±5% | tras 24 h | 59% | 4 | 112.59 $ | -10.28% (-75%/año) | -4.95% (-47%/año) |
| ±10% | al salir | 97% | 3 | 129.74 $ | -5.33% (-50%/año) | -1.26% (-15%/año) |
| ±10% | tras 24 h | 82% | 2 | 92.57 $ | -5.66% (-52%/año) | -2.91% (-31%/año) |
| ±20% | al salir | 100% | 1 | 69.84 $ | -4.02% (-41%/año) | -1.07% (-13%/año) |
| ±20% | tras 24 h | 96% | 1 | 57.00 $ | -6.15% (-55%/año) | -0.89% (-11%/año) |

## ARB BTC 0.05
Precio 47,298.89 (-23.0% desde el inicio) · mitad/mitad sin LP: -11.49%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 10 | 148.57 $ | -22.44% (-96%/año) | -1.57% (-18%/año) |
| ±5% | tras 24 h | 75% | 3 | 92.32 $ | -16.15% (-89%/año) | -7.13% (-61%/año) |
| ±10% | al salir | 95% | 4 | 87.10 $ | -18.47% (-92%/año) | -4.34% (-43%/año) |
| ±10% | tras 24 h | 88% | 2 | 59.78 $ | -17.05% (-91%/año) | -5.85% (-53%/año) |
| ±20% | al salir | 99% | 1 | 53.77 $ | -11.82% (-80%/año) | -2.51% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 31.89 $ | -21.73% (-96%/año) | -2.40% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
