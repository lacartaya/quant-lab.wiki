# Strategies and Indicators

Una **Hypothesis** expresa una idea falsable. Una **Strategy** nombra una familia
de reglas. Una **StrategyVersion** congela algoritmo, parámetros y commit para
que el mismo objeto pueda reproducirse.

Un **indicador** transforma observaciones; no es una orden. MA50 es la media de
los últimos 50 closes y MA200 la de los últimos 200. La referencia 50/200 busca
estar `LONG` cuando la media corta está por encima de la larga y `FLAT` en caso
contrario. Antes de disponer de 200 closes no hay señal válida.

## ¿Qué problema intenta resolver esta etapa?

Convertir una intuición ambigua en comportamiento fijo, verificable y trazable.

## Dónde aparece esto en Quant Lab

- New Research crea Hypothesis y StrategyVersion por separado.
- Experiment detail muestra algoritmo, versión y parámetros inmutables.
- Backtest chart muestra MA50, MA200 y señales reconstruidas en backend.
- Sensitivity prueba parámetros vecinos sin mutar la StrategyVersion.

## ¿Por qué debería importarme?

Si cambias 50/200 por 40/180 después de ver resultados, ya no estás evaluando la
misma versión. Adoptar automáticamente el mejor resultado sería selección
retrospectiva, no validación.

**Prerequisites:** [[Candles and Instruments|Candles-and-Instruments]]

[[← Previous|Candles-and-Instruments]] · [[Next →|Signals-Orders-and-Fills]]
