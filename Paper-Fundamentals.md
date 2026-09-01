# Paper Fundamentals

**Paper** usa capital y fills simulados para observar comportamiento sin dinero
real.

| Mode | Observations | Execution | Broker order? | Future known? |
|---|---|---|---|---|
| Replay Paper Arena | DatasetSnapshot histórico, una barra cada vez | Quant Lab internal fills | No | El processor solo recibe la siguiente barra |
| Alpaca IEX forward Paper Arena | Nueva barra IEX polled | Quant Lab internal fills | No | No |
| Alpaca Paper broker | Market data/estado externo | Alpaca simulated brokerage | Sí, solo manual PAPER endpoint | No |
| Live | Mercado real | Capital real | No existe en Quant Lab | No |

## ¿Qué problema intenta resolver esta etapa?

¿Qué ocurre cuando la estrategia debe avanzar barra a barra sin consultar barras
futuras? También revela problemas de timing, datos, estado y operación.

## ¿Por qué debería importarme?

Replay prueba causalidad del processor pero sigue usando historia conocida por el
operador. Forward Paper añade llegada real y esperas. Broker Paper añade otro
simulador y estado remoto. Ninguno replica liquidez, impacto, emociones ni todas
las fallas de Live.

## Dónde aparece esto en Quant Lab

- Session `provider_name`: `replay` o `alpaca_iex`.
- `execution_mode`: `internal_paper` para Paper Arena.
- Participant: initial capital, engine/config, timestamps, metrics/orders/trades.
- Alpaca PAPER se muestra en una sección y endpoints separados.

**Prerequisites:** Learning Path stages 1–6

[[← Previous|Decision-Trees]] · [[Next →|Paper-Promotion]]
