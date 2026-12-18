# Prueba en vivo de LP concentrado

**Actualizado:** 18/12/2026 08:09 UTC · **27.8 días de datos** · 71 lecturas · huecos: 276

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,429.49 (-17.4% desde el inicio) · mitad/mitad sin LP: -8.71%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 260.08 $ | -8.13% (-67%/año) | +1.93% (+28%/año) |
| ±5% | tras 24 h | 75% | 2 | 165.69 $ | -0.64% (-8%/año) | -0.01% (-0%/año) |
| ±10% | al salir | 97% | 3 | 169.09 $ | -4.40% (-45%/año) | +3.20% (+51%/año) |
| ±10% | tras 24 h | 83% | 2 | 134.33 $ | -2.50% (-28%/año) | +1.66% (+24%/año) |
| ±20% | al salir | 99% | 1 | 88.72 $ | -5.46% (-52%/año) | +1.27% (+18%/año) |
| ±20% | tras 24 h | 95% | 1 | 66.38 $ | -8.06% (-67%/año) | +0.58% (+8%/año) |

## BASE ETH 0.05
Precio 1,432.77 (-17.2% desde el inicio) · mitad/mitad sin LP: -8.61%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 266.26 $ | -4.66% (-47%/año) | +1.05% (+15%/año) |
| ±5% | tras 24 h | 61% | 4 | 150.54 $ | -6.68% (-60%/año) | -1.28% (-16%/año) |
| ±10% | al salir | 97% | 3 | 164.66 $ | -4.23% (-43%/año) | +2.55% (+39%/año) |
| ±10% | tras 24 h | 89% | 2 | 104.06 $ | -4.27% (-44%/año) | -1.99% (-23%/año) |
| ±20% | al salir | 99% | 1 | 86.31 $ | -5.36% (-51%/año) | +0.79% (+11%/año) |
| ±20% | tras 24 h | 95% | 1 | 64.35 $ | -7.98% (-66%/año) | +0.09% (+1%/año) |

## ARB ETH 0.05
Precio 1,432.92 (-17.2% desde el inicio) · mitad/mitad sin LP: -8.60%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 210.98 $ | -9.69% (-74%/año) | -3.52% (-38%/año) |
| ±5% | tras 24 h | 61% | 4 | 111.79 $ | -10.38% (-76%/año) | -4.92% (-48%/año) |
| ±10% | al salir | 97% | 3 | 126.05 $ | -8.11% (-67%/año) | -1.09% (-13%/año) |
| ±10% | tras 24 h | 83% | 2 | 90.44 $ | -6.58% (-59%/año) | -2.80% (-31%/año) |
| ±20% | al salir | 99% | 1 | 67.82 $ | -7.13% (-62%/año) | -1.02% (-13%/año) |
| ±20% | tras 24 h | 95% | 1 | 55.00 $ | -8.96% (-71%/año) | -0.80% (-10%/año) |

## ARB BTC 0.05
Precio 44,909.64 (-26.9% desde el inicio) · mitad/mitad sin LP: -13.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 145.39 $ | -23.35% (-97%/año) | -1.43% (-17%/año) |
| ±5% | tras 24 h | 74% | 3 | 88.61 $ | -19.23% (-94%/año) | -6.97% (-61%/año) |
| ±10% | al salir | 95% | 4 | 85.18 $ | -20.21% (-95%/año) | -4.26% (-44%/año) |
| ±10% | tras 24 h | 87% | 2 | 57.84 $ | -18.44% (-93%/año) | -5.78% (-54%/año) |
| ±20% | al salir | 99% | 1 | 52.69 $ | -15.12% (-88%/año) | -2.50% (-28%/año) |
| ±20% | tras 24 h | 94% | 1 | 30.90 $ | -22.91% (-97%/año) | -2.38% (-27%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
