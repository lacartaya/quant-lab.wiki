# Risk, Execution and Live Readiness

## ¿Qué problema intenta resolver esta etapa?

¿Qué podría causar pérdida real aunque la estrategia sea estadísticamente buena?

- spread, slippage e impacto real mayores;
- baja liquidez, partial fills, rejects y market halts;
- datos stale, gaps, símbolos/adjustments incorrectos;
- latencia, timeouts, retries duplicados y estado remoto desconocido;
- posición local diferente a la del broker;
- tamaño/exposición, leverage o drawdown fuera de límites;
- caída del worker, reloj incorrecto o pérdida de conectividad;
- credenciales, permisos, intervención y monitorización deficientes;
- cambios de régimen y edge desaparecido.

### Reconciliation

Comparar periódicamente orders, fills, positions y cash locales con la fuente
autoritativa. Ante discrepancia, detener nuevas acciones y resolver identidad.

### Idempotency

La misma intención repetida no debe crear dos efectos. Un client order ID estable
permite consultar antes de reenviar tras un timeout.

### Kill switch

Mecanismo operacional probado para impedir nuevas órdenes y, según política,
gestionar exposición existente. Debe funcionar aun cuando el sistema principal
falle y tener responsable humano.

## ¿Por qué debería importarme?

La pérdida no surge solo de una mala señal. Una buena regla con tamaño incorrecto
o dos órdenes duplicadas puede ser peligrosa. “No conozco el estado” es una stop
condition, no permiso para reintentar.

## Dónde aparece esto en Quant Lab

- Stress modela una fracción de costes/timing adversos.
- Paper muestra latest observation/error y permite pause/stop.
- Alpaca PAPER usa client order ID y reads de reconciliación separados.
- PaperPromotion puede revocarse sin borrar evidencia.
- Kill switch, limits Live, reconciliation Live y capital real **no están
  implementados**; por eso no existe Live readiness operativa.

**Prerequisites:** [[Paper Arena|Paper-Arena]]

[[← Previous|Paper-Arena]] · [[Next →|Live-Readiness-Knowledge-Check]]
