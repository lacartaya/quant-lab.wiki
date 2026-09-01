# Qué problema resuelve Quant Lab

Una estrategia puede parecer convincente por datos incompletos, parámetros
elegidos después de mirar resultados, costes ignorados, pocas operaciones o un
periodo excepcional. Una hoja de cálculo final no permite reconstruir esas
decisiones.

Quant Lab separa:

- la idea (`Hypothesis`);
- su implementación inmutable (`StrategyVersion`);
- los datos inmutables (`DatasetSnapshot`);
- la ejecución reproducible (`ExperimentRun`);
- la evidencia de validación (`ValidationRun`);
- la regla de avance (`Gate`);
- la autorización humana para observar en Paper (`PaperPromotion`).

## ¿Qué problema intenta resolver cada etapa?

| Etapa | Pregunta que intenta responder | No demuestra |
|---|---|---|
| Dataset quality | ¿Los datos son estructuralmente válidos y cubren lo esperado? | Que sean representativos de todo el mercado |
| Backtest | ¿Qué comportamiento habría producido históricamente? | Rendimiento futuro |
| OOS | ¿Funciona fuera de los datos usados para desarrollar la idea? | Generalización permanente |
| Walk-Forward | ¿Funciona en distintos periodos? | Que sobrevivirá al próximo régimen |
| Sensitivity | ¿Es robusta cerca de sus parámetros o vive en un precipicio? | Que el vecindario sea óptimo |
| Stress | ¿Sobrevive a peores costes, fills o retrasos? | Que se hayan modelado todos los fallos |
| Monte Carlo | ¿Cuánto depende del orden/suerte de operaciones observadas? | El futuro ni operaciones no observadas |
| Adversarial Review | ¿Qué encontraríamos intentando refutarla? | Una recomendación automática |
| Gate | ¿Cumple reglas mínimas explícitas? | Ventaja probada o permiso Paper |
| Paper Promotion | ¿Quién autoriza observación fuera de investigación histórica? | Inicio automático |
| Paper | ¿Qué ocurre avanzando barra a barra sin conocer el futuro? | Equivalencia con Live |
| Live readiness | ¿Qué puede perder dinero real aunque la estrategia sea buena? | Autorización Live |

Quant Lab se detiene intencionadamente antes de Live para que aprender y
acumular evidencia operativa preceda a cualquier discusión de capital real.

**Prerequisites:** [[Home]]

[[← Previous|Home]] · [[Next →|Learning-Path]]
