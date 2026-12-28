# Prueba en vivo de LP concentrado

**Actualizado:** 28/12/2026 20:24 UTC · **38.3 días de datos** · 117 lecturas · huecos: 460

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,552.54 (-10.3% desde el inicio) · mitad/mitad sin LP: -5.16%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 299.98 $ | -4.76% (-37%/año) | +1.48% (+15%/año) |
| ±5% | tras 24 h | 77% | 3 | 200.66 $ | +3.03% (+33%/año) | -0.01% (-0%/año) |
| ±10% | al salir | 97% | 4 | 192.17 $ | -0.87% (-8%/año) | +3.05% (+33%/año) |
| ±10% | tras 24 h | 85% | 3 | 154.71 $ | -0.08% (-1%/año) | +1.66% (+17%/año) |
| ±20% | al salir | 100% | 1 | 100.76 $ | -1.56% (-14%/año) | +1.33% (+13%/año) |
| ±20% | tras 24 h | 97% | 1 | 78.37 $ | -4.30% (-34%/año) | +0.64% (+6%/año) |

## BASE ETH 0.05
Precio 1,556.50 (-10.1% desde el inicio) · mitad/mitad sin LP: -5.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 319.62 $ | +0.22% (+2%/año) | +1.68% (+17%/año) |
| ±5% | tras 24 h | 67% | 5 | 191.52 $ | -2.10% (-18%/año) | -0.45% (-4%/año) |
| ±10% | al salir | 97% | 4 | 192.36 $ | -0.01% (-0%/año) | +2.85% (+31%/año) |
| ±10% | tras 24 h | 89% | 3 | 129.70 $ | -0.23% (-2%/año) | -1.61% (-14%/año) |
| ±20% | al salir | 100% | 1 | 101.11 $ | -1.23% (-11%/año) | +1.04% (+10%/año) |
| ±20% | tras 24 h | 97% | 1 | 79.05 $ | -4.06% (-33%/año) | +0.34% (+3%/año) |

## ARB ETH 0.05
Precio 1,556.55 (-10.1% desde el inicio) · mitad/mitad sin LP: -5.03%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 248.34 $ | -6.40% (-47%/año) | -4.21% (-34%/año) |
| ±5% | tras 24 h | 67% | 5 | 141.29 $ | -6.98% (-50%/año) | -5.10% (-39%/año) |
| ±10% | al salir | 97% | 4 | 145.84 $ | -4.75% (-37%/año) | -1.46% (-13%/año) |
| ±10% | tras 24 h | 85% | 3 | 108.38 $ | -4.35% (-35%/año) | -2.99% (-25%/año) |
| ±20% | al salir | 100% | 1 | 78.75 $ | -3.38% (-28%/año) | -1.10% (-10%/año) |
| ±20% | tras 24 h | 97% | 1 | 65.87 $ | -5.48% (-41%/año) | -0.92% (-8%/año) |

## ARB BTC 0.05
Precio 48,718.17 (-20.7% desde el inicio) · mitad/mitad sin LP: -10.34%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 168.97 $ | -20.40% (-89%/año) | -1.60% (-14%/año) |
| ±5% | tras 24 h | 75% | 4 | 109.82 $ | -15.45% (-80%/año) | -7.39% (-52%/año) |
| ±10% | al salir | 96% | 5 | 98.18 $ | -17.71% (-84%/año) | -4.35% (-35%/año) |
| ±10% | tras 24 h | 87% | 3 | 69.46 $ | -16.57% (-82%/año) | -5.97% (-44%/año) |
| ±20% | al salir | 99% | 1 | 60.06 $ | -9.59% (-62%/año) | -2.48% (-21%/año) |
| ±20% | tras 24 h | 95% | 1 | 37.67 $ | -20.78% (-89%/año) | -2.39% (-21%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
