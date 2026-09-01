# Signals, Orders and Fills

```mermaid
flowchart LR
  C[Completed candle] --> I[Indicator] --> S[Signal]
  S --> O[Order] --> F[Fill] --> P[Position]
  P --> T[Completed trade] --> PL[Realized P&L]
```

- **Signal:** estado deseado conocido tras completar una vela.
- **Order:** instrucción para intentar cambiar la posición.
- **Fill:** ejecución efectiva con precio, cantidad, fees y timestamp.
- **Position:** exposición que sigue abierta.
- **Trade:** entrada y salida vinculadas; solo entonces hay P&L realizado.

Una señal calculada con el close del lunes solo se conoce después de ese close.
Quant Lab ejecuta no antes de la siguiente apertura. Si martes abre a $515, no
puede fingir un fill a $500 del lunes: eso usaría una oportunidad ya pasada.

### Slippage

Diferencia modelada entre precio de referencia y fill. Puede representar spread,
latencia o impacto simplificado; no reproduce un libro real.

### Dónde aparece esto en Quant Lab

- Run Experiment: fee y slippage explícitos.
- Backtest chart: signal-close, order-eligible y fill-open separados.
- Stress: costes, adverse fills y retrasos peores.
- Paper participant: configuración de ejecución inmutable y fills internos.

## ¿Por qué debería importarme?

“Orden enviada” no significa “compré”. Puede ser rechazada, quedar pendiente,
llenarse parcialmente en un broker real o ejecutarse a otro precio. Una posición
abierta tiene P&L no realizado; un trade completado tiene P&L realizado.

**Prerequisites:** [[Strategies and Indicators|Strategies-and-Indicators]]

[[← Previous|Strategies-and-Indicators]] · [[Next →|Backtesting-and-Biases]]
