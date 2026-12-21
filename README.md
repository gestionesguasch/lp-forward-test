# Prueba en vivo de LP concentrado

**Actualizado:** 21/12/2026 08:01 UTC · **30.8 días de datos** · 87 lecturas · huecos: 340

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,520.09 (-12.2% desde el inicio) · mitad/mitad sin LP: -6.10%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 275.01 $ | -5.30% (-48%/año) | +1.66% (+22%/año) |
| ±5% | tras 24 h | 74% | 3 | 174.96 $ | -0.83% (-9%/año) | -0.13% (-2%/año) |
| ±10% | al salir | 97% | 3 | 177.61 $ | -1.31% (-15%/año) | +3.11% (+44%/año) |
| ±10% | tras 24 h | 81% | 3 | 140.13 $ | -2.75% (-28%/año) | +1.51% (+19%/año) |
| ±20% | al salir | 100% | 1 | 93.13 $ | -2.87% (-29%/año) | +1.26% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 70.77 $ | -5.57% (-49%/año) | +0.57% (+7%/año) |

## BASE ETH 0.05
Precio 1,520.27 (-12.2% desde el inicio) · mitad/mitad sin LP: -6.08%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 286.62 $ | -1.23% (-14%/año) | +1.22% (+15%/año) |
| ±5% | tras 24 h | 60% | 5 | 159.37 $ | -6.41% (-54%/año) | -1.05% (-12%/año) |
| ±10% | al salir | 97% | 3 | 175.05 $ | -1.11% (-12%/año) | +2.67% (+37%/año) |
| ±10% | tras 24 h | 86% | 3 | 111.73 $ | -3.23% (-32%/año) | -1.93% (-21%/año) |
| ±20% | al salir | 100% | 1 | 91.80 $ | -2.75% (-28%/año) | +0.88% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 69.80 $ | -5.52% (-49%/año) | +0.17% (+2%/año) |

## ARB ETH 0.05
Precio 1,520.27 (-12.2% desde el inicio) · mitad/mitad sin LP: -6.08%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 224.76 $ | -7.00% (-58%/año) | -3.90% (-38%/año) |
| ±5% | tras 24 h | 60% | 5 | 117.94 $ | -10.36% (-73%/año) | -4.93% (-45%/año) |
| ±10% | al salir | 97% | 3 | 133.21 $ | -5.41% (-48%/año) | -1.25% (-14%/año) |
| ±10% | tras 24 h | 81% | 3 | 95.19 $ | -6.96% (-57%/año) | -2.89% (-29%/año) |
| ±20% | al salir | 100% | 1 | 71.73 $ | -4.68% (-43%/año) | -1.05% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 58.89 $ | -6.70% (-56%/año) | -0.87% (-10%/año) |

## ARB BTC 0.05
Precio 45,931.60 (-25.2% desde el inicio) · mitad/mitad sin LP: -12.61%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 152.39 $ | -23.43% (-96%/año) | -1.59% (-17%/año) |
| ±5% | tras 24 h | 76% | 3 | 96.36 $ | -17.03% (-89%/año) | -7.14% (-58%/año) |
| ±10% | al salir | 95% | 4 | 89.19 $ | -19.01% (-92%/año) | -4.35% (-41%/año) |
| ±10% | tras 24 h | 88% | 2 | 61.88 $ | -17.38% (-90%/año) | -5.85% (-51%/año) |
| ±20% | al salir | 99% | 1 | 54.94 $ | -13.45% (-82%/año) | -2.42% (-25%/año) |
| ±20% | tras 24 h | 94% | 1 | 32.97 $ | -22.17% (-95%/año) | -2.40% (-25%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
