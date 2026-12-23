# Workflows de GitHub Actions

No se generan workflows activos: los scripts del framework y los runners aún no están definidos.

- ci.yml: instalación congelada, lint, typecheck, pruebas y build.
- deploy.yml: despliegue manual o automático exclusivamente desde main, con validación del commit/CI.
- Configurar permisos mínimos, concurrencia, secretos y destinos autorizados.
- Seguir docs/operations/DESPLIEGUE.md y ADR-0004 antes de activar despliegues.
