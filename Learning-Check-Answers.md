# Learning Check Answers

## 1

A tiene mayor retorno; B menor drawdown y mayor Sharpe bajo estas convenciones.
Faltan periodo, trades, exposición, costes, benchmark, OOS, estabilidad,
liquidez y distribución de pérdidas. “Más segura” solo puede limitarse a lo
observado.

## 2

Dos trades no cubren regímenes, hacen win rate/Sharpe inestables, pueden depender
de una sola gran exposición y no muestran frecuencia de pérdidas. Faltan costes,
duración, concentración, OOS y sensibilidad.

## 3

Sospecha overfitting, leakage, cambio de régimen o selección favorable. No prueba
que la idea sea universalmente inútil; hay que verificar rangos, datos, costes y
Walk-Forward antes de registrar una conclusión contextual.

## 4

Es un cliff: la aparente ventaja depende de una coordenada exacta. No adoptes el
“ganador”; investiga por qué y considera la evidencia frágil.

## 5

$515 antes de slippage/fees: la señal se conoció después del close de $500 y la
primera oportunidad modelada es la apertura siguiente.

## 6

Leer cada warning y su fuente, reconocer la muestra mínima, revisar la política y
tomar una decisión humana explícita. Gate PASS solo da elegibilidad. La UI no
debe aprobar, crear participante ni iniciar Paper automáticamente.

## 7

No reenvíes ciegamente: podrías duplicar la operación. Consulta usando un ID
estable, reconcilia el estado remoto/local y solo actúa cuando conoces el
resultado. Idempotency evita que la misma intención produzca efectos duplicados.

**Prerequisites:** [[Practical Scenarios|Practical-Scenarios]]

[[← Previous|Practical-Scenarios]] · [[Next →|Dashboard-and-First-Experiment]]
