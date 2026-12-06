# Prueba en vivo de LP concentrado

**Actualizado:** 06/12/2026 03:35 UTC · **15.6 días de datos** · 44 lecturas · huecos: 168

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,399.41 (-19.2% desde el inicio) · mitad/mitad sin LP: -9.58%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 203.18 $ | -6.17% (-77%/año) | +2.39% (+73%/año) |
| ±5% | tras 24 h | 65% | 2 | 112.44 $ | -6.77% (-81%/año) | +0.50% (+12%/año) |
| ±10% | al salir | 95% | 2 | 135.39 $ | -7.22% (-83%/año) | +3.66% (+131%/año) |
| ±10% | tras 24 h | 83% | 1 | 105.38 $ | -5.20% (-71%/año) | +2.44% (+76%/año) |
| ±20% | al salir | 99% | 1 | 70.85 $ | -8.18% (-86%/año) | +1.39% (+38%/año) |
| ±20% | tras 24 h | 92% | 1 | 48.57 $ | -10.74% (-93%/año) | +0.71% (+18%/año) |

## BASE ETH 0.05
Precio 1,397.00 (-19.3% desde el inicio) · mitad/mitad sin LP: -9.64%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 193.76 $ | -6.02% (-77%/año) | +1.01% (+27%/año) |
| ±5% | tras 24 h | 65% | 2 | 104.35 $ | -7.48% (-84%/año) | -0.29% (-7%/año) |
| ±10% | al salir | 95% | 2 | 125.97 $ | -7.85% (-85%/año) | +2.61% (+82%/año) |
| ±10% | tras 24 h | 81% | 2 | 64.49 $ | -9.23% (-90%/año) | -2.00% (-38%/año) |
| ±20% | al salir | 99% | 1 | 65.39 $ | -8.57% (-88%/año) | +0.69% (+17%/año) |
| ±20% | tras 24 h | 92% | 1 | 43.58 $ | -11.11% (-94%/año) | -0.01% (-0%/año) |

## ARB ETH 0.05
Precio 1,396.15 (-19.3% desde el inicio) · mitad/mitad sin LP: -9.67%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 136.44 $ | -11.59% (-94%/año) | -4.17% (-63%/año) |
| ±5% | tras 24 h | 65% | 2 | 75.78 $ | -10.33% (-92%/año) | -3.07% (-52%/año) |
| ±10% | al salir | 95% | 2 | 86.42 $ | -11.84% (-95%/año) | -1.28% (-26%/año) |
| ±10% | tras 24 h | 83% | 1 | 63.57 $ | -9.32% (-90%/año) | -1.95% (-37%/año) |
| ±20% | al salir | 99% | 1 | 45.78 $ | -10.49% (-92%/año) | -1.25% (-26%/año) |
| ±20% | tras 24 h | 92% | 1 | 33.08 $ | -12.23% (-95%/año) | -1.02% (-21%/año) |

## ARB BTC 0.05
Precio 44,245.07 (-28.0% desde el inicio) · mitad/mitad sin LP: -13.98%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 5 | 105.93 $ | -20.55% (-100%/año) | -1.03% (-22%/año) |
| ±5% | tras 24 h | 74% | 2 | 58.70 $ | -20.85% (-100%/año) | -5.63% (-74%/año) |
| ±10% | al salir | 96% | 2 | 61.89 $ | -17.99% (-99%/año) | -3.57% (-57%/año) |
| ±10% | tras 24 h | 81% | 2 | 34.52 $ | -21.31% (-100%/año) | -5.84% (-75%/año) |
| ±20% | al salir | 97% | 1 | 38.79 $ | -17.52% (-99%/año) | -2.17% (-40%/año) |
| ±20% | tras 24 h | 89% | 1 | 18.14 $ | -24.60% (-100%/año) | -2.17% (-40%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
