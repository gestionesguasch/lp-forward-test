# Prueba en vivo de LP concentrado

**Actualizado:** 07/12/2026 11:58 UTC · **17.0 días de datos** · 48 lecturas · huecos: 184

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,476.13 (-14.7% desde el inicio) · mitad/mitad sin LP: -7.37%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 213.94 $ | -3.80% (-57%/año) | +2.94% (+86%/año) |
| ±5% | tras 24 h | 68% | 2 | 123.13 $ | -4.42% (-62%/año) | +1.05% (+25%/año) |
| ±10% | al salir | 95% | 3 | 140.50 $ | -5.87% (-73%/año) | +3.77% (+122%/año) |
| ±10% | tras 24 h | 83% | 1 | 110.48 $ | -0.38% (-8%/año) | +2.78% (+80%/año) |
| ±20% | al salir | 99% | 1 | 73.93 $ | -5.71% (-72%/año) | +1.55% (+39%/año) |
| ±20% | tras 24 h | 92% | 1 | 51.63 $ | -8.36% (-85%/año) | +0.86% (+20%/año) |

## BASE ETH 0.05
Precio 1,479.43 (-14.5% desde el inicio) · mitad/mitad sin LP: -7.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 7 | 205.26 $ | -3.75% (-56%/año) | +1.49% (+38%/año) |
| ±5% | tras 24 h | 67% | 2 | 115.67 $ | -5.21% (-68%/año) | +0.23% (+5%/año) |
| ±10% | al salir | 95% | 3 | 131.66 $ | -6.20% (-75%/año) | +2.84% (+83%/año) |
| ±10% | tras 24 h | 82% | 2 | 71.09 $ | -6.71% (-78%/año) | -1.69% (-31%/año) |
| ±20% | al salir | 99% | 1 | 68.89 $ | -5.89% (-73%/año) | +0.87% (+20%/año) |
| ±20% | tras 24 h | 92% | 1 | 47.05 $ | -8.58% (-85%/año) | +0.17% (+4%/año) |

## ARB ETH 0.05
Precio 1,479.37 (-14.5% desde el inicio) · mitad/mitad sin LP: -7.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 7 | 145.74 $ | -9.59% (-89%/año) | -3.89% (-57%/año) |
| ±5% | tras 24 h | 67% | 2 | 85.22 $ | -8.26% (-84%/año) | -2.73% (-45%/año) |
| ±10% | al salir | 95% | 3 | 91.16 $ | -10.34% (-90%/año) | -1.14% (-22%/año) |
| ±10% | tras 24 h | 83% | 1 | 68.50 $ | -4.14% (-60%/año) | -1.63% (-30%/año) |
| ±20% | al salir | 99% | 1 | 48.77 $ | -7.83% (-83%/año) | -1.13% (-22%/año) |
| ±20% | tras 24 h | 92% | 1 | 36.06 $ | -9.75% (-89%/año) | -0.90% (-18%/año) |

## ARB BTC 0.05
Precio 47,622.69 (-22.5% desde el inicio) · mitad/mitad sin LP: -11.23%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 113.35 $ | -19.09% (-99%/año) | -0.64% (-13%/año) |
| ±5% | tras 24 h | 72% | 2 | 62.39 $ | -19.49% (-99%/año) | -6.26% (-75%/año) |
| ±10% | al salir | 96% | 2 | 66.48 $ | -15.10% (-97%/año) | -3.70% (-56%/año) |
| ±10% | tras 24 h | 82% | 2 | 39.04 $ | -19.05% (-99%/año) | -5.97% (-73%/año) |
| ±20% | al salir | 98% | 1 | 41.31 $ | -12.68% (-95%/año) | -2.27% (-39%/año) |
| ±20% | tras 24 h | 90% | 1 | 20.45 $ | -22.77% (-100%/año) | -2.24% (-39%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
