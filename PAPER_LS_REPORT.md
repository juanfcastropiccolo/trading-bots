# Momentum Long/Short (perpetuos) — Paper Trading

_Fase 3 de PLAN_FUTUROS.md. Actualizado: 2026-12-21 (tick automático vía GitHub Actions). Pesos con signo (− = short), funding real, costos 0.05% por lado, palanca 1x._

> **Disciplina de decisión:** el pase a real se evalúa contra los criterios
> pre-fijados de VALIDACION_LS.md tras 4-6 semanas de paper — NO contra cuál
> estrategia rindió más en esta muestra corta.

## V4 + voltarget (candidata principal — pasó los criterios ex-ante)

- **Equity:** $93.70 (-6.30% desde los $100 iniciales)
- **Posiciones:** BTC -0.15, ETH -0.17
- **Días corriendo:** 158 (desde 2026-07-17)

| Fecha | Equity | Posiciones |
|-------|--------|------------|
| 2026-12-21 | $93.70 | BTC -0.15, ETH -0.17 |
| 2026-12-20 | $92.72 | BTC -0.15, ETH -0.17 |
| 2026-12-19 | $92.30 | BTC -0.15, ETH -0.17 |
| 2026-12-18 | $93.22 | BTC -0.15, ETH -0.17 |
| 2026-12-17 | $94.38 | BTC -0.15, ETH -0.17 |
| 2026-12-16 | $95.56 | BTC -0.15, ETH -0.17 |
| 2026-12-15 | $95.23 | BTC -0.15, ETH -0.17 |
| 2026-12-14 | $94.73 | BTC -0.15, ETH -0.17 |
| 2026-12-13 | $93.23 | BTC -0.16, ETH -0.17 |
| 2026-12-12 | $93.34 | BTC -0.16, ETH -0.17 |
| 2026-12-11 | $93.66 | BTC -0.16, ETH -0.17 |
| 2026-12-10 | $93.67 | BTC -0.16, ETH -0.17 |
| 2026-12-09 | $92.00 | BTC -0.16, ETH -0.17 |
| 2026-12-08 | $93.90 | BTC -0.16, ETH -0.17 |
| 2026-12-07 | $93.72 | BTC -0.16, ETH -0.17 |
| 2026-12-06 | $94.38 | BTC -0.25, ETH -0.20 |
| 2026-12-05 | $97.77 | BTC -0.25, ETH -0.20 |
| 2026-12-04 | $95.38 | BTC -0.25, ETH -0.20 |
| 2026-12-03 | $90.04 | BTC -0.25, ETH -0.20 |
| 2026-12-02 | $87.44 | BTC -0.25, ETH -0.20 |
| 2026-12-01 | $86.99 | BTC -0.25, ETH -0.20 |
| 2026-11-30 | $86.99 | BTC -0.25, ETH -0.20 |
| 2026-11-29 | $86.94 | BTC -0.25, ETH -0.19 |
| 2026-11-28 | $87.26 | BTC -0.25, ETH -0.19 |
| 2026-11-27 | $86.90 | BTC -0.25, ETH -0.19 |
| 2026-11-26 | $86.40 | BTC -0.25, ETH -0.19 |
| 2026-11-25 | $86.40 | BTC -0.25, ETH -0.19 |
| 2026-11-24 | $86.75 | BTC -0.25, ETH -0.19 |
| 2026-11-23 | $85.94 | BTC -0.25, ETH -0.19 |
| 2026-11-22 | $85.80 | BTC -0.25, ETH -0.21 |

## V4 + ensemble (experimento secundario — falló criterio (c))

- **Equity:** $72.93 (-27.07% desde los $100 iniciales)
- **Posiciones:** BTC -0.25, ETH -0.25
- **Días corriendo:** 158 (desde 2026-07-17)

| Fecha | Equity | Posiciones |
|-------|--------|------------|
| 2026-12-21 | $72.93 | BTC -0.25, ETH -0.25 |
| 2026-12-20 | $71.76 | BTC -0.25, ETH -0.25 |
| 2026-12-19 | $71.26 | BTC -0.25, ETH -0.25 |
| 2026-12-18 | $72.36 | BTC -0.25, ETH -0.25 |
| 2026-12-17 | $73.73 | BTC -0.25, ETH -0.25 |
| 2026-12-16 | $75.13 | BTC -0.25, ETH -0.25 |
| 2026-12-15 | $74.74 | BTC -0.25, ETH -0.25 |
| 2026-12-14 | $74.11 | BTC -0.25, ETH -0.25 |
| 2026-12-13 | $72.36 | BTC -0.25, ETH -0.25 |
| 2026-12-12 | $72.49 | BTC -0.25, ETH -0.25 |
| 2026-12-11 | $72.86 | BTC -0.25, ETH -0.25 |
| 2026-12-10 | $72.87 | BTC -0.25, ETH -0.25 |
| 2026-12-09 | $70.93 | BTC -0.25, ETH -0.25 |
| 2026-12-08 | $73.16 | BTC -0.25, ETH -0.25 |
| 2026-12-07 | $72.95 | BTC -0.25, ETH -0.25 |
| 2026-12-06 | $73.49 | BTC -0.25, ETH -0.25 |
| 2026-12-05 | $76.45 | BTC -0.25, ETH -0.25 |
| 2026-12-04 | $74.35 | BTC -0.25, ETH -0.25 |
| 2026-12-03 | $69.75 | BTC -0.25, ETH -0.25 |
| 2026-12-02 | $67.68 | BTC -0.25, ETH -0.25 |
| 2026-12-01 | $67.29 | BTC -0.25, ETH -0.25 |
| 2026-11-30 | $67.29 | BTC -0.25, ETH -0.25 |
| 2026-11-29 | $67.27 | BTC -0.25, ETH -0.25 |
| 2026-11-28 | $67.53 | BTC -0.25, ETH -0.25 |
| 2026-11-27 | $67.22 | BTC -0.25, ETH -0.25 |
| 2026-11-26 | $66.77 | BTC -0.25, ETH -0.25 |
| 2026-11-25 | $66.77 | BTC -0.25, ETH -0.25 |
| 2026-11-24 | $67.07 | BTC -0.25, ETH -0.25 |
| 2026-11-23 | $66.38 | BTC -0.25, ETH -0.25 |
| 2026-11-22 | $66.25 | BTC -0.25, ETH -0.25 |

## Regla vigente

Gate de régimen: BTC>SMA-200 → top-2 de 10 majors por momentum sobre SMA-100,
long 0.5 c/u; BTC<SMA-200 → short BTC/ETH (−0.25 c/u) solo si bajo SMA-100 y
momentum negativo, resto cash. Rebalanceo semanal (lunes UTC). v4_voltarget
escala cada posición por min(1, 50%/vol anualizada 30d); v4_ensemble usa
momentum promedio 15/30/60/90d en lugar de 30d.
