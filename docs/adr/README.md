# Registro de decisiones arquitectónicas (ADR)

Un ADR documenta el contexto, una decisión, las alternativas, las consecuencias y el estado.
Estados: **Propuesto**, **Aceptado**, **Rechazado**, **Sustituido**.
No borrar decisiones antiguas: referenciar el ADR que las sustituye.

| ADR | Tema |
| --- | --- |
| [0001](0001-perfil-arquitectonico.md) | Perfil de arquitectura seleccionado al generar el proyecto |
| [0002](0002-identidad-y-autorizacion.md) | Identidad OIDC, sesión y autorización |
| [0003](0003-persistencia-y-migraciones.md) | Base de datos y aislamiento |
| [0004](0004-entrega-y-operacion.md) | Build, runtime y despliegue |
| [0005](0005-stack-y-contratos.md) | Stack de referencia y reglas de integración |
| [0006](0006-consola-infraestructura.md) | Alcance unificado y autonomía del plano de control |

Para nuevas decisiones copie [TEMPLATE.md](TEMPLATE.md) con el siguiente número libre.
