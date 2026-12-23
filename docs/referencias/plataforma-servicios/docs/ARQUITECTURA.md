# Arquitectura propuesta

## Estructura lógica

Un plano de control privado integra interfaz, API, inventario, autorización, auditoría y motor de operaciones. Los módulos registran capacidades, permisos, operaciones y adaptadores por versión. Los adaptadores pueden utilizar protocolos distintos; para PostgreSQL se propone SSH restringido y agente local con protocolo JSON versionado y acciones cerradas. Las decisiones tecnológicas siguen abiertas.

```text
Administrador → HTTPS privado → interfaz / API
                                 ├─ inventario, identidad, auditoría
                                 ├─ planes y motor de operaciones
                                 ├─ módulo PostgreSQL → adaptador → agente restringido
                                 └─ DNS y otros módulos → contratos / adaptadores futuros
```

El plano de control tendrá almacenamiento propio, independiente de los servidores administrados. El módulo no comparte detalles específicos de PostgreSQL con el núcleo. La ejecución asíncrona y la necesidad de servicios adicionales de cola se evaluarán según los requisitos y la recuperación de fallos.

## Contratos propuestos

`ServiceModule` declara identidad, capacidades, permisos y operaciones. `ServiceInstance` identifica una instancia. `OperationDefinition` describe entradas, precondiciones y riesgos; `OperationHandler` planifica, valida, ejecuta y verifica. `Plan`, `ValidationResult`, `ExecutionResult` y `RollbackPlan` representan sus resultados. Un plan contiene revisión del estado, diferencias y dependencias; una compensación solo afecta objetos atribuibles a la operación.

Flujo: observar → planificar → validar → aprobar → comprobar deriva y bloquear → ejecutar → verificar → registrar evidencia. Las operaciones interrumpidas se reconcilian; no se reintentan automáticamente acciones no idempotentes. Un resultado externo no comprobado permanece pendiente.

## Modelo conceptual

| Grupo | Entidades y relaciones principales |
| --- | --- |
| Inventario | CPD → Host → ServiceInstance; Application y Environment se relacionan con instancias y AccessPolicy. Host incluye IP administrativa y huella SSH validada. |
| Identidad | Actor, Permission y asignaciones de ámbito; la identidad humana estable procede del proveedor aprobado. |
| Operación | Operation, Plan, Approval, OperationEvent y ExecutionResult; referencias a actor, recursos, correlación y revisión. |
| Auditoría | AuditRecord enlazado a actor, operación, recurso, resultado y fecha UTC; datos sanitizados. |
| Estado | Observación con procedencia y fecha, estado deseado y ConfigurationRevision; ausencia o antigüedad no equivale a salud. |
| Integración | Capability, proveedor/adaptador y SecretReference; no almacenar secretos en el inventario ordinario. |

Los modelos propios de PostgreSQL y DNS permanecen en sus módulos. No se copian indiscriminadamente datos de los servicios.

## Decisiones pendientes

Stack y versiones, SQLite frente a PostgreSQL propio, Redis/cola, identidad OIDC y recuperación, ubicación y dirección de gestión, custodia y entrega de secretos, agente y protocolo exacto, estrategia de despliegue y acceso de emergencia. Se validarán con el responsable y documentación oficial antes de implementarse. El despliegue previsto evita dependencia de contenedores.
