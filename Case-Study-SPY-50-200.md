# Case Study — SPY 50/200

Este caso conecta datos, ejecución, validación y Paper usando evidencia local
real. 50/200 es una referencia transparente, no una estrategia modificada para
parecer mejor.

## 1–5. Del IEX sospechoso al SIP inmutable

El snapshot IEX original `1d8c025b-5b24-453a-833f-edc9e177e01b` pidió un rango
amplio, pero devolvió solo 1,530 barras: una barra el 2018-11-01, ninguna en 2019
y 2020 empezando el 27 de julio. Forensics confirmó que el Parquet coincidía con
la respuesta IEX: no era corrupción, duplicación ni reordenamiento. El problema
era cobertura histórica IEX parcial para esta investigación.

## ¿Qué problema intentó resolver Dataset Quality?

Distinguir integridad de archivo de cobertura útil. Un dataset puede ser
estructuralmente válido y aun así insuficiente.

Con acceso SIP se creó un snapshot nuevo, no se sobrescribió el anterior:
`47492346-df65-4919-b27d-a1d3f1f4b554`, 2,677 barras desde 2016-01-04 hasta
2026-08-26, sin duplicados, disorder ni OHLCV failures. Preservar ambos permite
auditar cómo mejores datos cambiaron el comportamiento medido.

## 6–7. Nuevo Backtest y Buy & Hold

Experiment `f09dd57e-a519-4363-a979-4771655af5b4`; final ExperimentRun
`2b23693f-3d87-4d05-b5f5-362e3fe831d2`.

| Metric | Old IEX | New SIP |
|---|---:|---:|
| Total return | 65.0841% | 135.8422% |
| CAGR | 8.6069% | 8.4119% |
| Max drawdown | -18.9347% | -33.7570% |
| Sharpe | 0.7418 | 0.6414 |
| Completed trades | 2 | 4 |

El SIP cambió materialmente retorno, drawdown y número de trades. Aun así, Buy &
Hold obtuvo 276.9425% frente a 135.8422% de la estrategia. Más retorno absoluto
que el antiguo Backtest no equivale a superar la alternativa pasiva.

## 8. OOS

OOS `f81e2967-053b-4633-ac45-e7340911d8be`: return 61.2809%, Sharpe 0.9988,
drawdown -18.8680% y **un** completed trade.

**Problema:** ¿la idea solo funciona donde fue desarrollada? El resultado fue
positivo, pero un trade sigue siendo muestra muy débil.

## 9. Walk-Forward

`a749cf13-b3ff-45d8-81c2-5e09315daa1b`: 17 folds, 70.5882% profitable,
median return 6.2727%, median Sharpe 1.0901, Sharpe dispersion 1.3223 y solo
23.5294% de folds superando benchmark.

**Problema:** variación temporal. Hubo evidencia positiva y dispersión alta; no
es una historia uniforme.

## 10. Parameter Sensitivity

`c2f41b48-cb7b-44c1-998c-52bfcdb1d76f`: 9/9 combinations profitable, median
return 134.9776%, median Sharpe 0.6414, dispersion 0.0337 y neighbor delta
0.0262.

**Problema:** detectar un cliff exacto en 50/200. Este vecindario fue estable,
pero usa full-history research y no selecciona automáticamente parámetros.

## 11. Stress

`b4597fae-9ebc-4043-9ca2-78140ae7ef2e`: 4/4 scenarios profitable; worst return
124.6745%, worst drawdown -34.0784%, worst Sharpe 0.6041.

**Problema:** costes/timing peores. Sobrevivió a los cuatro escenarios elegidos,
no a cada fallo posible.

## 12. Monte Carlo

`a0d2a62a-f00e-4ce6-9961-7d183d670c68`: 1,000 paths, p05 return 23.4084%, loss
frequency 4.9%, severe-drawdown frequency 2.2%, ruin frequency 0%.

**Problema:** dependencia del orden/suerte. Pero el bootstrap partió de solo
cuatro completed trades; muchos paths no crean diversidad económica nueva. La
inferencia está fuertemente limitada por la muestra.

## 13–15. Adversarial y Gate

Adversarial `6b360827-80cc-41e8-9d11-1544b4ebb329` produjo cero HIGH y cinco
WARNING: top-three profit concentration, OOS return drop, bajo total/OOS trade
count y alta Walk-Forward Sharpe dispersion.

Gate `6aefc62f-0e24-4fa7-93ee-f5fb403e5223` pasó la política documentada
`HISTORICAL_TO_PAPER` v1. No borró los cinco warnings. PASS significó que esa
evidencia satisfizo esas reglas, no edge probado, rentabilidad futura ni permiso
de broker.

## 16. Human Paper Promotion

El operador confirmó explícitamente PaperPromotion
`ba6be898-95a2-4035-8642-345f89baab79`, estado `approved`, para StrategyVersion
`e79f4448-308a-4598-87c2-70477ae26be6`. La aprobación preserva Run, Gate,
policy, snapshot, actor, reason y time; no inició nada automáticamente.

## 17. Paper replay session

Después se creó por separado PaperSession
`ea0e0429-9342-416a-963c-21d92e681943` y PaperParticipant
`12a1a48e-c143-4ed7-b48d-1a1ac94da243`. Mode `replay`, internal simulated fills,
capital inicial $10,000, position fraction 1, fee 0.001 y slippage 10 bps. El
operador añadió la versión, inició la sesión y procesó una barra segura del
2026-08-26. La sesión quedó `running` y el participante `active`.

Una observación prueba trazabilidad y funcionamiento, no rendimiento Paper
maduro. No se envió ninguna orden a Alpaca Paper y no existe Live path.

## Teaching conclusions

- La evidencia antigua se preservó; mejores datos crearon evidencia nueva.
- Mejor calidad cambió el resultado, no eliminó incertidumbre.
- Buy & Hold superó materialmente el retorno de estrategia.
- Cuatro trades limitan métricas y Monte Carlo.
- Cinco warnings coexistieron honestamente con Gate PASS.
- Gate eligibility, Paper approval y Paper activity fueron decisiones distintas.

Source evidence: `experiments/QL-026-runtime-acceptance-2026-08-31.md` and the
persisted QL-027 PostgreSQL lineage.

**Prerequisites:** Learning Path stages 1–7

[[← Previous|Validation-Lifecycle]] · [[Next →|Operator-Workflows]]
