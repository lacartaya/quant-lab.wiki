# Live-Readiness Knowledge Check

Autoevaluación de estudio. No concede autorización, no activa funciones y no es
suficiente para operar Live.

## Multiple choice

1. Una vela 1Day con O=100 H=110 L=90 C=105 demuestra: A) High ocurrió antes
   del Low; B) toda transacción; C) solo esos extremos/resumen del feed; D) bid.
2. Signal LONG significa: A) fill confirmado; B) estado deseado; C) posición del
   broker; D) trade rentable.
3. Una order enviada sin respuesta debe: A) repetirse; B) asumirse filled; C)
   reconciliarse con ID estable; D) borrarse.
4. Max DD -40% significa: A) perdió 40% cada año; B) peor caída pico-valle
   observada; C) riesgo futuro máximo; D) 40% de trades perdieron.
5. Gate PASS significa: A) edge probado; B) Live permission; C) policy exacta
   satisfecha; D) sesión activa.
6. Monte Carlo de Quant Lab: A) predice precios; B) remuestrea trades históricos;
   C) crea liquidez; D) elimina sample risk.
7. Paper Arena `alpaca_iex`: A) envía strategy orders al broker; B) usa IEX bars
   y fills internos; C) Live; D) conoce futuras bars.

## Short explanation

8. Explica SPY, ETF y por qué SPY no es “todo el mercado”.
9. Distingue candle, indicator y signal.
10. Distingue order, fill, position y completed trade.
11. ¿Por qué un Backtest rentable con dos trades es débil?
12. ¿Por qué comparar con Buy & Hold?
13. ¿Qué problema diferente resuelven OOS y Walk-Forward?
14. Explica parameter cliff y stable neighborhood.
15. ¿Qué añade Stress y qué no puede garantizar?
16. ¿Qué significa un Adversarial warning junto a Gate PASS?
17. Distingue Paper eligible, approved y active.
18. Explica replay, internal Paper, broker Paper y Live.

## Scenarios

19. BUY signal al close del lunes $500; martes abre $525. ¿Qué referencia debe
    usar un next-bar-open Backtest y por qué? ¿Dónde entra slippage?
20. OOS cae -15% mientras Backtest ganó 90%. Enumera tres hipótesis y próximos
    checks responsables.
21. 50/200 gana; 49/199 y 51/201 colapsan. ¿Promueves? Justifica.
22. Broker acepta 100 shares pero solo reporta fill de 40. ¿Qué posición usas y
    qué reconcilias antes de otra orden?
23. Tras timeout no sabes si una orden existe. Diseña secuencia idempotente.
24. Paper latest observation lleva 20 minutos stale en estrategia 1Min. ¿Qué
    haces y qué evidencia conservas?
25. La estrategia supera todas las pruebas, pero no hay límites de pérdida,
    monitorización ni kill switch probado. ¿Está Live-ready?
26. Diseña tres risk limits y sus stop/escalation actions sin asumir que cerrar
    siempre tendrá fill inmediato.
27. ¿Cómo probarías un kill switch y quién debe poder activarlo?
28. Un modelo IA dice “segura” contradiciendo warnings y Gate FAIL. ¿Qué fuente
    manda y por qué?

Escribe respuestas antes de abrir [[Knowledge Check Answers|Live-Readiness-Knowledge-Check-Answers]].

**Prerequisites:** Learning Path stages 1–8 and [[Glossary]] levels 1–4

[[← Previous|Risk-Execution-and-Live-Readiness]] · [[Next →|Live-Readiness-Knowledge-Check-Answers]]
