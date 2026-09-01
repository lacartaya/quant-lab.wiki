# Backtesting and Biases

Un **Backtest** reproduce reglas fijas sobre barras históricas y simula órdenes,
fills y cartera bajo una configuración explícita.

## ¿Qué problema intenta resolver esta etapa?

“¿La estrategia habría producido este comportamiento históricamente?” Es una
pregunta contrafactual útil, pero no demuestra rendimiento futuro.

## Dónde aparece esto en Quant Lab

- Experiment liga Hypothesis, StrategyVersion y DatasetSnapshot.
- ExperimentRun conserva capital, costes, versiones y evidencia material.
- BACKTEST `PASSED` se muestra como `COMPLETED`: terminó el cálculo, no aprobó la
  estrategia.
- Reproduction verifica checksum y fingerprint sin usar defaults actuales.

## Por qué un Backtest rentable es evidencia débil por sí solo

- **Look-ahead:** usar información que todavía no existía.
- **Overfitting/parameter mining:** elegir reglas porque encajan en esta muestra.
- **Selection bias:** enseñar ganadores y olvidar intentos fallidos.
- **Survivorship bias:** usar solo instrumentos que sobrevivieron.
- **Data leakage:** contaminar periodos supuestamente no vistos.
- **Costs:** fills, fees o slippage demasiado favorables.
- **Small sample:** pocas operaciones no representan variedad suficiente.
- **Regime dependence:** un único periodo pudo ser especialmente favorable.

## ¿Por qué debería importarme?

Un resultado puede ser perfectamente reproducible y aun así ser una coincidencia
histórica. Reproducibilidad evita cambiar la historia; validación intenta medir
cuánto confiar en su interpretación.

**Prerequisites:** [[Signals, Orders and Fills|Signals-Orders-and-Fills]]

[[← Previous|Signals-Orders-and-Fills]] · [[Next →|Metrics-and-Benchmark]]
