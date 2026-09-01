# Quant Lab Wiki

Quant Lab ayuda a investigar estrategias de forma reproducible y a descubrir
por qué un resultado histórico puede ser engañoso. Conserva datos, parámetros,
ejecuciones y validaciones como evidencia trazable. Actualmente termina en
observación Paper con capital simulado: no puede operar dinero real.

## Elige tu punto de entrada

### Soy nuevo en trading

Empieza por **[[Learning Path|Learning-Path]]**. Aprenderás en orden qué es una
vela, cómo una idea se convierte en señal y fill, cómo leer un Backtest y por qué
hay que desconfiar de él antes de llegar a Paper.

**Primeros pasos:** [[Qué problema resuelve Quant Lab|What-Problem-Quant-Lab-Solves]]
→ [[Mercados financieros|Financial-Markets]] → [[Velas e instrumentos|Candles-and-Instruments]].

### Ya entiendo trading y quiero usar Quant Lab

Empieza por **[[Operator Workflows|Operator-Workflows]]** y
**[[Cómo leer un experimento|How-to-Read-a-Quant-Lab-Experiment]]**. Después usa
[[Decision Trees|Decision-Trees]] para saber cuándo continuar o detenerte.

Si operas manualmente pero no conoces investigación cuantitativa, entra en
[[Learning Path|Learning-Path]] por **Stage 4** y completa métricas, sesgos y toda
la validación antes del operator path.

## Dos flujos distintos

```mermaid
flowchart LR
  MD[Market Data] --> C[Candle] --> I[Indicator] --> S[Signal]
  S --> O[Order] --> F[Fill] --> P[Position] --> T[Trade] --> PL[P&L]
```

Este es el **flujo de trading/ejecución**: explica qué observó la estrategia y
qué ocurrió con una operación simulada.

```mermaid
flowchart LR
  H[Hypothesis] --> ST[Strategy] --> SV[StrategyVersion]
  SV --> DS[DatasetSnapshot] --> E[Experiment] --> ER[ExperimentRun]
  ER --> VR[ValidationRun] --> G[Gate] --> PP[PaperPromotion]
  PP --> PS[PaperSession] --> PA[PaperParticipant]
```

Este es el **flujo de investigación/evidencia**: explica qué idea, código, datos,
configuración y decisión originaron cada resultado. No representa órdenes de
broker.

## Reglas que debes recordar

- Ganar en un Backtest no demuestra una ventaja futura.
- Gate PASS significa elegibilidad bajo una política concreta, no recomendación.
- Paper Approved no significa Paper Active.
- Replay, Paper interno y Alpaca Paper son simulaciones diferentes.
- Paper no es Live; Quant Lab no contiene una ruta de dinero real.

Caso integrador: **[[SPY 50/200|Case-Study-SPY-50-200]]**.

Revisión del diseño educativo: [[Pedagogical Acceptance|Pedagogical-Acceptance]].
