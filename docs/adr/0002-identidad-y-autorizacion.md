# ADR-0002: Identidad y autorización

- Estado: Propuesto (configuración y flujo pendientes)

## Contexto
La identidad corporativa se gestiona en Keycloak mediante federación OpenLDAP.
No se crean contraseñas locales para personas ni se duplica el directorio de identidad.

## Alternativas
- OIDC con sesión de aplicación mantenida en servidor/BFF.
- SPA como cliente público OIDC con Authorization Code + PKCE.
- Autenticación independiente: descartada para usuarios humanos institucionales.

## Decisión propuesta
Usar OIDC y registrar un cliente por aplicación/entorno conforme a la política institucional.
Preferir sesión de servidor/BFF cuando corresponda; seleccionar la biblioteca y su configuración
tras revisar compatibilidad. Para API protegida validar firma, emisor, expiración y audiencia
del token de acceso, además de los permisos requeridos; no usar ID tokens como credenciales API.
Usar identidad estable (issuer + subject) y conservar en la aplicación únicamente el perfil
funcional que necesite, sin almacenar contraseñas. Definir roles, ámbitos de recursos y
mapeo de claims. Cuentas técnicas emplean mecanismos autorizados.

## Consecuencias y validación
Configurar redirects exactos, HTTPS, protección CSRF cuando corresponda, cookies seguras,
renovación y cierre de sesión. Probar acceso anónimo, permisos insuficientes, token inválido
o expirado y acceso a recursos ajenos. Revisar CORS si el navegador llama directamente a la API.
No fijar realm, cliente, biblioteca ni secretos hasta recibir parámetros y aprobar el flujo.
