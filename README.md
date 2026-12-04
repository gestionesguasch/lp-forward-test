# Prueba en vivo de LP concentrado

**Actualizado:** 04/12/2026 17:13 UTC · **14.2 días de datos** · 39 lecturas · huecos: 148

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,549.24 (-10.5% desde el inicio) · mitad/mitad sin LP: -5.26%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 95.68 $ | -3.61% (-61%/año) | -0.31% (-8%/año) |
| ±5% | tras 24 h | 71% | 1 | 63.71 $ | -3.32% (-58%/año) | -1.13% (-25%/año) |
| ±10% | al salir | 96% | 1 | 53.15 $ | -3.88% (-64%/año) | -0.68% (-16%/año) |
| ±10% | tras 24 h | 88% | 1 | 44.05 $ | -4.17% (-66%/año) | -1.58% (-34%/año) |
| ±20% | al salir | 100% | 0 | 34.06 $ | -3.68% (-62%/año) | +0.13% (+4%/año) |
| ±20% | tras 24 h | 100% | 0 | 34.06 $ | -3.68% (-62%/año) | +0.13% (+4%/año) |

## BASE ETH 0.05
Precio 1,553.54 (-10.2% desde el inicio) · mitad/mitad sin LP: -5.12%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 90.73 $ | -3.45% (-59%/año) | -0.97% (-22%/año) |
| ±5% | tras 24 h | 71% | 1 | 61.12 $ | -3.09% (-55%/año) | -1.21% (-27%/año) |
| ±10% | al salir | 96% | 1 | 50.54 $ | -3.87% (-64%/año) | -1.09% (-25%/año) |
| ±10% | tras 24 h | 88% | 1 | 42.12 $ | -3.88% (-64%/año) | -1.90% (-39%/año) |
| ±20% | al salir | 100% | 0 | 31.77 $ | -3.55% (-61%/año) | -0.01% (-0%/año) |
| ±20% | tras 24 h | 100% | 0 | 31.77 $ | -3.55% (-61%/año) | -0.01% (-0%/año) |

## ARB ETH 0.05
Precio 1,553.23 (-10.3% desde el inicio) · mitad/mitad sin LP: -5.13%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 82.89 $ | -4.26% (-67%/año) | -1.77% (-37%/año) |
| ±5% | tras 24 h | 71% | 1 | 52.81 $ | -3.95% (-64%/año) | -2.06% (-41%/año) |
| ±10% | al salir | 96% | 1 | 46.39 $ | -4.30% (-68%/año) | -1.52% (-33%/año) |
| ±10% | tras 24 h | 88% | 1 | 37.48 $ | -4.37% (-68%/año) | -2.38% (-46%/año) |
| ±20% | al salir | 100% | 0 | 26.82 $ | -4.07% (-66%/año) | -0.51% (-12%/año) |
| ±20% | tras 24 h | 100% | 0 | 26.82 $ | -4.07% (-66%/año) | -0.51% (-12%/año) |

## ARB BTC 0.05
Precio 50,827.75 (-17.2% desde el inicio) · mitad/mitad sin LP: -8.62%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 94% | 3 | 61.69 $ | -12.40% (-97%/año) | -1.50% (-32%/año) |
| ±5% | tras 24 h | 81% | 1 | 39.15 $ | -12.36% (-97%/año) | -3.55% (-60%/año) |
| ±10% | al salir | 96% | 1 | 33.72 $ | -11.01% (-95%/año) | -3.04% (-55%/año) |
| ±10% | tras 24 h | 88% | 1 | 24.33 $ | -12.86% (-97%/año) | -3.76% (-63%/año) |
| ±20% | al salir | 97% | 1 | 18.01 $ | -11.79% (-96%/año) | -2.11% (-42%/año) |
| ±20% | tras 24 h | 95% | 0 | 16.63 $ | -11.66% (-96%/año) | -2.19% (-43%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
