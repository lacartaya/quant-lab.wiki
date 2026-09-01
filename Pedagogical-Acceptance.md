# Pedagogical Acceptance

Revisión manual del recorrido después de crear la Wiki.

## Persona A — Software engineer, zero finance knowledge

**Start:** Home → Learning Path Stage 1. **Needs:** Financial Markets → Candles →
Strategies → Signals/Orders/Fills antes de Backtesting. No encuentra Sharpe/OOS
hasta que candle, indicator, signal, fill, position y trade ya están definidos.
Los ejercicios obligan a explicar una vela y el next-open antes de métricas. Los
misconceptions corrigen la tendencia a tratar un cálculo reproducible como una
predicción. **Result:** ruta comprensible y sin prerequisitos financieros ocultos.

## Persona B — Retail trader, markets but not quantitative research

**Start:** Home indica entrar en Learning Path Stage 4. **Needs:** Backtesting,
Metrics/Benchmark, Biases, Validation Lifecycle, scenarios y case study. Ya no se
le obliga a repetir market basics, pero OOS, folds, cliffs, bootstrap y Gate se
definen antes del operator workflow. **Improvement from review:** Home ahora
señala explícitamente este punto medio, evitando que “entiendo trading” se
interprete como “entiendo evidencia cuantitativa”.

## Persona C — Quant Lab operator preparing for Paper

**Start:** Home operator path → Operator Workflows → How to Read Experiment →
Decision Trees → Paper pages. Prerequisites, expected outputs, interpretation,
stop conditions and next steps accompany every workflow. Paper eligible,
approved and active are separated repeatedly; LIVE targets and automatic starts
are explicitly rejected. **Result:** puede ejecutar el lifecycle sin confundir
Gate, promotion, session o broker modes.

## Dangerous misconception audit

- Profit/win rate do not establish quality.
- BACKTEST completion is not Gate PASS.
- Gate PASS is not Paper approval or investment recommendation.
- Paper approval is not activity and never routes an order.
- Order is not fill; visible price is not guaranteed execution.
- Monte Carlo is empirical resampling, not prediction.
- AI cannot override deterministic evidence or human responsibility.
- Paper is not Live and the Wiki contains no activation branch.

## Final 25-question coverage

| Questions | Primary pages |
|---|---|
| 1 | What Problem Quant Lab Solves, Home |
| 2–3 | Financial Markets, Candles and Instruments |
| 4–6 | Strategies and Indicators, Signals Orders and Fills |
| 7–9 | Backtesting and Biases, Metrics and Benchmark |
| 10–11 | Metrics and Benchmark |
| 12–18 | Validation Lifecycle |
| 19–20 | SPY 50/200 Case Study |
| 21–23 | Paper Fundamentals, Paper Promotion, Paper Arena |
| 24–25 | Risk Execution and Live Readiness, FAQ |

Link validation found no unresolved Wiki links. The curriculum contains 19
Mermaid diagrams, including both domain flows, eleven operator workflows and
four decision trees.
