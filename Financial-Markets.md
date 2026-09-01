# Financial Markets

Un mercado conecta compradores y vendedores. Una **acción** representa una
participación en una empresa. Un **ETF** mantiene una cesta de activos y se
negocia como una acción. **SPY** es un ETF diseñado para seguir al S&P 500; no es
una acción individual ni representa cada mercado mundial.

**Bid** es el mejor precio publicado al que alguien quiere comprar; **ask**, el
mejor precio al que alguien quiere vender. Su diferencia es el **spread**.
**Liquidez** describe qué fácil es negociar una cantidad sin mover mucho el
precio. Precio y volumen de una vela no reconstruyen todo el libro de órdenes.

## ¿Por qué debería importarme?

Una estrategia puede funcionar con un ETF líquido y fallar en un instrumento
con spreads amplios. Un precio observado tampoco garantiza un fill a ese precio.

## Dónde aparece esto en Quant Lab

- Market Data: mercado, instrumento, timeframe y feed.
- DatasetSnapshot: proveedor, rango, adjustment policy y checksum.
- Paper Session: instrumento/feed exactos de las nuevas observaciones.
- Quant Lab modela OHLCV y costes explícitos, no un libro de órdenes completo.

**Prerequisites:** [[Learning Path|Learning-Path]]

[[← Previous|Learning-Path]] · [[Next →|Candles-and-Instruments]]
