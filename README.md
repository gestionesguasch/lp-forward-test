# Prueba en vivo de LP concentrado

**Actualizado:** 13/12/2026 18:00 UTC · **23.2 días de datos** · 59 lecturas · huecos: 228

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,473.57 (-14.9% desde el inicio) · mitad/mitad sin LP: -7.44%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 7 | 239.58 $ | -2.78% (-36%/año) | +3.19% (+64%/año) |
| ±5% | tras 24 h | 74% | 2 | 146.97 $ | -2.04% (-28%/año) | +1.60% (+28%/año) |
| ±10% | al salir | 96% | 3 | 156.28 $ | -4.36% (-50%/año) | +4.03% (+86%/año) |
| ±10% | tras 24 h | 88% | 1 | 126.21 $ | +1.07% (+18%/año) | +3.05% (+60%/año) |
| ±20% | al salir | 99% | 1 | 82.10 $ | -4.95% (-55%/año) | +1.69% (+30%/año) |
| ±20% | tras 24 h | 94% | 1 | 59.77 $ | -7.60% (-71%/año) | +1.00% (+17%/año) |

## BASE ETH 0.05
Precio 1,477.21 (-14.6% desde el inicio) · mitad/mitad sin LP: -7.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 7 | 237.81 $ | -0.57% (-9%/año) | +1.98% (+36%/año) |
| ±5% | tras 24 h | 65% | 2 | 135.77 $ | -3.20% (-40%/año) | +0.61% (+10%/año) |
| ±10% | al salir | 96% | 3 | 148.15 $ | -4.60% (-52%/año) | +3.09% (+61%/año) |
| ±10% | tras 24 h | 87% | 2 | 87.57 $ | -5.09% (-56%/año) | -1.45% (-20%/año) |
| ±20% | al salir | 99% | 1 | 77.59 $ | -5.07% (-56%/año) | +1.00% (+17%/año) |
| ±20% | tras 24 h | 94% | 1 | 55.69 $ | -7.76% (-72%/año) | +0.30% (+5%/año) |

## ARB ETH 0.05
Precio 1,477.29 (-14.6% desde el inicio) · mitad/mitad sin LP: -7.32%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 7 | 172.96 $ | -6.93% (-68%/año) | -3.77% (-45%/año) |
| ±5% | tras 24 h | 65% | 2 | 102.29 $ | -6.55% (-66%/año) | -2.59% (-34%/año) |
| ±10% | al salir | 96% | 3 | 105.20 $ | -8.98% (-77%/año) | -1.07% (-16%/año) |
| ±10% | tras 24 h | 88% | 1 | 83.15 $ | -2.77% (-36%/año) | -1.55% (-22%/año) |
| ±20% | al salir | 99% | 1 | 56.44 $ | -7.11% (-69%/año) | -1.09% (-16%/año) |
| ±20% | tras 24 h | 94% | 1 | 43.68 $ | -9.03% (-77%/año) | -0.86% (-13%/año) |

## ARB BTC 0.05
Precio 47,952.18 (-21.9% desde el inicio) · mitad/mitad sin LP: -10.96%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 8 | 131.51 $ | -21.04% (-98%/año) | -0.84% (-12%/año) |
| ±5% | tras 24 h | 74% | 3 | 78.42 $ | -17.18% (-95%/año) | -6.28% (-64%/año) |
| ±10% | al salir | 96% | 3 | 77.26 $ | -16.23% (-94%/año) | -3.90% (-46%/año) |
| ±10% | tras 24 h | 85% | 2 | 49.19 $ | -17.98% (-96%/año) | -5.65% (-60%/año) |
| ±20% | al salir | 98% | 1 | 47.87 $ | -11.64% (-86%/año) | -2.35% (-31%/año) |
| ±20% | tras 24 h | 93% | 1 | 26.48 $ | -22.07% (-98%/año) | -2.30% (-31%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
