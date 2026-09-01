# FAQ

### ¿Quant Lab recomienda estrategias?

No. Produce evidencia determinista y aplica políticas explícitas.

### ¿Gate PASS significa “trading-ready”?

No. Solo “Paper eligible under this historical-to-paper policy”.

### ¿Paper Approved inicia la sesión?

No. Create Session, Add Participant y Start son acciones separadas.

### ¿Replay usa el futuro?

El dataset es histórico, pero el provider entrega una barra por vez y el
processor no consulta barras futuras. Es una prueba causal, no forward real-time.

### ¿Alpaca IEX forward Paper envía órdenes a Alpaca?

No. Solo obtiene observaciones; Quant Lab produce fills internos.

### ¿Por qué no hay Live?

Faltan evidencia Paper madura y controles operativos de capital real. Añadir una
ruta anticipada ampliaría riesgo antes de aprender a operar responsablemente.

### ¿Puede la IA cambiar una métrica, Gate o promoción?

No. La autoridad cuantitativa es determinista y la promoción exige acción humana.

### ¿Dónde están las fórmulas exactas?

En `docs/metrics.md`; esta Wiki enseña interpretación antes que derivación.
