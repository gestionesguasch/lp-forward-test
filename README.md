# Prueba en vivo de LP concentrado

**Actualizado:** 28/11/2026 21:44 UTC · **8.4 días de datos** · 28 lecturas · huecos: 104

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,641.59 (-5.2% desde el inicio) · mitad/mitad sin LP: -2.59%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 47.42 $ | -2.52% (-67%/año) | -1.57% (-50%/año) |
| ±5% | tras 24 h | 79% | 0 | 34.08 $ | -0.72% (-27%/año) | -2.13% (-61%/año) |
| ±10% | al salir | 100% | 0 | 27.53 $ | -0.72% (-27%/año) | -0.89% (-32%/año) |
| ±10% | tras 24 h | 100% | 0 | 27.53 $ | -0.72% (-27%/año) | -0.89% (-32%/año) |
| ±20% | al salir | 100% | 0 | 15.21 $ | -1.63% (-51%/año) | -0.54% (-21%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.21 $ | -1.63% (-51%/año) | -0.54% (-21%/año) |

## BASE ETH 0.05
Precio 1,637.63 (-5.4% desde el inicio) · mitad/mitad sin LP: -2.69%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 44.85 $ | -2.54% (-67%/año) | -1.86% (-56%/año) |
| ±5% | tras 24 h | 79% | 0 | 33.14 $ | -0.93% (-33%/año) | -2.36% (-65%/año) |
| ±10% | al salir | 100% | 0 | 26.40 $ | -0.87% (-32%/año) | -1.14% (-39%/año) |
| ±10% | tras 24 h | 100% | 0 | 26.40 $ | -0.87% (-32%/año) | -1.14% (-39%/año) |
| ±20% | al salir | 100% | 0 | 14.15 $ | -1.73% (-53%/año) | -0.56% (-22%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.15 $ | -1.73% (-53%/año) | -0.56% (-22%/año) |

## ARB ETH 0.05
Precio 1,637.42 (-5.4% desde el inicio) · mitad/mitad sin LP: -2.70%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 96% | 2 | 45.86 $ | -2.47% (-66%/año) | -1.78% (-54%/año) |
| ±5% | tras 24 h | 79% | 0 | 34.57 $ | -0.80% (-30%/año) | -2.24% (-63%/año) |
| ±10% | al salir | 100% | 0 | 26.90 $ | -0.84% (-31%/año) | -1.10% (-38%/año) |
| ±10% | tras 24 h | 100% | 0 | 26.90 $ | -0.84% (-31%/año) | -1.10% (-38%/año) |
| ±20% | al salir | 100% | 0 | 14.42 $ | -1.72% (-53%/año) | -0.54% (-21%/año) |
| ±20% | tras 24 h | 100% | 0 | 14.42 $ | -1.72% (-53%/año) | -0.54% (-21%/año) |

## ARB BTC 0.05
Precio 59,211.40 (-3.6% desde el inicio) · mitad/mitad sin LP: -1.79%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 29.38 $ | -2.64% (-69%/año) | -1.46% (-47%/año) |
| ±5% | tras 24 h | 88% | 0 | 24.31 $ | -0.08% (-3%/año) | -1.52% (-49%/año) |
| ±10% | al salir | 100% | 0 | 16.54 $ | -0.53% (-21%/año) | -0.71% (-27%/año) |
| ±10% | tras 24 h | 100% | 0 | 16.54 $ | -0.53% (-21%/año) | -0.71% (-27%/año) |
| ±20% | al salir | 100% | 0 | 8.85 $ | -1.14% (-39%/año) | -0.24% (-10%/año) |
| ±20% | tras 24 h | 100% | 0 | 8.85 $ | -1.14% (-39%/año) | -0.24% (-10%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
