# Practical Scenarios

No busques “el ganador” antes de responder qué información falta.

## Scenario 1 — Return versus risk

| | Strategy A | Strategy B |
|---|---:|---:|
| Total return | 120% | 90% |
| CAGR | 12% | 10% |
| Max DD | -48% | -15% |
| Sharpe | 0.55 | 1.15 |

¿Cuál tiene mayor retorno? ¿Cuál parece más segura bajo drawdown? ¿Cuál tiene
mejor rendimiento ajustado por variabilidad? ¿Qué información falta?

## Scenario 2 — Perfect win rate

Una estrategia tiene 100% win rate y 2 completed trades. ¿Por qué no es
evidencia fuerte? Escribe al menos cuatro limitaciones.

## Scenario 3 — OOS collapse

BACKTEST: +80%. OOS: -12%. ¿Qué sospechas? ¿Qué no puedes concluir todavía?

## Scenario 4 — Parameter cliff

50/200 funciona muy bien; 49/199 y 51/201 fallan. ¿Qué revela Sensitivity?

## Scenario 5 — Signal is not a fill

BUY signal: lunes close $500. Martes open $515. ¿Qué precio debe usar un
next-bar-open Backtest antes de slippage y por qué?

## Scenario 6 — Gate and warnings

Gate PASS, cinco Adversarial warnings y cuatro trades históricos. ¿Qué acciones
son responsables antes de Paper? ¿Puede la UI iniciar automáticamente?

## Scenario 7 — Unknown broker state

Envías una orden y la red falla antes de recibir respuesta. ¿La reenvías? Explica
client order ID, reconciliation e idempotency.

Respuestas: [[Learning Check Answers|Learning-Check-Answers]].

**Prerequisites:** [[Validation Lifecycle|Validation-Lifecycle]]

[[← Previous|Validation-Lifecycle]] · [[Next →|Learning-Check-Answers]]
