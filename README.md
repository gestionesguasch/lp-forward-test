# Prueba en vivo de LP concentrado

**Actualizado:** 13/12/2026 03:13 UTC · **22.6 días de datos** · 58 lecturas · huecos: 224

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,469.18 (-15.1% desde el inicio) · mitad/mitad sin LP: -7.57%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 238.10 $ | -3.14% (-40%/año) | +3.09% (+63%/año) |
| ±5% | tras 24 h | 73% | 2 | 145.57 $ | -2.19% (-30%/año) | +1.47% (+26%/año) |
| ±10% | al salir | 96% | 3 | 155.50 $ | -4.55% (-53%/año) | +3.97% (+87%/año) |
| ±10% | tras 24 h | 87% | 1 | 125.44 $ | +0.78% (+13%/año) | +3.01% (+61%/año) |
| ±20% | al salir | 99% | 1 | 81.69 $ | -5.10% (-57%/año) | +1.67% (+31%/año) |
| ±20% | tras 24 h | 94% | 1 | 59.37 $ | -7.74% (-73%/año) | +0.98% (+17%/año) |

## BASE ETH 0.05
Precio 1,472.59 (-14.9% desde el inicio) · mitad/mitad sin LP: -7.46%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 235.79 $ | -0.93% (-14%/año) | +1.80% (+33%/año) |
| ±5% | tras 24 h | 67% | 2 | 135.77 $ | -3.20% (-41%/año) | +0.61% (+10%/año) |
| ±10% | al salir | 96% | 3 | 147.13 $ | -4.82% (-55%/año) | +3.01% (+61%/año) |
| ±10% | tras 24 h | 87% | 2 | 86.55 $ | -5.26% (-58%/año) | -1.54% (-22%/año) |
| ±20% | al salir | 99% | 1 | 77.05 $ | -5.23% (-58%/año) | +0.97% (+17%/año) |
| ±20% | tras 24 h | 94% | 1 | 55.16 $ | -7.92% (-74%/año) | +0.27% (+4%/año) |

## ARB ETH 0.05
Precio 1,472.67 (-14.9% desde el inicio) · mitad/mitad sin LP: -7.46%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 171.68 $ | -7.21% (-70%/año) | -3.87% (-47%/año) |
| ±5% | tras 24 h | 67% | 2 | 102.29 $ | -6.55% (-66%/año) | -2.59% (-35%/año) |
| ±10% | al salir | 96% | 3 | 104.54 $ | -9.15% (-79%/año) | -1.13% (-17%/año) |
| ±10% | tras 24 h | 87% | 1 | 82.46 $ | -3.06% (-39%/año) | -1.58% (-23%/año) |
| ±20% | al salir | 99% | 1 | 56.08 $ | -7.26% (-70%/año) | -1.10% (-16%/año) |
| ±20% | tras 24 h | 94% | 1 | 43.32 $ | -9.16% (-79%/año) | -0.88% (-13%/año) |

## ARB BTC 0.05
Precio 48,001.28 (-21.8% desde el inicio) · mitad/mitad sin LP: -10.92%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 8 | 130.51 $ | -21.12% (-98%/año) | -0.95% (-14%/año) |
| ±5% | tras 24 h | 74% | 3 | 77.38 $ | -17.27% (-95%/año) | -6.39% (-66%/año) |
| ±10% | al salir | 96% | 3 | 76.70 $ | -16.22% (-94%/año) | -3.97% (-48%/año) |
| ±10% | tras 24 h | 84% | 2 | 48.65 $ | -18.02% (-96%/año) | -5.71% (-61%/año) |
| ±20% | al salir | 98% | 1 | 47.57 $ | -11.62% (-86%/año) | -2.39% (-32%/año) |
| ±20% | tras 24 h | 92% | 1 | 26.20 $ | -22.09% (-98%/año) | -2.33% (-32%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
