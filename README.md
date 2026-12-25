# Prueba en vivo de LP concentrado

**Actualizado:** 25/12/2026 13:31 UTC · **35.1 días de datos** · 103 lecturas · huecos: 404

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,585.15 (-8.4% desde el inicio) · mitad/mitad sin LP: -4.22%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 12 | 292.92 $ | -4.49% (-38%/año) | +1.59% (+18%/año) |
| ±5% | tras 24 h | 75% | 3 | 192.73 $ | +3.10% (+37%/año) | +0.11% (+1%/año) |
| ±10% | al salir | 97% | 3 | 188.24 $ | +0.23% (+2%/año) | +3.30% (+40%/año) |
| ±10% | tras 24 h | 84% | 3 | 150.65 $ | +0.51% (+5%/año) | +1.71% (+19%/año) |
| ±20% | al salir | 100% | 1 | 98.63 $ | -1.35% (-13%/año) | +1.36% (+15%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.25 $ | -4.12% (-35%/año) | +0.67% (+7%/año) |

## BASE ETH 0.05
Precio 1,586.53 (-8.3% desde el inicio) · mitad/mitad sin LP: -4.16%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 309.21 $ | +0.13% (+1%/año) | +1.48% (+17%/año) |
| ±5% | tras 24 h | 64% | 5 | 181.60 $ | -2.59% (-24%/año) | -0.65% (-7%/año) |
| ±10% | al salir | 97% | 4 | 186.93 $ | +0.50% (+5%/año) | +2.74% (+32%/año) |
| ±10% | tras 24 h | 88% | 3 | 124.37 $ | +0.02% (+0%/año) | -1.71% (-16%/año) |
| ±20% | al salir | 100% | 1 | 98.35 $ | -1.13% (-11%/año) | +0.99% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 76.31 $ | -4.01% (-35%/año) | +0.28% (+3%/año) |

## ARB ETH 0.05
Precio 1,586.53 (-8.3% desde el inicio) · mitad/mitad sin LP: -4.17%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 12 | 240.74 $ | -6.26% (-49%/año) | -4.19% (-36%/año) |
| ±5% | tras 24 h | 64% | 5 | 133.80 $ | -7.24% (-54%/año) | -5.10% (-42%/año) |
| ±10% | al salir | 97% | 4 | 141.77 $ | -4.16% (-36%/año) | -1.47% (-14%/año) |
| ±10% | tras 24 h | 84% | 3 | 104.35 $ | -3.90% (-34%/año) | -2.99% (-27%/año) |
| ±20% | al salir | 100% | 1 | 76.61 $ | -3.21% (-29%/año) | -1.10% (-11%/año) |
| ±20% | tras 24 h | 96% | 1 | 63.74 $ | -5.37% (-44%/año) | -0.92% (-9%/año) |

## ARB BTC 0.05
Precio 49,555.67 (-19.3% desde el inicio) · mitad/mitad sin LP: -9.66%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 11 | 163.65 $ | -20.14% (-90%/año) | -1.66% (-16%/año) |
| ±5% | tras 24 h | 78% | 3 | 107.10 $ | -14.05% (-79%/año) | -7.30% (-55%/año) |
| ±10% | al salir | 96% | 5 | 95.33 $ | -17.23% (-86%/año) | -4.42% (-38%/año) |
| ±10% | tras 24 h | 88% | 2 | 67.24 $ | -16.12% (-84%/año) | -5.93% (-47%/año) |
| ±20% | al salir | 99% | 1 | 58.45 $ | -8.90% (-62%/año) | -2.48% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 36.19 $ | -20.80% (-91%/año) | -2.40% (-22%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
