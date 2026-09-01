# Backtest Chart Walkthrough

1. **Find candles.** Confirma timeframe y rango actual.
2. **Identify MA50.** Es la media de los últimos 50 closes.
3. **Identify MA200.** Necesita 200 closes; antes no hay señal.
4. **Find signal changes.** LONG/FLAT nace al completar una vela.
5. **Find the actual BUY fill.** Lee signal timestamp, eligible open, precio,
   cantidad, fees y slippage.
6. **Explain the difference.** El fill puede diferir por gap y slippage; el close
   que generó la señal ya pasó.
7. **Follow the LONG period.** La position band muestra exposición abierta.
8. **Find the SELL fill.** Cierra la posición no antes del siguiente open.
9. **Inspect trade P&L.** Separa P&L realizado de una posición abierta.
10. **Compare equity with Buy & Hold.** Compara retorno y camino bajo supuestos
    equivalentes.
11. **Inspect Dataset Quality.** Revisa rango requested/actual, barras por año,
    duplicados, ordering, missing y OHLC validity.

## ¿Qué problema intenta resolver esta etapa?

Hacer visible si las operaciones y su timing respaldan las métricas agregadas,
sin calcular una segunda versión en el navegador.

## Dónde aparece esto en Quant Lab

Experiment detail → **View backtest chart**. Candles, indicadores y señales son
proyecciones backend; fills, trades y equity vienen de evidencia persistida.

## Beginner checklist

- [ ] Puedo explicar qué closes forman MA50/MA200.
- [ ] Puedo señalar cuándo se conoció la señal.
- [ ] Puedo justificar el siguiente open como primer fill posible.
- [ ] Puedo seguir position → exit → trade P&L.
- [ ] Puedo explicar por qué Buy & Hold difiere.
- [ ] Revisé calidad/cobertura antes de interpretar.

**If you cannot explain why this BUY occurred, do not move on.**

**Prerequisites:** [[How to Read an Experiment|How-to-Read-a-Quant-Lab-Experiment]], [[Signals, Orders and Fills|Signals-Orders-and-Fills]]

[[← Previous|How-to-Read-a-Quant-Lab-Experiment]] · [[Next →|Operator-Workflows]]
