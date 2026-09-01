# Candles and Instruments

Una **vela** resume un intervalo:

- **Open:** primer precio representado.
- **High:** máximo.
- **Low:** mínimo.
- **Close:** último precio representado.
- **Volume:** volumen registrado por el feed.

`1Day` resume un día; `1Min`, un minuto. Una vela no revela si el High ocurrió
antes del Low, cada transacción ni el bid/ask disponible en cada instante.

## ¿Qué problema intenta resolver esta etapa?

Evitar que una simulación invente el camino intrabar o trate datos parciales como
cobertura completa.

## Dónde aparece esto en Quant Lab

- Market Data importa barras normalizadas.
- Dataset Quality comprueba orden, duplicados, missing values y OHLC válido.
- Backtest chart dibuja las velas recibidas, sin fabricar barras ausentes.
- DatasetSnapshot conserva rango real, rango solicitado, feed y checksum.

### Adjustment policy

`RAW` conserva valores recibidos sin ajustes corporativos; `ADJUSTED` aplica la
política declarada por el proveedor. No deben mezclarse silenciosamente.

### ¿Por qué debería importarme?

Splits, dividendos, huecos de cobertura o un feed parcial pueden cambiar medias,
señales y resultados. Datos “limpios” estructuralmente no garantizan cobertura
completa del mercado.

**Exercise:** con O=100, H=110, L=95, C=108, explica cuatro hechos conocidos y
dos hechos que la vela no permite conocer.

**Prerequisites:** [[Financial Markets|Financial-Markets]]

[[← Previous|Financial-Markets]] · [[Next →|Strategies-and-Indicators]]
