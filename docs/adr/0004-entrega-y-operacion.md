# ADR-0004: Entrega y operación

- Estado: Propuesto (runtime, empaquetado y destino pendientes)

## Contexto
La infraestructura MES/RedUniv contempla VM Ubuntu, HAProxy/Nginx y GitHub Actions.
Se busca despliegue verificable y repetible con poca complejidad operacional.

## Alternativas
- Node.js LTS como runtime y Bun como gestor de paquetes.
- Bun como runtime, condicionado a pruebas de compatibilidad y operación.
- Servicios systemd en VM frente a contenedores gestionados según la infraestructura.

## Decisión propuesta
Usar Bun para dependencias y lockfile; Node.js LTS es el runtime inicial recomendado,
pero no definitivo hasta validar la aplicación. Documentar una versión exacta soportada
y el mecanismo de empaquetado. No imponer Docker ni systemd hasta decidir el destino.
CI debe validar lint, tipos, pruebas y build. CD solo desde main, sea automático o manual,
verificando rama, resultado de CI y commit exacto. Usar permisos mínimos, concurrencia por
entorno, secretos protegidos, controles de aprobación acordados y healthcheck.

## Consecuencias y validación
Mantener configuración y secretos por entorno, logs centralizados y métricas esenciales.
Ensayar despliegue, recuperación y restauración en entorno no productivo. Una reversión
de código no garantiza revertir una migración de datos: planificar de manera independiente.
