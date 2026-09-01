# Glossary by Required Level

## LEVEL 1 — Must understand before using Backtest

| Term | Meaning |
|---|---|
| Stock | Participación negociable en una empresa. |
| ETF / SPY | Fondo negociado; SPY sigue al S&P 500. |
| Candle / OHLCV | Resumen Open, High, Low, Close, Volume de un timeframe. |
| Timeframe | Duración de cada barra, por ejemplo 1Day o 1Min. |
| Indicator / MA | Transformación de datos; MA es media móvil de closes. |
| Signal | Estado deseado conocido tras una vela. |
| Order | Instrucción para intentar negociar. |
| Fill | Ejecución efectiva de una orden. |
| Position | Exposición aún abierta. |
| Trade | Entrada y salida vinculadas. |
| P&L | Ganancia/pérdida, realizada o no realizada. |
| DatasetSnapshot | Datos inmutables con checksum y lineage. |
| Backtest | Simulación histórica bajo supuestos explícitos. |

## LEVEL 2 — Must understand before interpreting validation

| Term | Meaning |
|---|---|
| Buy & Hold | Benchmark pasivo comparable. |
| Max Drawdown | Peor caída desde un pico histórico. |
| Sharpe | Exceso de retorno por variabilidad bajo una convención. |
| OOS | Periodo cronológico reservado del desarrollo. |
| Walk-Forward | Folds futuros repetidos para estabilidad temporal. |
| Sensitivity | Comportamiento en parámetros vecinos. |
| Stress | Escenarios de supuestos adversos. |
| Monte Carlo/bootstrap | Remuestreo empírico de trades observados. |
| Adversarial warning | Fragilidad determinista con evidencia fuente. |
| Gate | Evaluación de policy/version y evidence IDs exactos. |

## LEVEL 3 — Must understand before Paper

| Term | Meaning |
|---|---|
| Spread | Diferencia bid/ask. |
| Liquidity | Facilidad de negociar sin impacto grande. |
| Slippage | Diferencia entre referencia y fill. |
| Paper eligible | Gate/lineage permite consideración. |
| Paper Approved | Human PaperPromotion persistida. |
| Paper Active | Session/participant realmente running/active. |
| Replay | Barras históricas emitidas una por una. |
| Internal Paper | Quant Lab simula fills; no broker order. |
| Broker Paper | Broker externo simula account/orders/fills. |

## LEVEL 4 — Must understand before Live

| Term | Meaning |
|---|---|
| Reconciliation | Comparar estado local y broker autoritativo. |
| Idempotency | Repetir intención no duplica efecto. |
| Partial fill | Solo parte de la cantidad se ejecutó. |
| Market impact | Tu orden cambia el precio disponible. |
| Risk limit | Restricción explícita de exposición/pérdida/operación. |
| Kill switch | Control probado que impide nuevas órdenes. |
| Live readiness | Revisión humana/técnica futura; no un estado actual. |

Los niveles son prerequisitos de estudio, no permisos automáticos.
