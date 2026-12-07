# Prueba en vivo de LP concentrado

**Actualizado:** 07/12/2026 02:25 UTC · **16.6 días de datos** · 47 lecturas · huecos: 180

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,457.64 (-15.8% desde el inicio) · mitad/mitad sin LP: -7.90%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 211.50 $ | -4.13% (-60%/año) | +2.77% (+82%/año) |
| ±5% | tras 24 h | 67% | 2 | 120.70 $ | -4.74% (-66%/año) | +0.88% (+21%/año) |
| ±10% | al salir | 94% | 3 | 139.15 $ | -6.50% (-77%/año) | +3.70% (+122%/año) |
| ±10% | tras 24 h | 83% | 1 | 109.13 $ | -1.43% (-27%/año) | +2.68% (+79%/año) |
| ±20% | al salir | 99% | 1 | 73.23 $ | -6.23% (-76%/año) | +1.50% (+39%/año) |
| ±20% | tras 24 h | 92% | 1 | 50.94 $ | -8.86% (-87%/año) | +0.82% (+20%/año) |

## BASE ETH 0.05
Precio 1,454.70 (-15.9% desde el inicio) · mitad/mitad sin LP: -7.97%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 203.52 $ | -3.92% (-59%/año) | +1.48% (+38%/año) |
| ±5% | tras 24 h | 67% | 2 | 113.96 $ | -5.41% (-71%/año) | +0.17% (+4%/año) |
| ±10% | al salir | 94% | 3 | 129.92 $ | -7.01% (-80%/año) | +2.76% (+82%/año) |
| ±10% | tras 24 h | 82% | 2 | 69.35 $ | -7.27% (-81%/año) | -1.76% (-32%/año) |
| ±20% | al salir | 99% | 1 | 67.97 $ | -6.59% (-78%/año) | +0.82% (+20%/año) |
| ±20% | tras 24 h | 92% | 1 | 46.13 $ | -9.24% (-88%/año) | +0.12% (+3%/año) |

## ARB ETH 0.05
Precio 1,454.76 (-15.9% desde el inicio) · mitad/mitad sin LP: -7.97%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 144.37 $ | -9.71% (-89%/año) | -3.87% (-58%/año) |
| ±5% | tras 24 h | 67% | 2 | 83.83 $ | -8.43% (-86%/año) | -2.76% (-46%/año) |
| ±10% | al salir | 94% | 3 | 89.75 $ | -11.09% (-92%/año) | -1.19% (-23%/año) |
| ±10% | tras 24 h | 83% | 1 | 67.03 $ | -5.51% (-71%/año) | -1.71% (-32%/año) |
| ±20% | al salir | 99% | 1 | 48.01 $ | -8.51% (-86%/año) | -1.17% (-23%/año) |
| ±20% | tras 24 h | 92% | 1 | 35.29 $ | -10.38% (-91%/año) | -0.94% (-19%/año) |

## ARB BTC 0.05
Precio 46,864.98 (-23.7% desde el inicio) · mitad/mitad sin LP: -11.85%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 6 | 111.31 $ | -19.72% (-99%/año) | -0.73% (-15%/año) |
| ±5% | tras 24 h | 74% | 2 | 62.39 $ | -19.49% (-99%/año) | -6.26% (-76%/año) |
| ±10% | al salir | 96% | 2 | 65.38 $ | -15.56% (-98%/año) | -3.75% (-57%/año) |
| ±10% | tras 24 h | 82% | 2 | 37.95 $ | -19.36% (-99%/año) | -6.02% (-74%/año) |
| ±20% | al salir | 98% | 1 | 40.70 $ | -13.66% (-96%/año) | -2.26% (-40%/año) |
| ±20% | tras 24 h | 90% | 1 | 19.90 $ | -23.08% (-100%/año) | -2.27% (-40%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
