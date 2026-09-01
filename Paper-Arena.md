# Paper Arena

Una PaperSession define feed, instrumento, timeframe, snapshot/warm-up,
evaluation start y estado. PaperParticipants comparten observaciones pero tienen
capital, configuración, posición y evidencia independientes.

## ¿Qué problema intenta resolver esta etapa?

¿Cómo se comporta cada StrategyVersion cuando solo recibe observaciones emitidas
hasta ahora y usa fills simulados trazables?

Cada bar único genera snapshots acumulativos de signals, orders, fills, trades,
equity y metrics. Duplicados idénticos son idempotentes; contenido conflictivo o
orden temporal inválido falla. Pause no liquida; Stop conserva evidencia.

## Dónde aparece esto en Quant Lab

- Session: mode/status/started/latest observation.
- Participant: StrategyVersion, Promotion, source Gate, engine, capital, equity,
  drawdown, trade count and latest signal/fill.
- Process-next para replay; poll-alpaca-iex para forward interno.

## ¿Por qué debería importarme?

Una sesión activa demuestra operación del pipeline, no madurez estadística. Un
bar, un día o pocos trades no bastan. Compara evidencia multidimensional sin
declarar ganador.

**Prerequisites:** [[Paper Promotion|Paper-Promotion]]

[[← Previous|Paper-Promotion]] · [[Next →|Risk-Execution-and-Live-Readiness]]
