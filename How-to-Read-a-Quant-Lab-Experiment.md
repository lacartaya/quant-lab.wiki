# How to Read a Quant Lab Experiment

| Visual block | What am I seeing? | What question does it answer? | I can conclude | I cannot conclude |
|---|---|---|---|---|
| Hypothesis | Idea, rationale and rejection criteria | ¿Qué se intentó probar/refutar? | Identidad de la pregunta | Que la idea sea cierta |
| StrategyVersion | Algorithm, version, parameters | ¿Qué reglas exactas? | Configuración inmutable | Que sea óptima |
| Dataset lineage | Provider/feed, requested/actual range, checksum | ¿Qué datos exactos? | Trazabilidad estructural | Cobertura total o ausencia de sesgo |
| Validation coverage | Tipos ejecutados/ausentes | ¿Qué preguntas se investigaron? | Presencia de evidencia | Que un check marcado haya sido favorable |
| BACKTEST status | Cálculo completed/failed | ¿Terminó correctamente? | Evidencia calculada | Aprobación de calidad |
| Metrics | Return/risk/trades | ¿Cómo se comportó bajo supuestos? | Medidas históricas concretas | Futuro o seguridad |
| Benchmark | Buy & Hold comparable | ¿Añadió algo frente a pasivo? | Diferencia histórica | Que benchmark sea sin riesgo |
| Adversarial warnings | Fragilidades con fuentes | ¿Qué debilita confianza? | Problemas detectados | Decisión automática |
| Gate | Policy/version/rules/result | ¿Cumplió mínimos explícitos? | PASS/FAIL de esa evidencia | Edge probado o permiso Paper |
| Paper eligibility | Gate/lineage intactos | ¿Puede considerarse para Paper? | Elegibilidad actual | Aprobación o sesión activa |
| Paper Promotion | Actor/reason/time/lineage | ¿Quién aprobó observar? | Paper Approved | Paper Active o broker order |

## Orden recomendado de lectura

Lineage → dataset quality → execution assumptions → trades/chart → metrics →
benchmark → coverage → each validation → adversarial → Gate → promotion.

## ¿Qué problema intenta resolver esta etapa?

Evitar leer el retorno antes de comprobar si la evidencia responde a la pregunta
correcta y si sus supuestos son aceptables.

**Beginner rule:** si no puedes explicar por qué ocurrió un BUY, vuelve a
[[Signals, Orders and Fills|Signals-Orders-and-Fills]].

**Prerequisites:** [[Dashboard and First Experiment|Dashboard-and-First-Experiment]], [[Validation Lifecycle|Validation-Lifecycle]]

[[← Previous|Dashboard-and-First-Experiment]] · [[Next →|Backtest-Chart-Walkthrough]]
