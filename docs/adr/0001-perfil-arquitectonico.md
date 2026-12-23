# ADR-0001: Perfil arquitectónico

- Estado: Aceptado como estructura inicial (selección al generar el proyecto)
- Perfil: Next.js + NestJS (monorepo modular)

## Contexto
Se busca uniformar los proyectos, facilitar el trabajo con agentes de IA y evitar
microservicios prematuros. El proyecto debe poder evolucionar con límites claros.

## Alternativas
- Next.js full-stack: menor complejidad de despliegue; útil para aplicaciones acotadas.
- Next.js + NestJS: frontend y backend separados; útil para lógica extensa, varios clientes e integraciones.
- Microservicios: mayor independencia, a cambio de costes operativos y consistencia distribuida.

## Decisión
Usar Next.js y NestJS en un monorepo con Bun Workspaces. NestJS implementa un monolito modular y es propietario de la lógica de negocio y persistencia. Next.js consume contratos de la API. Turborepo se configura si resulta útil para las tareas del monorepo.

## Consecuencias y validación
Los límites del módulo se mantienen explícitos. El primer módulo vertical debe comprobar
el flujo completo, pruebas, autorización y aislamiento de persistencia. Revisar el
perfil cuando surjan necesidades de escalado diferencial o nuevos consumidores de API.
