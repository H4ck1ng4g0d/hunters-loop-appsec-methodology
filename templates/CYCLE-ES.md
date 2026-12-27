# Ciclo — [NÚMERO]

- **Familia:** IDOR/BAC | BUSINESS LOGIC | RACE CONDITION
- **Endpoint:** `[MÉTODO] /ruta-ficticia`
- **Actor / Recurso / Operación:**
- **Frontera:** Identidad | Ownership | Permisos | Estado | Valor | Tiempo
- **Hipótesis / Oracle:** ¿qué invariante intentamos falsar y cómo comprobamos el estado final?
- **Baseline:** comportamiento legítimo y estado inicial
- **Mutación mínima:** una sola variable
- **Evidencia:** requests/responses anonimizados; Oracle antes y después
- **Resultado:** CONFIRMED | PASSED | INCONCLUSIVE | EVIDENCE_EXHAUSTED
- **Conclusión técnica:** estrictamente sustentada por evidencia
- **Trigger / Deep Dive:** anomalía reproducible o razón de pivote
- **Siguiente acción:** ROTAR | REPORTAR | REVISAR ANOMALÍA

> Uso interno: no publiques identificadores de producción, credenciales ni datos de terceros.
