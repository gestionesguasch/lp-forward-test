# Prueba en vivo de LP concentrado

**Actualizado:** 30/11/2026 10:29 UTC · **9.9 días de datos** · 33 lecturas · huecos: 124

Cada ~5 min GitHub lee de la blockchain las comisiones reales de 4 pools de Uniswap v3 y simula posiciones virtuales de 1000 $ (no se mueve dinero). **SIN cobertura** = solo el LP. **CON cobertura** = LP + corto en Hyperliquid del mismo tamaño (quita la direccion del precio, incluye funding real; haría falta ~30 % extra de margen).

Lo que buscamos: **CON cobertura positivo y estable durante 2-3 semanas.** El anualizado solo aparece a partir de 1 día y con pocos dias exagera: fíjate tambien en el %.

## BASE ETH 0.30
Precio 1,658.17 (-4.2% desde el inicio) · mitad/mitad sin LP: -2.11%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 52.94 $ | -1.27% (-37%/año) | -1.43% (-41%/año) |
| ±5% | tras 24 h | 75% | 0 | 37.69 $ | +0.58% (+24%/año) | -1.85% (-50%/año) |
| ±10% | al salir | 100% | 0 | 30.49 $ | +0.30% (+12%/año) | -0.80% (-26%/año) |
| ±10% | tras 24 h | 100% | 0 | 30.49 $ | +0.30% (+12%/año) | -0.80% (-26%/año) |
| ±20% | al salir | 100% | 0 | 16.84 $ | -0.85% (-27%/año) | -0.41% (-14%/año) |
| ±20% | tras 24 h | 100% | 0 | 16.84 $ | -0.85% (-27%/año) | -0.41% (-14%/año) |

## BASE ETH 0.05
Precio 1,660.97 (-4.0% desde el inicio) · mitad/mitad sin LP: -2.01%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 50.07 $ | -1.09% (-33%/año) | -1.74% (-48%/año) |
| ±5% | tras 24 h | 75% | 0 | 36.30 $ | +0.72% (+30%/año) | -2.16% (-55%/año) |
| ±10% | al salir | 100% | 0 | 29.18 $ | +0.43% (+17%/año) | -1.06% (-32%/año) |
| ±10% | tras 24 h | 100% | 0 | 29.18 $ | +0.43% (+17%/año) | -1.06% (-32%/año) |
| ±20% | al salir | 100% | 0 | 15.64 $ | -0.72% (-23%/año) | -0.44% (-15%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.64 $ | -0.72% (-23%/año) | -0.44% (-15%/año) |

## ARB ETH 0.05
Precio 1,660.96 (-4.0% desde el inicio) · mitad/mitad sin LP: -2.02%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 50.94 $ | -1.02% (-32%/año) | -1.68% (-46%/año) |
| ±5% | tras 24 h | 75% | 0 | 37.70 $ | +0.85% (+37%/año) | -2.03% (-53%/año) |
| ±10% | al salir | 100% | 0 | 29.60 $ | +0.46% (+19%/año) | -1.03% (-32%/año) |
| ±10% | tras 24 h | 100% | 0 | 29.60 $ | +0.46% (+19%/año) | -1.03% (-32%/año) |
| ±20% | al salir | 100% | 0 | 15.86 $ | -0.71% (-23%/año) | -0.42% (-14%/año) |
| ±20% | tras 24 h | 100% | 0 | 15.86 $ | -0.71% (-23%/año) | -0.42% (-14%/año) |

## ARB BTC 0.05
Precio 59,671.49 (-2.8% desde el inicio) · mitad/mitad sin LP: -1.42%

| Rango | Reajuste | En rango | Reajustes | Comisiones | SIN cobertura | CON cobertura |
|---|---|---|---|---|---|---|
| ±5% | al salir | 97% | 2 | 32.59 $ | -1.65% (-46%/año) | -1.66% (-46%/año) |
| ±5% | tras 24 h | 90% | 0 | 27.52 $ | +0.87% (+38%/año) | -1.73% (-47%/año) |
| ±10% | al salir | 100% | 0 | 18.23 $ | +0.14% (+5%/año) | -0.73% (-23%/año) |
| ±10% | tras 24 h | 100% | 0 | 18.23 $ | +0.14% (+5%/año) | -0.73% (-23%/año) |
| ±20% | al salir | 100% | 0 | 9.75 $ | -0.61% (-20%/año) | -0.26% (-9%/año) |
| ±20% | tras 24 h | 100% | 0 | 9.75 $ | -0.61% (-20%/año) | -0.26% (-9%/año) |

---
Datos: `lp_forward_data/` (samples.csv cada lectura, snapshots.csv cada hora, state.json). Código: `lp_forward_test.py`. Se ejecuta solo con GitHub Actions (`.github/workflows/lp.yml`).
