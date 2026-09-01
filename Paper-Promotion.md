# Paper Promotion

```mermaid
flowchart LR
  H[Historical candidate] --> G[Gate PASS] --> E[Paper eligible]
  E --> A[Explicit human approval] --> P[Paper Approved]
  P --> S[Create/select session] --> N[Add participant] --> R[Start] --> X[Paper Active]
```

## ¿Qué problema intenta resolver esta etapa?

¿Quién autoriza que una estrategia históricamente elegible empiece a observarse
fuera de la investigación histórica?

El backend verifica run completado, Gate PASS exacto, policy
`HISTORICAL_TO_PAPER`, StrategyVersion/Experiment y DatasetSnapshot íntegros. El
browser no declara elegibilidad. `confirm: true`, reason y actor local son
obligatorios.

PaperPromotion conserva Hypothesis, StrategyVersion, Experiment/Run, Gate,
DatasetSnapshot, policy/version/decision, actor y timestamps. Un duplicado
approved devuelve el existente. Revocation bloquea nuevas admisiones sin borrar
evidencia. Reaprobar una lineage revocada exige una nueva Gate decision.

## Dónde aparece esto en Quant Lab

- Experiment detail → Paper Promotion review.
- `PAPER APPROVED` y acciones separadas Create Session/Add/Start.
- Paper participant → `paper_promotion_id` y source Gate.
- API `/paper-promotions`; Copy curl no contiene secretos.

## Lo que NO hace

No envía órdenes, no inicia Alpaca Paper, no reproduce señales históricas hacia
un broker, no crea sesión y no activa Live.

**Prerequisites:** [[Paper Fundamentals|Paper-Fundamentals]], [[Validation Lifecycle|Validation-Lifecycle]]

[[← Previous|Paper-Fundamentals]] · [[Next →|Paper-Arena]]
