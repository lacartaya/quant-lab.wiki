# Live-Readiness Knowledge Check Answers

1 C. 2 B. 3 C. 4 B. 5 C. 6 B. 7 B.

8. SPY es un ETF que sigue al S&P 500; una cesta cotizada, no una empresa ni
cada activo/venue mundial.

9. Candle resume mercado; indicator deriva valores; signal expresa estado
deseado tras datos disponibles.

10. Order es intención; fill es ejecución; position es exposición abierta;
completed trade vincula entrada/salida y P&L realizado.

11. Muestra mínima, regímenes/concentración desconocidos y métricas inestables.
12. Para saber si complejidad mejoró retorno/riesgo frente a exposición pasiva.
13. OOS prueba un holdout; Walk-Forward repite ventanas futuras para estabilidad.
14. Cliff colapsa ante cambios mínimos; neighborhood estable mantiene resultados
razonables. Ninguno autoriza adoptar el mejor parámetro automáticamente.
15. Empeora supuestos configurados; no cubre todo fallo, impacto o futuro.
16. Cumplió reglas mínimas pero conserva fragilidades que el humano debe entender.
17. Eligible = Gate/lineage; Approved = decisión humana; Active = session/participant
running. Son tres hechos distintos.
18. Replay emite historia secuencial; internal Paper simula fills localmente;
broker Paper usa broker simulator; Live arriesga capital real y no existe aquí.
19. $525 antes de slippage. La señal de $500 no existía hasta terminar el lunes;
slippage ajusta adversamente la referencia de ejecución.
20. Overfit/leakage, regime change, data/cost difference. Verificar lineage/rangos,
Walk-Forward, Sensitivity, Stress y warnings; no tunear OOS hasta que pase.
21. No. Es un parameter cliff; investigar y registrar fragilidad.
22. Usa 40 confirmed shares y estado parcial; reconcilia order, cumulative fills,
remaining quantity, position y cash antes de otra intención.
23. Conserva client order ID, consulta por ese ID, reconcilia fills/position,
detén si sigue desconocido y nunca genera otro ID para la misma intención.
24. Pausa/stop según límite, no procesa datos inventados, registra timestamp/error
y conserva observations/snapshots existentes.
25. No. Evidencia de estrategia no reemplaza controles operativos.
26. Ejemplos: exposición máxima, pérdida diaria/drawdown, stale-data threshold;
cada breach bloquea nuevas órdenes, alerta responsable y reconcilia exposición.
27. Prueba en simulación y failure drills, incluida pérdida de componentes; debe
haber control independiente y operador autorizado con procedimiento auditado.
28. Gate/evidencia determinista manda. La IA puede explicar, no cambiar autoridad.

Una respuesta correcta demuestra comprensión puntual, no autorización Live. La
preparación requiere evidencia operativa, controles implementados/probados,
responsables y revisión independiente; Quant Lab actual no ofrece Live.

**Prerequisites:** [[Live-Readiness Knowledge Check|Live-Readiness-Knowledge-Check]]

[[← Previous|Live-Readiness-Knowledge-Check]] · [[Next →|Home]]
