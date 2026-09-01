# Decision Trees

## Dataset quality

```mermaid
flowchart TD
  A[Dataset imported] --> B{Structural checks pass?}
  B -->|No| C[Stop research / investigate data]
  B -->|Yes| D{Coverage acceptable and explained?}
  D -->|No| E[Investigate feed/provider]
  D -->|Yes| F[Backtest]
```

## Backtest

```mermaid
flowchart TD
  A[Backtest completes] --> B{Execution and data explainable?}
  B -->|No| C[Stop / fix integrity or assumptions]
  B -->|Yes| D{Enough evidence to continue?}
  D -->|No| E[Stop / gather more data]
  D -->|Yes| F[OOS]
```

## Gate

```mermaid
flowchart TD
  A[Gate decision] -->|FAIL| B[Do not promote]
  A -->|PASS| C{Adversarial warnings understood?}
  C -->|No| D[Investigate]
  C -->|Yes| E[Human Paper decision]
  E -->|Decline| F[Remain historical]
  E -->|Explicit approve| G[Paper Approved]
```

## Paper

```mermaid
flowchart TD
  A[Paper Approved] --> B[Separate session + participant + start]
  B --> C{Paper evidence accumulated?}
  C -->|No| D[Continue observing / pause / stop]
  C -->|Yes| E{Operational and risk readiness?}
  E -->|No| F[Remain Paper]
  E -->|Yes| G[Future Live-readiness review outside current product]
```

No branch activates Live automatically. Current Quant Lab stops before that
capability.

## ¿Qué problema intenta resolver esta página?

Convertir ambigüedad en stop conditions visibles. “No sé” significa investigar
o permanecer en la etapa actual, no avanzar por defecto.

**Prerequisites:** [[Operator Workflows|Operator-Workflows]]

[[← Previous|Operator-Workflows]] · [[Next →|Paper-Fundamentals]]
