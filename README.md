# Prueba en vivo de LP concentrado

**Actualizado:** 19/12/2026 14:02 UTC · **29.1 días de datos** · 77 lecturas · huecos: 300

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,562.71 (-9.7% desde el inicio) · mitad/mitad sin LP: -4.87%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 92% | 10 | 268.13 $ | -4.15% (-41%/año) | +1.50% (+21%/año) |
| ±5% | tras 24 h | 73% | 2 | 168.75 $ | +0.14% (+2%/año) | -0.13% (-2%/año) |
| ±10% | al salir | 97% | 3 | 173.88 $ | -1.27% (-15%/año) | +3.08% (+46%/año) |
| ±10% | tras 24 h | 82% | 2 | 137.05 $ | -1.39% (-16%/año) | +1.58% (+22%/año) |
| ±20% | al salir | 100% | 1 | 91.21 $ | -2.37% (-26%/año) | +1.21% (+16%/año) |
| ±20% | tras 24 h | 96% | 1 | 68.85 $ | -5.12% (-48%/año) | +0.52% (+7%/año) |

## BASE ETH 0.05
Precio 1,565.84 (-9.5% desde el inicio) · mitad/mitad sin LP: -4.76%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 277.26 $ | -0.10% (-1%/año) | +0.95% (+13%/año) |
| ±5% | tras 24 h | 59% | 4 | 151.41 $ | -6.57% (-57%/año) | -1.31% (-15%/año) |
| ±10% | al salir | 97% | 3 | 170.40 $ | -1.16% (-14%/año) | +2.55% (+37%/año) |
| ±10% | tras 24 h | 88% | 2 | 108.10 $ | -2.64% (-29%/año) | -2.07% (-23%/año) |
| ±20% | al salir | 100% | 1 | 89.34 $ | -2.28% (-25%/año) | +0.80% (+11%/año) |
| ±20% | tras 24 h | 96% | 1 | 67.36 $ | -5.12% (-48%/año) | +0.10% (+1%/año) |

## ARB ETH 0.05
Precio 1,565.77 (-9.5% desde el inicio) · mitad/mitad sin LP: -4.77%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 93% | 10 | 218.59 $ | -5.67% (-52%/año) | -3.90% (-39%/año) |
| ±5% | tras 24 h | 59% | 4 | 112.59 $ | -10.28% (-74%/año) | -4.95% (-47%/año) |
| ±10% | al salir | 97% | 3 | 130.10 $ | -5.33% (-50%/año) | -1.23% (-14%/año) |
| ±10% | tras 24 h | 82% | 2 | 92.57 $ | -5.66% (-52%/año) | -2.91% (-31%/año) |
| ±20% | al salir | 100% | 1 | 70.03 $ | -4.12% (-41%/año) | -1.05% (-12%/año) |
| ±20% | tras 24 h | 96% | 1 | 57.20 $ | -6.23% (-55%/año) | -0.87% (-10%/año) |

## ARB BTC 0.05
Precio 47,324.60 (-22.9% desde el inicio) · mitad/mitad sin LP: -11.47%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 91% | 10 | 148.92 $ | -22.38% (-96%/año) | -1.54% (-18%/año) |
| ±5% | tras 24 h | 75% | 3 | 92.70 $ | -16.10% (-89%/año) | -7.09% (-60%/año) |
| ±10% | al salir | 95% | 4 | 87.30 $ | -18.44% (-92%/año) | -4.32% (-43%/año) |
| ±10% | tras 24 h | 88% | 2 | 59.98 $ | -17.02% (-90%/año) | -5.83% (-53%/año) |
| ±20% | al salir | 99% | 1 | 53.88 $ | -11.78% (-79%/año) | -2.49% (-27%/año) |
| ±20% | tras 24 h | 94% | 1 | 31.99 $ | -21.71% (-95%/año) | -2.39% (-26%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
