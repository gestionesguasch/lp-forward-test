# Prueba en vivo de LP concentrado

**Actualizado:** 25/12/2026 23:31 UTC · **35.5 días de datos** · 105 lecturas · huecos: 412

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,589.48 (-8.2% desde el inicio) · mitad/mitad sin LP: -4.09%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 294.00 $ | -4.28% (-36%/año) | +1.62% (+18%/año) |
| ±5% | tras 24 h | 75% | 3 | 193.95 $ | +3.31% (+40%/año) | +0.14% (+1%/año) |
| ±10% | al salir | 97% | 4 | 188.71 $ | +0.11% (+1%/año) | +3.12% (+37%/año) |
| ±10% | tras 24 h | 84% | 3 | 151.27 $ | +0.69% (+7%/año) | +1.73% (+19%/año) |
| ±20% | al salir | 100% | 1 | 98.96 $ | -1.27% (-12%/año) | +1.37% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.57 $ | -4.05% (-35%/año) | +0.68% (+7%/año) |

## BASE ETH 0.05
Precio 1,588.08 (-8.2% desde el inicio) · mitad/mitad sin LP: -4.12%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 310.98 $ | +0.35% (+4%/año) | +1.59% (+18%/año) |
| ±5% | tras 24 h | 65% | 5 | 183.29 $ | -2.41% (-22%/año) | -0.55% (-6%/año) |
| ±10% | al salir | 97% | 4 | 187.86 $ | +0.64% (+7%/año) | +2.79% (+33%/año) |
| ±10% | tras 24 h | 88% | 3 | 125.28 $ | +0.15% (+2%/año) | -1.66% (-16%/año) |
| ±20% | al salir | 100% | 1 | 98.82 $ | -1.06% (-10%/año) | +1.02% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.78 $ | -3.94% (-34%/año) | +0.31% (+3%/año) |

## ARB ETH 0.05
Precio 1,587.49 (-8.3% desde el inicio) · mitad/mitad sin LP: -4.14%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 242.02 $ | -6.11% (-48%/año) | -4.13% (-35%/año) |
| ±5% | tras 24 h | 65% | 5 | 135.06 $ | -7.11% (-53%/año) | -5.04% (-41%/año) |
| ±10% | al salir | 97% | 4 | 142.46 $ | -4.06% (-35%/año) | -1.43% (-14%/año) |
| ±10% | tras 24 h | 84% | 3 | 105.03 $ | -3.80% (-33%/año) | -2.95% (-27%/año) |
| ±20% | al salir | 100% | 1 | 76.97 $ | -3.17% (-28%/año) | -1.08% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 64.10 $ | -5.32% (-43%/año) | -0.90% (-9%/año) |

## ARB BTC 0.05
Precio 49,827.92 (-18.9% desde el inicio) · mitad/mitad sin LP: -9.43%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 164.62 $ | -19.84% (-90%/año) | -1.60% (-15%/año) |
| ±5% | tras 24 h | 77% | 3 | 107.10 $ | -14.05% (-79%/año) | -7.30% (-54%/año) |
| ±10% | al salir | 96% | 5 | 95.85 $ | -16.96% (-85%/año) | -4.37% (-37%/año) |
| ±10% | tras 24 h | 87% | 2 | 67.24 $ | -16.12% (-84%/año) | -5.93% (-47%/año) |
| ±20% | al salir | 99% | 1 | 58.74 $ | -8.61% (-60%/año) | -2.46% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.46 $ | -20.74% (-91%/año) | -2.38% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
