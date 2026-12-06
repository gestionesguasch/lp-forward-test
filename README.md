# Prueba en vivo de LP concentrado

**Actualizado:** 06/12/2026 12:38 UTC · **16.0 días de datos** · 45 lecturas · huecos: 172

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,442.35 (-16.7% desde el inicio) · mitad/mitad sin LP: -8.34%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 206.22 $ | -4.83% (-68%/año) | +2.27% (+67%/año) |
| ±5% | tras 24 h | 66% | 2 | 115.46 $ | -5.44% (-72%/año) | +0.39% (+9%/año) |
| ±10% | al salir | 94% | 3 | 136.23 $ | -7.25% (-82%/año) | +3.42% (+115%/año) |
| ±10% | tras 24 h | 82% | 1 | 106.22 $ | -2.53% (-44%/año) | +2.42% (+72%/año) |
| ±20% | al salir | 99% | 1 | 71.72 $ | -6.79% (-80%/año) | +1.36% (+36%/año) |
| ±20% | tras 24 h | 92% | 1 | 49.43 $ | -9.40% (-89%/año) | +0.68% (+17%/año) |

## BASE ETH 0.05
Precio 1,440.61 (-16.8% desde el inicio) · mitad/mitad sin LP: -8.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 197.55 $ | -4.64% (-66%/año) | +0.92% (+23%/año) |
| ±5% | tras 24 h | 66% | 2 | 108.08 $ | -6.13% (-76%/año) | -0.39% (-8%/año) |
| ±10% | al salir | 94% | 3 | 126.94 $ | -7.74% (-84%/año) | +2.48% (+75%/año) |
| ±10% | tras 24 h | 81% | 2 | 66.38 $ | -7.86% (-85%/año) | -2.05% (-38%/año) |
| ±20% | al salir | 99% | 1 | 66.39 $ | -7.13% (-81%/año) | +0.67% (+16%/año) |
| ±20% | tras 24 h | 92% | 1 | 44.57 $ | -9.75% (-90%/año) | -0.03% (-1%/año) |

## ARB ETH 0.05
Precio 1,440.53 (-16.8% desde el inicio) · mitad/mitad sin LP: -8.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 139.38 $ | -10.33% (-92%/año) | -4.33% (-64%/año) |
| ±5% | tras 24 h | 66% | 2 | 78.77 $ | -9.06% (-89%/año) | -3.24% (-53%/año) |
| ±10% | al salir | 94% | 3 | 87.19 $ | -11.76% (-94%/año) | -1.43% (-28%/año) |
| ±10% | tras 24 h | 82% | 1 | 64.36 $ | -6.55% (-79%/año) | -1.95% (-36%/año) |
| ±20% | al salir | 99% | 1 | 46.61 $ | -9.04% (-88%/año) | -1.30% (-26%/año) |
| ±20% | tras 24 h | 92% | 1 | 33.90 $ | -10.87% (-93%/año) | -1.06% (-22%/año) |

## ARB BTC 0.05
Precio 46,450.74 (-24.4% desde el inicio) · mitad/mitad sin LP: -12.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 107.09 $ | -20.47% (-99%/año) | -1.14% (-23%/año) |
| ±5% | tras 24 h | 75% | 2 | 60.99 $ | -19.63% (-99%/año) | -6.39% (-78%/año) |
| ±10% | al salir | 96% | 2 | 63.10 $ | -16.02% (-98%/año) | -3.97% (-60%/año) |
| ±10% | tras 24 h | 81% | 2 | 35.71 $ | -19.75% (-99%/año) | -6.23% (-77%/año) |
| ±20% | al salir | 98% | 1 | 39.45 $ | -14.31% (-97%/año) | -2.39% (-42%/año) |
| ±20% | tras 24 h | 89% | 1 | 18.75 $ | -23.36% (-100%/año) | -2.38% (-42%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
