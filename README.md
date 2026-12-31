# Prueba en vivo de LP concentrado

**Actualizado:** 31/12/2026 16:36 UTC · **41.2 días de datos** · 127 lecturas · huecos: 500

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,587.79 (-8.3% desde el inicio) · mitad/mitad sin LP: -4.14%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 309.57 $ | -2.76% (-22%/año) | -0.02% (-0%/año) |
| ±5% | tras 24 h | 78% | 3 | 208.87 $ | +4.77% (+51%/año) | -1.75% (-14%/año) |
| ±10% | al salir | 98% | 4 | 197.73 $ | +0.96% (+9%/año) | +2.21% (+21%/año) |
| ±10% | tras 24 h | 86% | 3 | 160.23 $ | +1.54% (+15%/año) | +0.82% (+7%/año) |
| ±20% | al salir | 100% | 1 | 103.64 $ | -0.82% (-7%/año) | +0.89% (+8%/año) |
| ±20% | tras 24 h | 97% | 1 | 81.24 $ | -3.60% (-28%/año) | +0.20% (+2%/año) |

## BASE ETH 0.05
Precio 1,584.28 (-8.5% desde el inicio) · mitad/mitad sin LP: -4.23%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 332.14 $ | +2.37% (+23%/año) | -0.00% (-0%/año) |
| ±5% | tras 24 h | 68% | 5 | 200.90 $ | -0.69% (-6%/año) | -1.69% (-14%/año) |
| ±10% | al salir | 97% | 4 | 198.89 $ | +1.62% (+15%/año) | +1.95% (+19%/año) |
| ±10% | tras 24 h | 90% | 3 | 136.10 $ | +1.14% (+11%/año) | -2.50% (-20%/año) |
| ±20% | al salir | 100% | 1 | 104.44 $ | -0.54% (-5%/año) | +0.58% (+5%/año) |
| ±20% | tras 24 h | 97% | 1 | 82.35 $ | -3.42% (-27%/año) | -0.09% (-1%/año) |

## ARB ETH 0.05
Precio 1,584.07 (-8.5% desde el inicio) · mitad/mitad sin LP: -4.24%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 12 | 257.54 $ | -4.64% (-34%/año) | -6.01% (-42%/año) |
| ±5% | tras 24 h | 68% | 5 | 148.16 $ | -5.83% (-41%/año) | -6.51% (-45%/año) |
| ±10% | al salir | 97% | 4 | 150.77 $ | -3.34% (-26%/año) | -2.45% (-20%/año) |
| ±10% | tras 24 h | 86% | 3 | 113.27 $ | -3.07% (-24%/año) | -3.97% (-30%/año) |
| ±20% | al salir | 100% | 1 | 81.35 $ | -2.77% (-22%/año) | -1.62% (-14%/año) |
| ±20% | tras 24 h | 97% | 1 | 68.46 $ | -4.92% (-36%/año) | -1.43% (-12%/año) |

## ARB BTC 0.05
Precio 49,238.62 (-19.8% desde el inicio) · mitad/mitad sin LP: -9.91%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 11 | 175.20 $ | -19.26% (-85%/año) | -3.31% (-26%/año) |
| ±5% | tras 24 h | 77% | 4 | 116.42 $ | -14.13% (-74%/año) | -9.20% (-57%/año) |
| ±10% | al salir | 96% | 5 | 101.52 $ | -16.88% (-81%/año) | -5.29% (-38%/año) |
| ±10% | tras 24 h | 88% | 3 | 72.84 $ | -15.75% (-78%/año) | -6.92% (-47%/año) |
| ±20% | al salir | 99% | 1 | 61.94 $ | -8.86% (-56%/año) | -2.90% (-23%/año) |
| ±20% | tras 24 h | 94% | 1 | 38.94 $ | -20.56% (-87%/año) | -2.88% (-23%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
