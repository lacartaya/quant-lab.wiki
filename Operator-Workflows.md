# Operator Workflows

Cada write es explícito. Usa dashboard, OpenAPI, curl o Bruno; nunca edites
evidencia histórica directamente.

## Workflow A — Import and validate market data

**Purpose:** crear datos reproducibles. **Prerequisites:** proveedor/feed, asset,
timeframe y rango. **Steps:** import → inspect DatasetSnapshot → Dataset Quality
→ compare requested/actual coverage. **Expected output:** ID/checksum/rango/barras.
**Interpretation:** structural valid no significa complete. **Stop:** duplicates,
ordering/OHLC error o cobertura inexplicable. **Next:** prior art/hypothesis.

```mermaid
flowchart LR
  A[Import] --> B[Immutable snapshot] --> C[Quality] --> D{Accept coverage?}
```

## Workflow B — Create new research hypothesis

**Purpose:** formular idea falsable. **Prerequisites:** dataset understood and
prior-art search. **Steps:** define rationale, benefit/tradeoff, success/rejection
criteria → check prior art → create. **Output:** Hypothesis ID. **Interpretation:**
idea registrada, no validada. **Stop:** exact rejected duplicate without changed
conditions or vague rejection criteria. **Next:** StrategyVersion.

```mermaid
flowchart LR
  A[Prior art] --> B[Define falsifiable idea] --> C{Duplicate blocked?} --> D[Hypothesis]
```

## Workflow C — Create StrategyVersion

**Purpose:** congelar reglas. **Prerequisites:** supported algorithm and explicit
parameters/commit. **Steps:** review parameter meaning → create → inspect returned
version. **Output:** immutable StrategyVersion ID. **Interpretation:** executable
identity, not winner. **Stop:** unknown algorithm or post-result parameter change.
**Next:** Experiment.

```mermaid
flowchart LR
  A[Rules] --> B[Parameters + commit] --> C[Immutable StrategyVersion]
```

## Workflow D — Run Backtest

**Purpose:** simulate historical behavior. **Prerequisites:** Hypothesis,
StrategyVersion, snapshot. **Steps:** create Experiment → configure capital,
fraction, fee, slippage, analytics → run. **Output:** ExperimentRun + BACKTEST.
**Interpretation:** completed calculation. **Stop:** failed checksum/version or
unexplained assumptions. **Next:** visualization.

```mermaid
flowchart LR
  H[Hypothesis] --> E[Experiment]
  S[StrategyVersion] --> E
  D[DatasetSnapshot] --> E --> R[ExperimentRun] --> B[BACKTEST evidence]
```

## Workflow E — Analyze Backtest visualization

**Purpose:** understand timing/trades. **Prerequisites:** completed BACKTEST.
**Steps:** inspect candle/MAs → signal → next-open fill → position/trade → equity
→ benchmark → quality. **Output:** explained execution narrative. **Interpretation:**
diagnostic evidence. **Stop:** cannot explain a BUY, gap, trade or dataset range.
**Next:** validation.

```mermaid
flowchart LR
  C[Candle] --> S[Signal close] --> F[Next-open fill] --> T[Trade] --> E[Equity vs benchmark]
```

## Workflow F — Run full validation lifecycle

**Purpose:** search for fragility. **Prerequisites:** fixed run and explicit
configs. **Steps:** OOS → Walk-Forward → Sensitivity → Stress → Monte Carlo →
Adversarial. **Output:** append-only ValidationRuns. **Interpretation:** each
answers a different problem. **Stop:** integrity failure, contaminated OOS or
evidence you cannot interpret. **Next:** Gate.

```mermaid
flowchart LR
  O[OOS] --> W[Walk-Forward] --> S[Sensitivity] --> ST[Stress] --> M[Monte Carlo] --> A[Adversarial]
```

## Workflow G — Interpret Gate decision

**Purpose:** apply versioned minimum policy. **Prerequisites:** exact evidence IDs
and understood warnings. **Steps:** review policy/rules/sources → run → inspect
every rule. **Output:** immutable PASS/FAIL. **Interpretation:** eligibility only.
**Stop:** FAIL, missing source or warnings not understood. **Next:** human Paper
review only after PASS.

```mermaid
flowchart LR
  E[Exact evidence IDs] --> G[Versioned Gate] --> D{PASS?}
  D -->|No| S[Stop]
  D -->|Yes| R[Paper review]
```

## Workflow H — Approve for Paper

**Purpose:** record human authorization. **Prerequisites:** completed run, exact
PASS Gate, intact lineage, warning review. **Steps:** open Paper Promotion → read
review panel → acknowledge → supply reason → approve. **Output:** approved
PaperPromotion ID. **Interpretation:** may create participant; nothing starts.
**Stop:** confirm false, mismatch, FAIL/missing Gate, invalid dataset or unresolved
warning. **Next:** session.

```mermaid
flowchart LR
  G[Gate PASS] --> R[Human review] --> C{Explicit confirm?}
  C -->|No| S[No promotion]
  C -->|Yes| P[Paper Approved]
```

## Workflow I — Create Paper Session and Participant

**Purpose:** configure separate Paper observation. **Prerequisites:** approved,
non-revoked promotion. **Steps:** choose replay/alpaca_iex, dataset, evaluation
start → create session → add exact promoted version → start separately.
**Output:** session/participant IDs and active states. **Interpretation:** internal
fake portfolio. **Stop:** revoked/mismatched promotion, LIVE target or unexplained
configuration. **Next:** observations.

```mermaid
flowchart LR
  P[Paper Approved] --> S[Create session] --> A[Add promoted participant] --> H[Human start] --> X[Paper Active]
```

## Workflow J — Observe Paper evidence

**Purpose:** accumulate forward/replay operational evidence. **Prerequisites:**
running session. **Steps:** advance replay or poll correct feed → inspect latest
observation, fills, position, equity, drawdown, trades and errors. **Output:**
append-only observations/snapshots. **Interpretation:** evidence, no automatic
winner. **Stop:** stale/conflicting/out-of-order data, repeated errors or limits.
**Next:** continue, pause or stop; never auto-Live.

```mermaid
flowchart LR
  O[New bar] --> P[Process active participants] --> E[Snapshot evidence] --> R{Risk/error stop?}
```

## Workflow K — Revoke Paper approval

**Purpose:** prevent future admissions while preserving audit. **Prerequisites:**
promotion ID and documented reason. **Steps:** assess existing sessions → explicit
confirm → revoke → verify state. **Output:** REVOKED with actor/time/reason.
**Interpretation:** new participants blocked; completed evidence unchanged.
**Stop:** do not confuse revocation with deleting or rewriting Gate evidence.
**Next:** manage existing sessions separately; a future reconsideration needs a
new Gate/promotion decision.

```mermaid
flowchart LR
  P[Approved promotion] --> R[Explicit revoke] --> B[Block new participants]
  R --> E[Preserve existing evidence]
```

**Prerequisites:** [[Dashboard and First Experiment|Dashboard-and-First-Experiment]], [[How to Read an Experiment|How-to-Read-a-Quant-Lab-Experiment]]

[[← Previous|Backtest-Chart-Walkthrough]] · [[Next →|Decision-Trees]]
