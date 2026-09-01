# Metrics and Benchmark

| Métrica | Pregunta | Precaución |
|---|---|---|
| Total return | ¿Cuánto cambió el capital en todo el periodo? | Ignora duración si se compara solo |
| CAGR | ¿Qué tasa anual compuesta equivale al cambio? | No describe el camino |
| Max Drawdown | ¿Cuál fue la peor caída desde un pico? | Es histórico, no límite futuro |
| Volatility | ¿Cuánto variaron los retornos? | No distingue toda clase de riesgo |
| Sharpe | ¿Cuánto exceso de retorno hubo por variabilidad? | Es inestable con poca muestra |
| Sortino | ¿Cómo se relaciona retorno con variación negativa? | Depende de convención y muestra |
| Win rate | ¿Qué proporción de trades ganó? | Ignora tamaño de ganancias/pérdidas |
| Profit factor | Ganancias brutas / pérdidas brutas | Puede inflarse con pocos trades |

### Max Drawdown

Una estrategia puede ganar 100% en varios años y haber perdido temporalmente 50%
desde un máximo. Financiera y psicológicamente puede exigir soportar una caída
inaceptable o incumplir límites antes de recuperarse.

### ¿Por qué debería importarme?

Retorno y riesgo responden preguntas diferentes. Menor drawdown tampoco hace una
estrategia automáticamente mejor: podría tener casi ningún retorno, otro periodo
o riesgos no medidos.

### Sharpe

Relaciona exceso de retorno medio y variabilidad bajo `metrics-v1`. Un Sharpe
mayor sugiere mejor retorno ajustado por esa medida de variación; no demuestra
normalidad, liquidez ni seguridad.

### Buy & Hold benchmark

Compra el instrumento al primer open bajo el mismo capital/costes y mantiene.
Pregunta si la complejidad de la estrategia añadió algo frente a exposición
pasiva. No es un ganador automático ni una alternativa sin riesgo.

## Dónde aparece esto en Quant Lab

- BACKTEST muestra estrategia y Buy & Hold lado a lado.
- OOS y cada fold Walk-Forward incluyen contexto benchmark.
- Paper snapshots reutilizan métricas implementadas; valores indefinidos son
  `null`, no cero inventado.
- Las convenciones exactas viven en `docs/metrics.md` del repositorio.

**Prerequisites:** [[Backtesting and Biases|Backtesting-and-Biases]]

[[← Previous|Backtesting-and-Biases]] · [[Next →|Validation-Lifecycle]]
