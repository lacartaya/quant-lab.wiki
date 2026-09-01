# Learning Path

Ruta para aprender desde cero. Completa los ejercicios con tus propias palabras;
no avances porque una pantalla muestre verde.

## Stage 1 — Entender el mercado

**Learning goal:** entender qué recibe Quant Lab como información de mercado.

**Concepts:** acción, ETF, SPY, vela, OHLCV, timeframe, bid/ask, spread,
liquidez. **Read:** [[Financial Markets|Financial-Markets]],
[[Candles and Instruments|Candles-and-Instruments]]. **Inspect:** Market Data,
DatasetSnapshot y velas del Backtest chart.

**¿Qué problema intenta resolver esta etapa?** Evitar interpretar datos sin
saber qué representan ni qué información ocultan.

**Exercise:** explica una vela diaria de SPY sin jerga y di qué no revela sobre
el orden intradía de los precios.

**You are ready to continue when:**

- [ ] explicas Open, High, Low, Close y Volume;
- [ ] distingues `1Day` de `1Min`;
- [ ] sabes que una vela no contiene cada evento del día;
- [ ] sabes que SPY es un ETF, no “el mercado completo”.

## Stage 2 — Entender una estrategia

**Learning goal:** separar idea, reglas, indicador y versión inmutable.

**Concepts:** Hypothesis, Strategy, StrategyVersion, parámetros, MA50/MA200,
indicador y señal. **Read:** [[Strategies and Indicators|Strategies-and-Indicators]].
**Inspect:** Hypothesis y StrategyVersion en Experiment detail.

**¿Qué problema intenta resolver esta etapa?** Evitar confundir una idea verbal
con reglas ejecutables y parámetros reproducibles.

**Exercise:** describe cuándo 50/200 quiere estar LONG y qué ocurre durante las
primeras 199 velas.

**Ready:**

- [ ] distingues Strategy de StrategyVersion;
- [ ] explicas qué mide una media móvil;
- [ ] no llamas “compra” a una señal LONG.

## Stage 3 — Entender cómo se ejecuta una operación

**Learning goal:** seguir señal → orden → fill → posición → trade → P&L.

**Concepts:** next-bar-open, fees, slippage, posición, trade, P&L.
**Read:** [[Signals, Orders and Fills|Signals-Orders-and-Fills]]. **Inspect:**
fill markers y detalle temporal del Backtest chart.

**¿Qué problema intenta resolver esta etapa?** Prevenir look-ahead y precios de
ejecución imposibles.

**Exercise:** señal lunes al cierre $500; apertura martes $515. Explica por qué
el fill no puede ser $500.

**Ready:**

- [ ] distingues signal, order y fill;
- [ ] sabes que una orden puede no ejecutarse;
- [ ] explicas fees y slippage.

## Stage 4 — Entender un Backtest

**Learning goal:** leer simulación, configuración, métricas y benchmark.

**Concepts:** DatasetSnapshot, ExperimentRun, equity curve, Buy & Hold, total
return, CAGR, drawdown, Sharpe. **Read:** [[Backtesting and Biases|Backtesting-and-Biases]],
[[Metrics and Benchmark|Metrics-and-Benchmark]], [[Backtest Chart Walkthrough|Backtest-Chart-Walkthrough]].
**Inspect:** BACKTEST, chart, trades, equity comparison y dataset quality.

**¿Qué problema intenta resolver esta etapa?** Preguntar cómo se habría
comportado una regla fija bajo supuestos históricos explícitos.

**Exercise:** explica si una estrategia con menor retorno que Buy & Hold añadió
algún beneficio de riesgo y qué evidencia necesitarías.

**Ready:**

- [ ] puedes reconstruir los supuestos principales;
- [ ] distingues resultado de estrategia y benchmark;
- [ ] no interpretas `PASSED/COMPLETED` como calidad.

## Stage 5 — Aprender a desconfiar del Backtest

**Learning goal:** identificar sobreajuste, leakage, selección y muestra débil.

**Concepts:** in-sample, OOS, look-ahead, survivorship bias, parameter mining,
pocas operaciones. **Read:** [[Backtesting and Biases|Backtesting-and-Biases]],
[[Common Beginner Mistakes|Common-Beginner-Mistakes]]. **Inspect:** trade count,
rango real y requested, parámetros y fingerprints.

**¿Qué problema intenta resolver esta etapa?** Evitar convertir una coincidencia
histórica en una afirmación sobre el futuro.

**Exercise:** encuentra tres explicaciones alternativas para un Backtest +80%.

**Ready:**

- [ ] puedes explicar por qué dos trades son evidencia débil;
- [ ] preguntas cuándo y cómo se eligieron parámetros;
- [ ] compruebas calidad y cobertura antes del retorno.

## Stage 6 — Validar una estrategia

**Learning goal:** entender qué debilidad busca cada validación.

**Concepts:** OOS, Walk-Forward, Sensitivity, Stress, Monte Carlo, Adversarial,
Gate. **Read:** [[Validation Lifecycle|Validation-Lifecycle]],
[[Practical Scenarios|Practical-Scenarios]]. **Inspect:** validation coverage,
resúmenes, warnings y reglas Gate.

**¿Qué problema intenta resolver esta etapa?** Buscar activamente fragilidad y
exigir reglas explícitas antes de avanzar.

**Exercise:** resuelve los escenarios 2–4 y contrasta tus respuestas.

**Ready:**

- [ ] puedes decir qué pregunta distinta responde cada validación;
- [ ] entiendes cliff frente a stable neighborhood;
- [ ] explicas Gate PASS sin usar “estrategia probada”.

## Stage 7 — Entender Paper

**Learning goal:** distinguir elegibilidad, aprobación, actividad y modos Paper.

**Concepts:** PaperPromotion, replay, internal Paper, broker Paper, forward-only.
**Read:** [[Paper Fundamentals|Paper-Fundamentals]], [[Paper Promotion|Paper-Promotion]],
[[Paper Arena|Paper-Arena]]. **Inspect:** Paper Promotion y Paper Arena.

**¿Qué problema intenta resolver esta etapa?** Observar la estrategia sin
conocer futuras barras y sin arriesgar dinero real.

**Exercise:** dibuja Gate PASS → Paper eligible → explicit approval → session →
participant → start, indicando qué acciones son humanas.

**Ready:**

- [ ] distingues Paper Approved de Paper Active;
- [ ] distingues replay, internal Paper y broker Paper;
- [ ] sabes que aprobar no envía órdenes.

## Stage 8 — Riesgo y operación

**Learning goal:** pensar en límites y fallos además de rentabilidad.

**Concepts:** exposición, drawdown limit, stale data, broker rejection,
idempotency, reconciliation, kill switch. **Read:** [[Risk, Execution and Live Readiness|Risk-Execution-and-Live-Readiness]],
[[Decision Trees|Decision-Trees]]. **Inspect:** errores, latest observation,
orders/fills y estados stopped/revoked.

**¿Qué problema intenta resolver esta etapa?** Detectar cómo datos, software,
red, órdenes o intervención humana pueden fallar.

**Exercise:** redacta stop conditions para datos atrasados, pérdida diaria y
estado desconocido de una orden.

**Ready:**

- [ ] sabes detenerte ante estado incierto;
- [ ] explicas idempotency y reconciliation;
- [ ] distingues revocar admisión de borrar evidencia.

## Stage 9 — Live readiness

**Learning goal:** reconocer la distancia entre Paper y capital real.

**Concepts:** market impact, liquidez real, latencia, fallos de broker, límites,
monitorización, reconciliación y kill switch. **Read:** [[Live-Readiness Knowledge Check|Live-Readiness-Knowledge-Check]].
**Inspect:** no existe una pantalla Live; esa ausencia es deliberada.

**¿Qué problema intenta resolver esta etapa?** Identificar qué puede causar
pérdida real aunque la idea estadística sea razonable.

**Exercise:** completa el knowledge check y explica los errores, no solo la nota.

**Ready to finish this learning path when:**

- [ ] puedes describir controles operativos y responsables humanos;
- [ ] no consideras Paper equivalente a Live;
- [ ] entiendes que este examen no concede autorización;
- [ ] aceptas que Quant Lab actualmente debe permanecer sin Live-money path.

**Prerequisites:** [[Home]], [[What Problem Quant Lab Solves|What-Problem-Quant-Lab-Solves]]

[[← Previous|What-Problem-Quant-Lab-Solves]] · [[Next →|Financial-Markets]]
