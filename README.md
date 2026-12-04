# Prueba en vivo de LP concentrado

**Actualizado:** 04/12/2026 08:20 UTC · **13.8 días de datos** · 38 lecturas · huecos: 144

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,541.02 (-11.0% desde el inicio) · mitad/mitad sin LP: -5.49%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 91.08 $ | -4.26% (-68%/año) | -0.76% (-18%/año) |
| ±5% | tras 24 h | 72% | 0 | 63.71 $ | -3.64% (-62%/año) | -0.96% (-23%/año) |
| ±10% | al salir | 96% | 1 | 50.74 $ | -4.35% (-69%/año) | -0.92% (-22%/año) |
| ±10% | tras 24 h | 90% | 0 | 44.05 $ | -4.49% (-70%/año) | -1.41% (-31%/año) |
| ±20% | al salir | 100% | 0 | 32.74 $ | -4.21% (-68%/año) | +0.01% (+0%/año) |
| ±20% | tras 24 h | 100% | 0 | 32.74 $ | -4.21% (-68%/año) | +0.01% (+0%/año) |

## BASE ETH 0.05
Precio 1,541.31 (-10.9% desde el inicio) · mitad/mitad sin LP: -5.47%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 86.26 $ | -4.17% (-68%/año) | -1.38% (-31%/año) |
| ±5% | tras 24 h | 72% | 0 | 61.12 $ | -3.76% (-64%/año) | -1.16% (-27%/año) |
| ±10% | al salir | 96% | 1 | 48.23 $ | -4.43% (-70%/año) | -1.31% (-29%/año) |
| ±10% | tras 24 h | 90% | 0 | 42.12 $ | -4.57% (-71%/año) | -1.85% (-39%/año) |
| ±20% | al salir | 100% | 0 | 30.53 $ | -4.26% (-68%/año) | -0.11% (-3%/año) |
| ±20% | tras 24 h | 100% | 0 | 30.53 $ | -4.26% (-68%/año) | -0.11% (-3%/año) |

## ARB ETH 0.05
Precio 1,541.06 (-11.0% desde el inicio) · mitad/mitad sin LP: -5.48%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 78.02 $ | -5.02% (-74%/año) | -2.22% (-45%/año) |
| ±5% | tras 24 h | 72% | 0 | 52.81 $ | -4.61% (-71%/año) | -2.01% (-41%/año) |
| ±10% | al salir | 96% | 1 | 43.85 $ | -4.88% (-73%/año) | -1.76% (-37%/año) |
| ±10% | tras 24 h | 90% | 0 | 37.48 $ | -5.05% (-75%/año) | -2.33% (-46%/año) |
| ±20% | al salir | 100% | 0 | 25.46 $ | -4.79% (-73%/año) | -0.62% (-15%/año) |
| ±20% | tras 24 h | 100% | 0 | 25.46 $ | -4.79% (-73%/año) | -0.62% (-15%/año) |

## ARB BTC 0.05
Precio 50,555.69 (-17.7% desde el inicio) · mitad/mitad sin LP: -8.84%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 56.86 $ | -13.24% (-98%/año) | -1.98% (-41%/año) |
| ±5% | tras 24 h | 83% | 0 | 39.15 $ | -12.77% (-97%/año) | -3.50% (-61%/año) |
| ±10% | al salir | 96% | 1 | 31.13 $ | -11.58% (-96%/año) | -3.30% (-59%/año) |
| ±10% | tras 24 h | 90% | 0 | 24.33 $ | -13.27% (-98%/año) | -3.71% (-63%/año) |
| ±20% | al salir | 97% | 1 | 16.63 $ | -12.16% (-97%/año) | -2.25% (-45%/año) |
| ±20% | tras 24 h | 97% | 0 | 16.63 $ | -12.12% (-97%/año) | -2.20% (-44%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
