# Validation Lifecycle

Validar no significa buscar una cifra verde: significa hacer preguntas distintas
que puedan revelar fragilidad.

## BACKTEST — ¿Qué problema intenta resolver esta etapa?

¿Qué comportamiento habría producido históricamente la versión fija? No prueba
el futuro. **Dónde:** BACKTEST metrics, trades, chart y benchmark.

## OUT OF SAMPLE — ¿Qué problema intenta resolver esta etapa?

¿Solo parece funcionar porque la desarrollamos usando esos mismos datos? OOS
reserva un periodo cronológicamente posterior que no debe influir en el diseño.
**Dónde:** OOS ValidationRun, rango training/test y métricas.

## WALK-FORWARD — ¿Qué problema intenta resolver esta etapa?

¿Funciona en distintos momentos o solo durante un periodo favorable? Evalúa una
StrategyVersion fija en folds futuros no solapados, con capital reiniciado.
**Dónde:** folds, profitable-fold ratio, medianas, dispersión y benchmark ratio.

## PARAMETER SENSITIVITY — ¿Qué problema intenta resolver esta etapa?

¿Hay una idea robusta o solo funciona exactamente 50/200? Un **stable
neighborhood** mantiene comportamiento razonable cerca del baseline; un **cliff**
cae bruscamente en 49/199 o 51/201. Los candidatos no sustituyen la versión.
**Dónde:** surface, baseline neighbors, profitable ratio y Sharpe dispersion.

## STRESS — ¿Qué problema intenta resolver esta etapa?

¿Deja de funcionar con fees, slippage, retrasos o supuestos peores? Sobrevivir
solo indica robustez bajo escenarios configurados. **Dónde:** escenarios,
effective configuration, worst return/drawdown y no-effect markers.

## MONTE CARLO — ¿Qué problema intenta resolver esta etapa?

¿Cuánto depende el resultado del orden y suerte de las operaciones observadas?
El bootstrap reordena/muestrea retornos empíricos con semilla. No predice precios
ni crea evidencia que no estaba en la muestra. **Dónde:** p05/p50/p95, loss,
drawdown/ruin frequencies y losing streaks.

## ADVERSARIAL REVIEW — ¿Qué problema intenta resolver esta etapa?

Si intentáramos demostrar que no debemos confiar, ¿qué encontraríamos? Consolida
warnings/high/info con fuentes; no da score ni decisión. **Dónde:** findings,
severity, code, evidence y coverage gaps.

## VALIDATION GATE — ¿Qué problema intenta resolver esta etapa?

¿Cumple el candidato reglas mínimas, versionadas y explícitas para avanzar? PASS
es conjunción de reglas contra IDs de evidencia exactos. No significa edge
durable, recomendación, Paper approval ni Live readiness.

## Dónde aparece esto en Quant Lab

Experiment detail muestra coverage por tipo, configuración, resultados,
Adversarial warnings y cada regla Gate. Los resultados nuevos se añaden; no
reescriben evidencia histórica.

**Prerequisites:** [[Metrics and Benchmark|Metrics-and-Benchmark]]

[[← Previous|Metrics-and-Benchmark]] · [[Next →|Practical-Scenarios]]
