# Prueba en vivo de LP concentrado

**Actualizado:** 01/12/2026 12:16 UTC · **11.0 días de datos** · 35 lecturas · huecos: 132

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,712.27 (-1.1% desde el inicio) · mitad/mitad sin LP: -0.55%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 58.50 $ | +0.93% (+36%/año) | -1.22% (-33%/año) |
| ±5% | tras 24 h | 77% | 0 | 43.38 $ | +3.56% (+219%/año) | -1.72% (-44%/año) |
| ±10% | al salir | 100% | 0 | 33.46 $ | +2.60% (+134%/año) | -0.64% (-19%/año) |
| ±10% | tras 24 h | 100% | 0 | 33.46 $ | +2.60% (+134%/año) | -0.64% (-19%/año) |
| ±20% | al salir | 100% | 0 | 18.48 $ | +1.12% (+45%/año) | -0.31% (-10%/año) |
| ±20% | tras 24 h | 100% | 0 | 18.48 $ | +1.12% (+45%/año) | -0.31% (-10%/año) |

## BASE ETH 0.05
Precio 1,711.14 (-1.1% desde el inicio) · mitad/mitad sin LP: -0.56%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 54.59 $ | +0.70% (+26%/año) | -1.65% (-42%/año) |
| ±5% | tras 24 h | 77% | 0 | 40.90 $ | +3.42% (+205%/año) | -2.05% (-50%/año) |
| ±10% | al salir | 100% | 0 | 31.57 $ | +2.52% (+128%/año) | -1.08% (-30%/año) |
| ±10% | tras 24 h | 100% | 0 | 31.57 $ | +2.52% (+128%/año) | -1.08% (-30%/año) |
| ±20% | al salir | 100% | 0 | 16.92 $ | +1.07% (+42%/año) | -0.37% (-11%/año) |
| ±20% | tras 24 h | 100% | 0 | 16.92 $ | +1.07% (+42%/año) | -0.37% (-11%/año) |

## ARB ETH 0.05
Precio 1,711.14 (-1.1% desde el inicio) · mitad/mitad sin LP: -0.57%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 55.49 $ | +0.77% (+29%/año) | -1.59% (-41%/año) |
| ±5% | tras 24 h | 77% | 0 | 42.34 $ | +3.55% (+219%/año) | -1.93% (-48%/año) |
| ±10% | al salir | 100% | 0 | 32.02 $ | +2.56% (+131%/año) | -1.05% (-30%/año) |
| ±10% | tras 24 h | 100% | 0 | 32.02 $ | +2.56% (+131%/año) | -1.05% (-30%/año) |
| ±20% | al salir | 100% | 0 | 17.16 $ | +1.09% (+43%/año) | -0.35% (-11%/año) |
| ±20% | tras 24 h | 100% | 0 | 17.16 $ | +1.09% (+43%/año) | -0.35% (-11%/año) |

## ARB BTC 0.05
Precio 61,235.71 (-0.3% desde el inicio) · mitad/mitad sin LP: -0.15%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 35.73 $ | +0.50% (+18%/año) | -1.68% (-43%/año) |
| ±5% | tras 24 h | 91% | 0 | 30.68 $ | +2.87% (+156%/año) | -1.74% (-44%/año) |
| ±10% | al salir | 100% | 0 | 19.88 $ | +1.79% (+80%/año) | -0.72% (-21%/año) |
| ±10% | tras 24 h | 100% | 0 | 19.88 $ | +1.79% (+80%/año) | -0.72% (-21%/año) |
| ±20% | al salir | 100% | 0 | 10.63 $ | +0.87% (+33%/año) | -0.26% (-8%/año) |
| ±20% | tras 24 h | 100% | 0 | 10.63 $ | +0.87% (+33%/año) | -0.26% (-8%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
