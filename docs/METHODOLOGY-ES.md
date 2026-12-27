# Hunter's Loop 11.0 — Boundary First

## Objetivo

Investigar APIs autorizadas mediante **hipótesis falsables**, con una sola mutación por prueba, un **Oracle independiente** y decisiones basadas en evidencia. Prioridad de impacto: **Money → Accounts → Data**.

## Fronteras de seguridad

- **Identidad:** ¿quién está autenticado y de dónde procede esa identidad?
- **Ownership:** ¿a qué usuario pertenece el recurso?
- **Permisos:** ¿tiene el actor permiso para esta acción?
- **Estado:** ¿es válida esta transición de negocio?
- **Valor:** ¿calcula el servidor los importes desde fuentes confiables?
- **Tiempo:** ¿se conserva el invariante bajo concurrencia?

## Ciclo operativo

1. Elegir operación y familia: BOLA/IDOR, Business Logic o Race Condition.
2. Definir actor, recurso, acción y transición esperada.
3. Identificar frontera e invariante.
4. Preparar petición HTTP y Oracle independientes.
5. Acreditar ownership cuando corresponda usando cuentas controladas.
6. Formular una hipótesis exacta y falsable.
7. Ejecutar el baseline legítimo y verificar su estado.
8. Cambiar una sola variable; minimizar tráfico y respetar el programa.
9. Comparar resultado HTTP con estado persistido independiente.
10. Clasificar: CONFIRMED, PASSED, INCONCLUSIVE o EVIDENCE_EXHAUSTED.
11. Decidir: REPORTAR, REVISAR ANOMALÍA o ROTAR.

## Regla principal: el Oracle es ley

**HTTP 200 ≠ vulnerabilidad confirmada.** La confirmación exige demostrar una violación del invariante mediante una comprobación independiente. Un 200 sin cambio prohibido no es un CONFIRMED.

## Estrategia de pivote

- IDOR/BOLA repetidamente PASSED: pivotar a **valor, estado o permisos**.
- Lógica secuencial agotada: estudiar **tiempo y concurrencia**, respetando los límites autorizados.
- Falta de frontera testable o de Oracle: cambiar de operación, endpoint o programa.
- Anomalía no reproducible: mantener INCONCLUSIVE, no exagerar el impacto.

## Calidad de la evidencia

Registrar el contexto autorizado, baseline, titularidad del recurso, variable mutada, request/response, estado antes/después, Oracle, resultado y mitigación. Guardar identificadores reales y tokens **fuera de GitHub**.
