# Prueba en vivo de LP concentrado

**Actualizado:** 18/12/2026 02:05 UTC · **27.6 días de datos** · 70 lecturas · huecos: 272

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,448.01 (-16.4% desde el inicio) · mitad/mitad sin LP: -8.18%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 9 | 259.09 $ | -7.28% (-63%/año) | +1.90% (+28%/año) |
| ±5% | tras 24 h | 75% | 2 | 164.68 $ | -0.44% (-6%/año) | -0.03% (-0%/año) |
| ±10% | al salir | 97% | 3 | 168.52 $ | -3.84% (-40%/año) | +3.19% (+51%/año) |
| ±10% | tras 24 h | 83% | 2 | 133.73 $ | -2.23% (-26%/año) | +1.64% (+24%/año) |
| ±20% | al salir | 99% | 1 | 88.43 $ | -4.97% (-49%/año) | +1.26% (+18%/año) |
| ±20% | tras 24 h | 95% | 1 | 66.08 $ | -7.59% (-65%/año) | +0.57% (+8%/año) |

## BASE ETH 0.05
Precio 1,444.50 (-16.5% desde el inicio) · mitad/mitad sin LP: -8.27%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 265.19 $ | -4.11% (-43%/año) | +0.97% (+14%/año) |
| ±5% | tras 24 h | 61% | 4 | 150.02 $ | -6.71% (-60%/año) | -1.31% (-16%/año) |
| ±10% | al salir | 97% | 3 | 164.14 $ | -3.90% (-41%/año) | +2.51% (+39%/año) |
| ±10% | tras 24 h | 89% | 2 | 103.54 $ | -4.06% (-42%/año) | -2.03% (-24%/año) |
| ±20% | al salir | 99% | 1 | 86.03 $ | -5.06% (-50%/año) | +0.77% (+11%/año) |
| ±20% | tras 24 h | 95% | 1 | 64.07 $ | -7.70% (-65%/año) | +0.07% (+1%/año) |

## ARB ETH 0.05
Precio 1,444.35 (-16.5% desde el inicio) · mitad/mitad sin LP: -8.27%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 9 | 210.05 $ | -9.17% (-72%/año) | -3.59% (-38%/año) |
| ±5% | tras 24 h | 61% | 4 | 111.33 $ | -10.41% (-77%/año) | -4.94% (-49%/año) |
| ±10% | al salir | 97% | 3 | 125.59 $ | -7.80% (-66%/año) | -1.12% (-14%/año) |
| ±10% | tras 24 h | 83% | 2 | 89.95 $ | -6.44% (-59%/año) | -2.84% (-32%/año) |
| ±20% | al salir | 99% | 1 | 67.57 $ | -6.84% (-61%/año) | -1.04% (-13%/año) |
| ±20% | tras 24 h | 95% | 1 | 54.75 $ | -8.69% (-70%/año) | -0.82% (-10%/año) |

## ARB BTC 0.05
Precio 45,095.61 (-26.6% desde el inicio) · mitad/mitad sin LP: -13.29%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 9 | 144.80 $ | -23.30% (-97%/año) | -1.48% (-18%/año) |
| ±5% | tras 24 h | 73% | 3 | 88.00 $ | -19.00% (-94%/año) | -7.03% (-62%/año) |
| ±10% | al salir | 95% | 4 | 84.86 $ | -20.08% (-95%/año) | -4.29% (-44%/año) |
| ±10% | tras 24 h | 87% | 2 | 57.52 $ | -18.34% (-93%/año) | -5.81% (-55%/año) |
| ±20% | al salir | 99% | 1 | 52.51 $ | -14.87% (-88%/año) | -2.52% (-29%/año) |
| ±20% | tras 24 h | 94% | 1 | 30.74 $ | -22.82% (-97%/año) | -2.40% (-27%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
