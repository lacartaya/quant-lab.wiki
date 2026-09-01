# Common Beginner Mistakes

Cada idea parece razonable porque comprime una decisión compleja en una cifra.

| Misconception | Por qué suena razonable | Por qué es incompleta | Cómo ayuda Quant Lab |
|---|---|---|---|
| “Ganó dinero, entonces es buena.” | Beneficio es el objetivo visible. | Falta riesgo, benchmark, muestra y robustez. | Métricas, Buy & Hold y lifecycle completo. |
| “100% win rate significa que funciona.” | Ninguna pérdida parece ideal. | Dos trades pueden dar 100%; tamaño y pérdidas futuras faltan. | Expone trade count, P&L y warnings de muestra. |
| “Backtest excelente ⇒ funcionará Live.” | Simula reglas sobre precios reales. | Conoce toda la muestra y simplifica ejecución/fallos. | OOS, Stress, Paper y límites explícitos. |
| “Mejores parámetros ⇒ mejor estrategia.” | Maximizar histórico parece optimizar. | Selecciona ruido y contamina interpretación. | Sensitivity no adopta ganadores ni muta versiones. |
| “Gate PASS recomienda invertir dinero real.” | PASS parece aprobación general. | Solo cumplió política/evidencia exactas. | Separa Gate, Paper eligibility, human approval y activity. |
| “Paper y Live son casi iguales.” | Ambos procesan mercado y órdenes. | Fills, liquidez, latencia, fallos, emoción y capital difieren. | Etiqueta replay/internal/broker Paper y no ofrece Live. |
| “Orden enviada significa que compré.” | La intención ya salió del sistema. | Puede estar pendiente, rechazada o parcial. | Separa Order, Fill, Position y Trade. |
| “Obtendré exactamente el precio visible.” | Es la cotización disponible. | Spread, gap, slippage e impacto cambian fills. | Next-open y costes explícitos; Stress los empeora. |
| “Más operaciones siempre da más beneficio.” | Más oportunidades parecen sumar. | También suman costes, errores y pérdidas. | Trade metrics y costes por fill. |
| “Menor drawdown siempre es mejor.” | Menor caída parece menor riesgo. | Puede implicar poco retorno o riesgos no medidos. | Compara varias métricas y benchmark, no rank único. |
| “Monte Carlo predice el futuro.” | Produce distribuciones y percentiles. | Remuestrea solo trades históricos bajo supuestos. | Persiste método, seed, muestra y lenguaje empírico. |
| “La IA decide si es segura.” | La IA sintetiza información compleja. | Seguridad requiere reglas, evidencia y responsabilidad humana. | Cálculos/Gate son deterministas; promoción es explícita. |

## ¿Qué problema intenta resolver esta página?

Hacer visibles atajos mentales antes de que se conviertan en decisiones
operativas. Vuelve aquí cada vez que una sola cifra parezca suficiente.

**Prerequisites:** [[Learning Path|Learning-Path]] stages 1–4

[[← Previous|Backtesting-and-Biases]] · [[Next →|Practical-Scenarios]]
