# Prueba en vivo de LP concentrado

**Actualizado:** 24/12/2026 00:15 UTC · **33.5 días de datos** · 97 lecturas · huecos: 380

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,523.01 (-12.0% desde el inicio) · mitad/mitad sin LP: -6.01%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 287.22 $ | -5.62% (-47%/año) | +1.88% (+23%/año) |
| ±5% | tras 24 h | 74% | 3 | 185.90 $ | +0.40% (+4%/año) | +0.21% (+2%/año) |
| ±10% | al salir | 97% | 3 | 184.70 $ | -0.56% (-6%/año) | +3.35% (+43%/año) |
| ±10% | tras 24 h | 83% | 3 | 147.15 $ | -1.93% (-19%/año) | +1.75% (+21%/año) |
| ±20% | al salir | 100% | 1 | 96.80 $ | -2.44% (-24%/año) | +1.38% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 74.43 $ | -5.15% (-44%/año) | +0.69% (+8%/año) |

## BASE ETH 0.05
Precio 1,525.94 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.91%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 301.05 $ | -1.25% (-13%/año) | +1.65% (+20%/año) |
| ±5% | tras 24 h | 63% | 5 | 172.87 $ | -4.85% (-42%/año) | -0.59% (-6%/año) |
| ±10% | al salir | 97% | 3 | 182.88 $ | -0.25% (-3%/año) | +2.88% (+36%/año) |
| ±10% | tras 24 h | 88% | 3 | 119.69 $ | -2.23% (-22%/año) | -1.69% (-17%/año) |
| ±20% | al salir | 100% | 1 | 95.93 $ | -2.24% (-22%/año) | +1.00% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 73.90 $ | -5.02% (-43%/año) | +0.30% (+3%/año) |

## ARB ETH 0.05
Precio 1,525.95 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.92%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 11 | 235.27 $ | -7.33% (-56%/año) | -3.81% (-35%/año) |
| ±5% | tras 24 h | 63% | 5 | 127.91 $ | -9.16% (-65%/año) | -4.79% (-41%/año) |
| ±10% | al salir | 97% | 3 | 139.05 $ | -4.75% (-41%/año) | -1.21% (-12%/año) |
| ±10% | tras 24 h | 83% | 3 | 101.18 $ | -6.14% (-50%/año) | -2.82% (-27%/año) |
| ±20% | al salir | 100% | 1 | 74.92 $ | -4.26% (-38%/año) | -1.01% (-10%/año) |
| ±20% | tras 24 h | 96% | 1 | 62.06 $ | -6.29% (-51%/año) | -0.83% (-9%/año) |

## ARB BTC 0.05
Precio 46,977.90 (-23.5% desde el inicio) · mitad/mitad sin LP: -11.75%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 159.54 $ | -21.60% (-93%/año) | -1.61% (-16%/año) |
| ±5% | tras 24 h | 78% | 3 | 103.89 $ | -15.23% (-83%/año) | -7.17% (-56%/año) |
| ±10% | al salir | 96% | 4 | 93.10 $ | -18.01% (-89%/año) | -4.36% (-39%/año) |
| ±10% | tras 24 h | 89% | 2 | 65.82 $ | -16.54% (-86%/año) | -5.86% (-48%/año) |
| ±20% | al salir | 99% | 1 | 57.13 $ | -11.88% (-75%/año) | -2.51% (-24%/año) |
| ±20% | tras 24 h | 95% | 1 | 34.98 $ | -21.53% (-93%/año) | -2.40% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
