# Prueba en vivo de LP concentrado

**Actualizado:** 15/12/2026 04:06 UTC · **24.7 días de datos** · 61 lecturas · huecos: 236

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,380.31 (-20.3% desde el inicio) · mitad/mitad sin LP: -10.14%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 243.32 $ | -8.30% (-72%/año) | +1.67% (+28%/año) |
| ±5% | tras 24 h | 73% | 2 | 149.71 $ | -3.77% (-43%/año) | -0.17% (-3%/año) |
| ±10% | al salir | 96% | 3 | 159.33 $ | -7.40% (-68%/año) | +3.06% (+56%/año) |
| ±10% | tras 24 h | 87% | 1 | 128.16 $ | -4.13% (-46%/año) | +2.06% (+35%/año) |
| ±20% | al salir | 99% | 1 | 83.68 $ | -7.55% (-69%/año) | +1.18% (+19%/año) |
| ±20% | tras 24 h | 95% | 1 | 61.35 $ | -10.10% (-79%/año) | +0.49% (+8%/año) |

## BASE ETH 0.05
Precio 1,377.66 (-20.4% desde el inicio) · mitad/mitad sin LP: -10.20%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 242.34 $ | -5.58% (-57%/año) | +0.09% (+1%/año) |
| ±5% | tras 24 h | 63% | 3 | 138.79 $ | -8.62% (-74%/año) | -1.46% (-20%/año) |
| ±10% | al salir | 96% | 3 | 151.96 $ | -7.74% (-70%/año) | +2.17% (+37%/año) |
| ±10% | tras 24 h | 88% | 2 | 91.37 $ | -7.22% (-67%/año) | -2.36% (-30%/año) |
| ±20% | al salir | 99% | 1 | 79.60 $ | -7.82% (-70%/año) | +0.58% (+9%/año) |
| ±20% | tras 24 h | 95% | 1 | 57.69 $ | -10.34% (-80%/año) | -0.12% (-2%/año) |

## ARB ETH 0.05
Precio 1,377.29 (-20.4% desde el inicio) · mitad/mitad sin LP: -10.21%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 176.44 $ | -11.75% (-84%/año) | -5.63% (-58%/año) |
| ±5% | tras 24 h | 63% | 3 | 104.47 $ | -11.89% (-85%/año) | -4.68% (-51%/año) |
| ±10% | al salir | 96% | 3 | 108.07 $ | -12.08% (-85%/año) | -2.04% (-26%/año) |
| ±10% | tras 24 h | 87% | 1 | 85.02 $ | -8.36% (-73%/año) | -2.41% (-30%/año) |
| ±20% | al salir | 99% | 1 | 58.01 $ | -9.92% (-79%/año) | -1.56% (-21%/año) |
| ±20% | tras 24 h | 95% | 1 | 45.24 $ | -11.63% (-84%/año) | -1.32% (-18%/año) |

## ARB BTC 0.05
Precio 44,975.28 (-26.8% desde el inicio) · mitad/mitad sin LP: -13.38%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 8 | 135.11 $ | -23.65% (-98%/año) | -1.65% (-22%/año) |
| ±5% | tras 24 h | 76% | 3 | 82.14 $ | -19.78% (-96%/año) | -7.12% (-66%/año) |
| ±10% | al salir | 94% | 4 | 78.52 $ | -20.82% (-97%/año) | -4.53% (-50%/año) |
| ±10% | tras 24 h | 86% | 2 | 51.14 $ | -19.06% (-96%/año) | -6.08% (-60%/año) |
| ±20% | al salir | 98% | 1 | 48.95 $ | -15.40% (-92%/año) | -2.67% (-33%/año) |
| ±20% | tras 24 h | 93% | 1 | 27.48 $ | -23.22% (-98%/año) | -2.52% (-31%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
