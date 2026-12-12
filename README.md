# Prueba en vivo de LP concentrado

**Actualizado:** 12/12/2026 11:28 UTC · **22.0 días de datos** · 57 lecturas · huecos: 220

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,464.85 (-15.4% desde el inicio) · mitad/mitad sin LP: -7.69%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 237.22 $ | -3.45% (-44%/año) | +2.99% (+63%/año) |
| ±5% | tras 24 h | 72% | 2 | 144.75 $ | -2.29% (-32%/año) | +1.39% (+26%/año) |
| ±10% | al salir | 96% | 3 | 155.04 $ | -4.71% (-55%/año) | +3.92% (+90%/año) |
| ±10% | tras 24 h | 87% | 1 | 124.98 $ | +0.52% (+9%/año) | +2.96% (+62%/año) |
| ±20% | al salir | 99% | 1 | 81.45 $ | -5.23% (-59%/año) | +1.64% (+31%/año) |
| ±20% | tras 24 h | 94% | 1 | 59.13 $ | -7.87% (-74%/año) | +0.95% (+17%/año) |

## BASE ETH 0.05
Precio 1,463.32 (-15.4% desde el inicio) · mitad/mitad sin LP: -7.72%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 234.85 $ | -1.37% (-21%/año) | +1.72% (+33%/año) |
| ±5% | tras 24 h | 67% | 2 | 135.30 $ | -3.25% (-42%/año) | +0.57% (+10%/año) |
| ±10% | al salir | 96% | 3 | 146.65 $ | -5.10% (-58%/año) | +2.96% (+62%/año) |
| ±10% | tras 24 h | 86% | 2 | 86.07 $ | -5.45% (-61%/año) | -1.58% (-23%/año) |
| ±20% | al salir | 99% | 1 | 76.80 $ | -5.49% (-61%/año) | +0.95% (+17%/año) |
| ±20% | tras 24 h | 94% | 1 | 54.91 $ | -8.15% (-76%/año) | +0.25% (+4%/año) |

## ARB ETH 0.05
Precio 1,463.47 (-15.4% desde el inicio) · mitad/mitad sin LP: -7.72%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 170.85 $ | -7.62% (-73%/año) | -3.94% (-49%/año) |
| ±5% | tras 24 h | 67% | 2 | 101.87 $ | -6.60% (-68%/año) | -2.62% (-36%/año) |
| ±10% | al salir | 96% | 3 | 104.11 $ | -9.42% (-81%/año) | -1.16% (-18%/año) |
| ±10% | tras 24 h | 87% | 1 | 82.02 $ | -3.56% (-45%/año) | -1.62% (-24%/año) |
| ±20% | al salir | 99% | 1 | 55.85 $ | -7.51% (-73%/año) | -1.13% (-17%/año) |
| ±20% | tras 24 h | 94% | 1 | 43.09 $ | -9.39% (-81%/año) | -0.90% (-14%/año) |

## ARB BTC 0.05
Precio 47,722.55 (-22.3% desde el inicio) · mitad/mitad sin LP: -11.15%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 8 | 129.68 $ | -21.34% (-98%/año) | -1.02% (-16%/año) |
| ±5% | tras 24 h | 73% | 3 | 76.52 $ | -17.48% (-96%/año) | -6.46% (-67%/año) |
| ±10% | al salir | 95% | 3 | 76.25 $ | -16.63% (-95%/año) | -4.02% (-49%/año) |
| ±10% | tras 24 h | 84% | 2 | 48.20 $ | -18.11% (-96%/año) | -5.74% (-63%/año) |
| ±20% | al salir | 98% | 1 | 47.32 $ | -11.96% (-88%/año) | -2.42% (-33%/año) |
| ±20% | tras 24 h | 92% | 1 | 25.98 $ | -22.19% (-98%/año) | -2.35% (-33%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
