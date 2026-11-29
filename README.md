# Prueba en vivo de LP concentrado

**Actualizado:** 29/11/2026 02:41 UTC · **8.6 días de datos** · 29 lecturas · huecos: 108

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,641.98 (-5.2% desde el inicio) · mitad/mitad sin LP: -2.58%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 47.50 $ | -2.50% (-66%/año) | -1.56% (-49%/año) |
| ±5% | tras 24 h | 77% | 0 | 34.08 $ | -0.70% (-26%/año) | -2.12% (-60%/año) |
| ±10% | al salir | 100% | 0 | 27.58 $ | -0.70% (-26%/año) | -0.88% (-31%/año) |
| ±10% | tras 24 h | 100% | 0 | 27.58 $ | -0.70% (-26%/año) | -0.88% (-31%/año) |
| ±20% | al salir | 100% | 0 | 15.23 $ | -1.61% (-50%/año) | -0.54% (-20%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.23 $ | -1.61% (-50%/año) | -0.54% (-20%/año) |

## BASE ETH 0.05
Precio 1,640.79 (-5.2% desde el inicio) · mitad/mitad sin LP: -2.60%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 45.02 $ | -2.39% (-64%/año) | -1.84% (-54%/año) |
| ±5% | tras 24 h | 77% | 0 | 33.14 $ | -0.74% (-27%/año) | -2.36% (-64%/año) |
| ±10% | al salir | 100% | 0 | 26.50 $ | -0.72% (-26%/año) | -1.12% (-38%/año) |
| ±10% | tras 24 h | 100% | 0 | 26.50 $ | -0.72% (-26%/año) | -1.12% (-38%/año) |
| ±20% | al salir | 100% | 0 | 14.20 $ | -1.61% (-50%/año) | -0.55% (-21%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.20 $ | -1.61% (-50%/año) | -0.55% (-21%/año) |

## ARB ETH 0.05
Precio 1,640.60 (-5.2% desde el inicio) · mitad/mitad sin LP: -2.60%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 46.03 $ | -2.31% (-63%/año) | -1.76% (-53%/año) |
| ±5% | tras 24 h | 77% | 0 | 34.57 $ | -0.62% (-23%/año) | -2.23% (-62%/año) |
| ±10% | al salir | 100% | 0 | 26.99 $ | -0.68% (-25%/año) | -1.09% (-37%/año) |
| ±10% | tras 24 h | 100% | 0 | 26.99 $ | -0.68% (-25%/año) | -1.09% (-37%/año) |
| ±20% | al salir | 100% | 0 | 14.47 $ | -1.60% (-49%/año) | -0.53% (-20%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.47 $ | -1.60% (-49%/año) | -0.53% (-20%/año) |

## ARB BTC 0.05
Precio 59,285.92 (-3.5% desde el inicio) · mitad/mitad sin LP: -1.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 29.48 $ | -2.51% (-66%/año) | -1.45% (-46%/año) |
| ±5% | tras 24 h | 89% | 0 | 24.41 $ | +0.04% (+2%/año) | -1.52% (-48%/año) |
| ±10% | al salir | 100% | 0 | 16.60 $ | -0.44% (-17%/año) | -0.70% (-26%/año) |
| ±10% | tras 24 h | 100% | 0 | 16.60 $ | -0.44% (-17%/año) | -0.70% (-26%/año) |
| ±20% | al salir | 100% | 0 | 8.88 $ | -1.07% (-37%/año) | -0.24% (-10%/año) |
| ±20% | tras 24 h | 100% | 0 | 8.88 $ | -1.07% (-37%/año) | -0.24% (-10%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
