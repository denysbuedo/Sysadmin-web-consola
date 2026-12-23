# Seguridad y modelo de amenazas inicial

La consola concentra privilegios sobre infraestructura crítica. El diseño debe contemplar compromiso del navegador o backend, suplantación de host, entradas maliciosas, secretos filtrados, cambios concurrentes, caída de SSH, fallos parciales y pérdida del plano de control o del proveedor de identidad.

## Controles previstos

- Acceso HTTPS privado, sesiones protegidas, control CSRF y autorización en servidor por actor, operación y recurso. Se propone OIDC institucional con identidad estable y recuperación controlada; aún no se ha elegido el mecanismo de emergencia.
- Hosts registrados con huella SSH verificada por canal confiable. Cuenta dedicada, origen restringido, comando forzado, sin PTY ni forwarding; no se desactiva la verificación de host.
- Agente y despachador restringidos, propiedad y permisos protegidos; operaciones, rutas y servicios permitidos explícitamente. Validación tanto en API como en agente, argumentos estructurados sin shell, protección contra symlinks y rutas no autorizadas.
- Plan y confirmación explícita para cambios; autorización reforzada para acciones de mayor impacto. Control de deriva, bloqueo, límites de tiempo, verificación real y compensación acotada. No se promete rollback universal.
- Sin secretos en logs, auditoría, URL, repositorio o almacenamiento ordinario. La custodia, rotación y entrega única requieren diseño y aprobación antes de escribir integraciones reales.
- Auditoría sanitizada con correlación y UTC, protegida frente a edición ordinaria. La exportación externa y sus garantías dependen de infraestructura aún no disponible.
- No se abre firewall, instala agente ni se modifican servidores reales sin aprobación expresa y origen de gestión validado.

Estas son medidas de diseño, no garantías verificadas. El prototipo estático carece de autenticación y no debe desplegarse como consola de administración.
