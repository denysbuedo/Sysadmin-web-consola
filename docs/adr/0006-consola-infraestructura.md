# ADR-0006: Consola unificada y autonomía del plano de control

- Estado: Aceptado para alcance y requisito de autonomía; solución de persistencia propuesta pendiente.

## Contexto

Se integran las propuestas de Plataforma Servicios y Consola de Administración MES en este
repositorio. El ADR-0001 define el perfil Next.js + NestJS. El ADR-0003 propone PostgreSQL
corporativo por CPD; para esta consola una dependencia de los servidores que administra impediría
operarlos desde el panel durante su caída.

## Decisión

PostgreSQL es el primer módulo funcional; DNS comienza por contratos y simulación. El plano de
control debe poder iniciar sin los PostgreSQL administrados. No se fijan todavía su persistencia,
ubicación ni topología: se evaluará PostgreSQL independiente y cualquier alternativa compatible con
el perfil y los requisitos de operación. Esta restricción específica acota la propuesta general del
ADR-0003; no implica una instalación existente ni autoriza desplegar infraestructura.

## Consecuencias y validación

Documentar respaldo y recuperación propios y probar el arranque con servicios administrados fuera de
línea. No agregar Redis ni un worker sin caso de uso justificado. Revisar el diseño de identidad,
custodia de secretos, acceso de emergencia, origen de gestión y agente antes de integrar servidores.
