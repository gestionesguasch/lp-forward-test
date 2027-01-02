# Prueba en vivo de LP concentrado

**Actualizado:** 02/01/2027 06:35 UTC · **42.8 días de datos** · 133 lecturas · huecos: 524

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,525.23 (-11.9% desde el inicio) · mitad/mitad sin LP: -5.95%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 314.32 $ | -4.45% (-32%/año) | -0.71% (-6%/año) |
| ±5% | tras 24 h | 78% | 3 | 214.20 $ | +3.33% (+32%/año) | -2.53% (-20%/año) |
| ±10% | al salir | 98% | 4 | 200.49 $ | -1.20% (-10%/año) | +1.89% (+17%/año) |
| ±10% | tras 24 h | 87% | 3 | 162.96 $ | -0.26% (-2%/año) | +0.50% (+4%/año) |
| ±20% | al salir | 100% | 1 | 105.07 $ | -1.58% (-13%/año) | +0.68% (+6%/año) |
| ±20% | tras 24 h | 97% | 1 | 82.66 $ | -4.29% (-31%/año) | -0.01% (-0%/año) |

## BASE ETH 0.05
Precio 1,525.71 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.92%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 337.98 $ | +0.69% (+6%/año) | -0.84% (-7%/año) |
| ±5% | tras 24 h | 69% | 5 | 206.47 $ | -1.50% (-12%/año) | -2.50% (-19%/año) |
| ±10% | al salir | 97% | 4 | 201.94 $ | -0.33% (-3%/año) | +1.51% (+14%/año) |
| ±10% | tras 24 h | 90% | 3 | 139.09 $ | -0.30% (-3%/año) | -2.93% (-22%/año) |
| ±20% | al salir | 100% | 1 | 105.99 $ | -1.23% (-10%/año) | +0.36% (+3%/año) |
| ±20% | tras 24 h | 97% | 1 | 83.89 $ | -4.02% (-30%/año) | -0.31% (-3%/año) |

## ARB ETH 0.05
Precio 1,525.67 (-11.8% desde el inicio) · mitad/mitad sin LP: -5.92%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 262.00 $ | -6.33% (-43%/año) | -6.88% (-46%/año) |
| ±5% | tras 24 h | 69% | 5 | 152.55 $ | -6.71% (-45%/año) | -7.38% (-48%/año) |
| ±10% | al salir | 97% | 4 | 153.16 $ | -5.24% (-37%/año) | -2.91% (-22%/año) |
| ±10% | tras 24 h | 87% | 3 | 115.63 $ | -4.71% (-34%/año) | -4.43% (-32%/año) |
| ±20% | al salir | 100% | 1 | 82.61 $ | -3.49% (-26%/año) | -1.87% (-15%/año) |
| ±20% | tras 24 h | 97% | 1 | 69.71 $ | -5.53% (-38%/año) | -1.67% (-13%/año) |

## ARB BTC 0.05
Precio 46,953.30 (-23.5% desde el inicio) · mitad/mitad sin LP: -11.77%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 177.50 $ | -21.91% (-88%/año) | -3.88% (-29%/año) |
| ±5% | tras 24 h | 77% | 4 | 118.11 $ | -17.51% (-81%/año) | -9.76% (-58%/año) |
| ±10% | al salir | 96% | 5 | 102.98 $ | -19.26% (-84%/año) | -5.58% (-39%/año) |
| ±10% | tras 24 h | 89% | 3 | 74.32 $ | -18.11% (-82%/año) | -7.18% (-47%/año) |
| ±20% | al salir | 99% | 1 | 62.76 $ | -11.34% (-64%/año) | -3.04% (-23%/año) |
| ±20% | tras 24 h | 95% | 1 | 39.69 $ | -21.07% (-87%/año) | -3.02% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
