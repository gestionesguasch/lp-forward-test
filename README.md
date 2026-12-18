# Prueba en vivo de LP concentrado

**Actualizado:** 18/12/2026 19:42 UTC · **28.3 días de datos** · 73 lecturas · huecos: 284

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,499.87 (-13.4% desde el inicio) · mitad/mitad sin LP: -6.68%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 263.99 $ | -4.89% (-48%/año) | +1.80% (+26%/año) |
| ±5% | tras 24 h | 75% | 2 | 168.75 $ | +0.14% (+2%/año) | -0.13% (-2%/año) |
| ±10% | al salir | 97% | 3 | 171.31 $ | -2.28% (-26%/año) | +3.13% (+49%/año) |
| ±10% | tras 24 h | 84% | 2 | 136.67 $ | -1.45% (-17%/año) | +1.58% (+22%/año) |
| ±20% | al salir | 100% | 1 | 89.87 $ | -3.59% (-38%/año) | +1.23% (+17%/año) |
| ±20% | tras 24 h | 95% | 1 | 67.52 $ | -6.27% (-57%/año) | +0.54% (+7%/año) |

## BASE ETH 0.05
Precio 1,503.44 (-13.1% desde el inicio) · mitad/mitad sin LP: -6.56%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 270.91 $ | -1.18% (-14%/año) | +0.91% (+12%/año) |
| ±5% | tras 24 h | 60% | 4 | 151.41 $ | -6.57% (-58%/año) | -1.31% (-16%/año) |
| ±10% | al salir | 97% | 3 | 166.97 $ | -2.18% (-25%/año) | +2.48% (+37%/año) |
| ±10% | tras 24 h | 89% | 2 | 106.37 $ | -2.94% (-32%/año) | -2.07% (-24%/año) |
| ±20% | al salir | 100% | 1 | 87.53 $ | -3.50% (-37%/año) | +0.76% (+10%/año) |
| ±20% | tras 24 h | 95% | 1 | 65.56 $ | -6.24% (-56%/año) | +0.06% (+1%/año) |

## ARB ETH 0.05
Precio 1,503.28 (-13.1% desde el inicio) · mitad/mitad sin LP: -6.57%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 214.36 $ | -6.51% (-58%/año) | -3.75% (-39%/año) |
| ±5% | tras 24 h | 60% | 4 | 112.59 $ | -10.28% (-75%/año) | -4.95% (-48%/año) |
| ±10% | al salir | 97% | 3 | 127.74 $ | -6.21% (-56%/año) | -1.20% (-14%/año) |
| ±10% | tras 24 h | 84% | 2 | 92.23 $ | -5.70% (-53%/año) | -2.93% (-32%/año) |
| ±20% | al salir | 100% | 1 | 68.75 $ | -5.31% (-51%/año) | -1.04% (-13%/año) |
| ±20% | tras 24 h | 95% | 1 | 55.92 $ | -7.29% (-62%/año) | -0.86% (-10%/año) |

## ARB BTC 0.05
Precio 45,784.77 (-25.5% desde el inicio) · mitad/mitad sin LP: -12.73%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 147.35 $ | -22.77% (-96%/año) | -1.38% (-16%/año) |
| ±5% | tras 24 h | 74% | 3 | 90.67 $ | -17.78% (-92%/año) | -6.94% (-60%/año) |
| ±10% | al salir | 95% | 4 | 86.24 $ | -19.40% (-94%/año) | -4.25% (-43%/año) |
| ±10% | tras 24 h | 87% | 2 | 58.91 $ | -17.76% (-92%/año) | -5.75% (-53%/año) |
| ±20% | al salir | 99% | 1 | 53.28 $ | -13.82% (-85%/año) | -2.46% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 31.45 $ | -22.39% (-96%/año) | -2.35% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
