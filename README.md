# Prueba en vivo de LP concentrado

**Actualizado:** 30/11/2026 01:26 UTC · **9.6 días de datos** · 32 lecturas · huecos: 120

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,660.83 (-4.1% desde el inicio) · mitad/mitad sin LP: -2.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 51.48 $ | -1.31% (-40%/año) | -1.59% (-46%/año) |
| ±5% | tras 24 h | 74% | 0 | 36.19 $ | +0.57% (+24%/año) | -2.01% (-54%/año) |
| ±10% | al salir | 100% | 0 | 29.71 $ | +0.33% (+13%/año) | -0.88% (-29%/año) |
| ±10% | tras 24 h | 100% | 0 | 29.71 $ | +0.33% (+13%/año) | -0.88% (-29%/año) |
| ±20% | al salir | 100% | 0 | 16.41 $ | -0.80% (-26%/año) | -0.46% (-16%/año) |
| ±20% | tras 24 h | 100% | 0 | 16.41 $ | -0.80% (-26%/año) | -0.46% (-16%/año) |

## BASE ETH 0.05
Precio 1,656.63 (-4.3% desde el inicio) · mitad/mitad sin LP: -2.14%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 48.98 $ | -1.36% (-41%/año) | -1.86% (-51%/año) |
| ±5% | tras 24 h | 74% | 0 | 35.18 $ | +0.37% (+15%/año) | -2.27% (-58%/año) |
| ±10% | al salir | 100% | 0 | 28.59 $ | +0.19% (+7%/año) | -1.12% (-35%/año) |
| ±10% | tras 24 h | 100% | 0 | 28.59 $ | +0.19% (+7%/año) | -1.12% (-35%/año) |
| ±20% | al salir | 100% | 0 | 15.33 $ | -0.91% (-29%/año) | -0.48% (-17%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.33 $ | -0.91% (-29%/año) | -0.48% (-17%/año) |

## ARB ETH 0.05
Precio 1,656.55 (-4.3% desde el inicio) · mitad/mitad sin LP: -2.14%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 49.84 $ | -1.29% (-39%/año) | -1.79% (-50%/año) |
| ±5% | tras 24 h | 74% | 0 | 36.59 $ | +0.50% (+21%/año) | -2.15% (-56%/año) |
| ±10% | al salir | 100% | 0 | 29.02 $ | +0.22% (+9%/año) | -1.09% (-34%/año) |
| ±10% | tras 24 h | 100% | 0 | 29.02 $ | +0.22% (+9%/año) | -1.09% (-34%/año) |
| ±20% | al salir | 100% | 0 | 15.55 $ | -0.90% (-29%/año) | -0.46% (-16%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.55 $ | -0.90% (-29%/año) | -0.46% (-16%/año) |

## ARB BTC 0.05
Precio 60,077.02 (-2.2% desde el inicio) · mitad/mitad sin LP: -1.09%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 31.91 $ | -1.17% (-36%/año) | -1.70% (-48%/año) |
| ±5% | tras 24 h | 90% | 0 | 26.85 $ | +1.31% (+64%/año) | -1.77% (-49%/año) |
| ±10% | al salir | 100% | 0 | 17.88 $ | +0.53% (+22%/año) | -0.74% (-25%/año) |
| ±10% | tras 24 h | 100% | 0 | 17.88 $ | +0.53% (+22%/año) | -0.74% (-25%/año) |
| ±20% | al salir | 100% | 0 | 9.56 $ | -0.25% (-9%/año) | -0.26% (-9%/año) |
| ±20% | tras 24 h | 100% | 0 | 9.56 $ | -0.25% (-9%/año) | -0.26% (-9%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
