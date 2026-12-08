# Prueba en vivo de LP concentrado

**Actualizado:** 08/12/2026 12:40 UTC · **18.0 días de datos** · 50 lecturas · huecos: 192

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,456.89 (-15.8% desde el inicio) · mitad/mitad sin LP: -7.92%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 6 | 219.86 $ | -3.30% (-49%/año) | +2.95% (+80%/año) |
| ±5% | tras 24 h | 70% | 2 | 129.01 $ | -3.92% (-56%/año) | +1.06% (+24%/año) |
| ±10% | al salir | 95% | 3 | 143.77 $ | -6.06% (-72%/año) | +3.79% (+112%/año) |
| ±10% | tras 24 h | 84% | 1 | 113.74 $ | -1.01% (-19%/año) | +2.81% (+75%/año) |
| ±20% | al salir | 99% | 1 | 75.62 $ | -6.01% (-72%/año) | +1.56% (+37%/año) |
| ±20% | tras 24 h | 93% | 1 | 53.32 $ | -8.64% (-84%/año) | +0.88% (+19%/año) |

## BASE ETH 0.05
Precio 1,453.30 (-16.0% desde el inicio) · mitad/mitad sin LP: -8.01%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 211.25 $ | -4.16% (-58%/año) | +1.40% (+32%/año) |
| ±5% | tras 24 h | 67% | 2 | 119.56 $ | -4.86% (-64%/año) | +0.15% (+3%/año) |
| ±10% | al salir | 95% | 3 | 134.70 $ | -6.58% (-75%/año) | +2.80% (+75%/año) |
| ±10% | tras 24 h | 83% | 2 | 74.13 $ | -6.82% (-76%/año) | -1.74% (-30%/año) |
| ±20% | al salir | 99% | 1 | 70.49 $ | -6.38% (-74%/año) | +0.85% (+19%/año) |
| ±20% | tras 24 h | 93% | 1 | 48.64 $ | -9.02% (-85%/año) | +0.15% (+3%/año) |

## ARB ETH 0.05
Precio 1,453.46 (-16.0% desde el inicio) · mitad/mitad sin LP: -8.01%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 7 | 151.43 $ | -9.95% (-88%/año) | -3.97% (-56%/año) |
| ±5% | tras 24 h | 67% | 2 | 88.95 $ | -7.93% (-81%/año) | -2.80% (-44%/año) |
| ±10% | al salir | 95% | 3 | 94.09 $ | -10.69% (-90%/año) | -1.18% (-21%/año) |
| ±10% | tras 24 h | 84% | 1 | 71.56 $ | -5.12% (-66%/año) | -1.66% (-29%/año) |
| ±20% | al salir | 99% | 1 | 50.37 $ | -8.31% (-83%/año) | -1.15% (-21%/año) |
| ±20% | tras 24 h | 93% | 1 | 37.65 $ | -10.18% (-89%/año) | -0.91% (-17%/año) |

## ARB BTC 0.05
Precio 47,723.37 (-22.3% desde el inicio) · mitad/mitad sin LP: -11.15%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 118.07 $ | -18.57% (-98%/año) | -0.45% (-9%/año) |
| ±5% | tras 24 h | 70% | 3 | 63.76 $ | -18.76% (-99%/año) | -6.34% (-73%/año) |
| ±10% | al salir | 96% | 2 | 69.03 $ | -14.81% (-96%/año) | -3.60% (-52%/año) |
| ±10% | tras 24 h | 83% | 2 | 41.55 $ | -18.78% (-99%/año) | -5.87% (-71%/año) |
| ±20% | al salir | 98% | 1 | 42.70 $ | -12.42% (-93%/año) | -2.20% (-36%/año) |
| ±20% | tras 24 h | 90% | 1 | 21.74 $ | -22.61% (-99%/año) | -2.19% (-36%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
