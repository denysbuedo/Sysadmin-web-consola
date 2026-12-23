# Arquitectura de referencia

## Adaptación a la consola de infraestructura

El primer módulo funcional previsto es PostgreSQL; DNS y los demás módulos se incorporan por fases.
El plano de control debe poder arrancar aunque fallen los servidores PostgreSQL administrados. Por
ello no se da por resuelta su ubicación de persistencia: véase [ADR-0006](../adr/0006-consola-infraestructura.md).
Las instancias PostgreSQL gestionadas no se asumirán como dependencia de arranque del panel.

El núcleo administra inventario, identidad, permisos, auditoría y operaciones. Los módulos declaran
capacidades, permisos, validaciones y adaptadores, manteniendo sus reglas específicas en cada dominio.
Cada cambio sigue un flujo de observación, plan y diff, validación, aprobación, control de deriva y
bloqueo, ejecución por etapas, verificación y auditoría. Los fallos parciales se reconcilian y las
compensaciones se limitan a los recursos afectados por la operación; no existe rollback universal.

Modelo conceptual: CPD, Host (ID estable, IP y huella SSH), ServiceInstance, Application,
Environment, AccessPolicy, Actor, Permission, Operation, OperationEvent, AuditRecord y
ConfigurationRevision. Estado deseado y observado se distinguen con fecha y procedencia: un dato
desconocido o desactualizado no significa que el servicio esté sano. Los secretos no pertenecen al
inventario ordinario. Los contratos propuestos incluyen ServiceModule, Capability,
OperationDefinition, OperationHandler, Plan, ValidationResult, ExecutionResult y RollbackPlan.

Para PostgreSQL se propone un adaptador SSH y un agente restringido con protocolo versionado;
su diseño concreto y la ubicación del código se decidirán antes de implementarlo. Otros proveedores
podrán usar protocolos adecuados a sus servicios, sin exponer ejecución arbitraria al usuario.

**Perfil:** Next.js + NestJS (monorepo modular)

## Stack de referencia

| Área | Tecnología / criterio |
| --- | --- |
| Lenguaje | TypeScript estricto |
| UI | React, Next.js App Router, Tailwind CSS, shadcn/ui, Radix UI, Lucide |
| Backend | Según perfil: Next.js servidor o NestJS modular |
| Paquetes | Bun; lockfile versionado |
| Runtime | Node.js LTS como propuesta inicial; validar Bun como runtime antes de adoptarlo |
| Persistencia | PostgreSQL corporativo (18 en los servidores nuevos previstos), Drizzle ORM y migraciones |
| Validación | Zod; integrar validación de contratos con el framework de backend |
| Formularios | React Hook Form cuando aporte valor |
| Identidad | Keycloak, OIDC; federación LDAP institucional |
| API | REST/JSON, contrato OpenAPI cuando exista API consumida externamente o por otro frontend |
| Pruebas | Vitest y Playwright; seleccionar adaptadores compatibles con cada framework |
| Monorepo | Bun Workspaces; Turborepo opcional al configurar tareas y caché |
| Infraestructura | Ubuntu Server, HAProxy/Nginx, GitHub Actions; modos de ejecución por decidir |
| Servicios opcionales | MinIO compatible S3, Redis + BullMQ, notificaciones centralizadas |
| Observabilidad | Registros estructurados, Grafana/Loki y colectores institucionales |

No instalar todas las dependencias opcionales por defecto. Registrar versiones concretas y sus
compatibilidades durante el bootstrap. No asumir que servicios previstos, como MinIO, ya están operativos.

## Flujo de comunicación

```mermaid
flowchart LR
  U[Usuario] --> H[HAProxy / Nginx]
  H --> W[Next.js]
  W -->|API REST| A[NestJS modular]
  W -. OIDC .-> K[Keycloak]
  A -. validacion de tokens .-> K
  K --> L[OpenLDAP]
  A -->|TLS| P[(PostgreSQL)]
  A -. opcional .-> S[MinIO / servicios externos]
```

El diagrama muestra un flujo conceptual de referencia, no una topología configurada.
Decidir BFF frente a acceso directo autorizado a la API mediante el ADR de identidad.
El frontend y el backend pueden desplegarse por separado; no son microservicios por ese hecho.
## Límites de servicios y datos

- Aplicar monolito modular por defecto. Separar procesos por necesidades medibles, no por moda.
- Cada aplicación es dueña de sus datos y tiene su propia base y roles. No consultar tablas de otra aplicación.
- Interoperar mediante contratos de API versionados o eventos documentados cuando haya necesidad.
- Mantener identidad y almacenamiento como integraciones, sin acoplar el dominio a sus SDK.
- Registrar requisitos no funcionales verificables: concurrencia, latencia, disponibilidad, recuperación,
  volumen, clasificación de datos y accesibilidad. No establecer cifras sin requisitos ni medición.
- Respetar la separación entre entornos: desarrollo, pruebas y producción.
