# Prueba en vivo de LP concentrado

**Actualizado:** 08/12/2026 23:47 UTC · **18.5 días de datos** · 51 lecturas · huecos: 196

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,433.68 (-17.2% desde el inicio) · mitad/mitad sin LP: -8.59%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 6 | 221.93 $ | -3.40% (-50%/año) | +3.04% (+80%/año) |
| ±5% | tras 24 h | 70% | 2 | 131.07 $ | -4.02% (-56%/año) | +1.15% (+25%/año) |
| ±10% | al salir | 95% | 3 | 144.92 $ | -6.67% (-74%/año) | +3.84% (+111%/año) |
| ±10% | tras 24 h | 84% | 1 | 114.89 $ | -2.15% (-35%/año) | +2.86% (+75%/año) |
| ±20% | al salir | 99% | 1 | 76.22 $ | -6.59% (-74%/año) | +1.59% (+37%/año) |
| ±20% | tras 24 h | 93% | 1 | 53.92 $ | -9.19% (-85%/año) | +0.90% (+19%/año) |

## BASE ETH 0.05
Precio 1,431.35 (-17.3% desde el inicio) · mitad/mitad sin LP: -8.65%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 213.88 $ | -4.98% (-64%/año) | +1.55% (+35%/año) |
| ±5% | tras 24 h | 68% | 2 | 122.19 $ | -4.85% (-63%/año) | +0.30% (+6%/año) |
| ±10% | al salir | 95% | 3 | 136.03 $ | -7.14% (-77%/año) | +2.87% (+75%/año) |
| ±10% | tras 24 h | 84% | 2 | 75.46 $ | -7.16% (-77%/año) | -1.66% (-28%/año) |
| ±20% | al salir | 99% | 1 | 71.19 $ | -6.91% (-76%/año) | +0.89% (+19%/año) |
| ±20% | tras 24 h | 93% | 1 | 49.34 $ | -9.52% (-86%/año) | +0.19% (+4%/año) |

## ARB ETH 0.05
Precio 1,431.36 (-17.3% desde el inicio) · mitad/mitad sin LP: -8.65%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 153.80 $ | -10.75% (-89%/año) | -3.84% (-54%/año) |
| ±5% | tras 24 h | 68% | 2 | 91.38 $ | -7.93% (-80%/año) | -2.67% (-41%/año) |
| ±10% | al salir | 95% | 3 | 95.31 $ | -11.24% (-91%/año) | -1.11% (-20%/año) |
| ±10% | tras 24 h | 84% | 1 | 72.84 $ | -6.22% (-72%/año) | -1.58% (-27%/año) |
| ±20% | al salir | 99% | 1 | 51.04 $ | -8.86% (-84%/año) | -1.11% (-20%/año) |
| ±20% | tras 24 h | 93% | 1 | 38.31 $ | -10.68% (-89%/año) | -0.87% (-16%/año) |

## ARB BTC 0.05
Precio 47,378.55 (-22.9% desde el inicio) · mitad/mitad sin LP: -11.43%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 6 | 120.07 $ | -18.53% (-98%/año) | -0.27% (-5%/año) |
| ±5% | tras 24 h | 71% | 3 | 65.80 $ | -18.75% (-98%/año) | -6.15% (-71%/año) |
| ±10% | al salir | 96% | 2 | 70.11 $ | -14.84% (-96%/año) | -3.50% (-51%/año) |
| ±10% | tras 24 h | 84% | 2 | 42.61 $ | -18.74% (-98%/año) | -5.77% (-69%/año) |
| ±20% | al salir | 98% | 1 | 43.30 $ | -12.77% (-93%/año) | -2.14% (-35%/año) |
| ±20% | tras 24 h | 91% | 1 | 22.28 $ | -22.66% (-99%/año) | -2.14% (-35%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
