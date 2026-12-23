# Fases y backlog inicial

| Fase | Entregable | Criterio de salida |
| --- | --- | --- |
| 0 | Requisitos, arquitectura, amenazas, decisiones y prototipo simulado | Revisión de decisiones abiertas y aprobación del diseño. |
| 1 | Núcleo, adaptadores simulados y PostgreSQL de lectura | Inventario y observaciones trazables, permisos y auditoría probados en laboratorio. |
| 2 | Operaciones PostgreSQL acotadas y agente de laboratorio | Plan, aprobación, aplicación, verificación y pruebas de fallos y secretos. |
| 3 | Recuperación, seguridad, instalación y operación | Evidencia de pruebas de deriva, interrupciones, restauración y recuperación. |
| 4 | Piloto aprobado, inicialmente solo lectura | Identidad y conectividad verificadas, revisión de resultados y autorización explícita para cualquier cambio. |
| Posteriores | DNS y demás módulos priorizados | Contratos, permisos y pruebas propias antes de cualquier escritura productiva. |

## Próximas historias

- CORE-01: acordar stack, persistencia, identidad, secretos y estrategia de recuperación.
- CORE-02: modelar inventario, estado observado y deseado, capacidades y operaciones versionadas.
- CORE-03: definir autorización, auditoría y máquina de estados con pruebas de fallos.
- PG-01: definir protocolo de lectura y agente restringido para laboratorio.
- PG-02: simular descubrimiento, estado desconocido, deriva y fallos de identidad de host.
- PG-03: diseñar importación de CONECTA sin mutaciones y flujo de alta ficticia.
- DNS-01: definir contrato y proveedor simulado; no aplicar cambios reales.
- SEC-01: evaluar amenazas, privilegios, secretos y recuperación antes de habilitar escritura.
