# Seguridad de referencia

## Riesgos específicos de administración de infraestructura

Considerar compromiso del navegador o backend, suplantación de host, entradas maliciosas,
filtración de secretos, deriva, interrupción de SSH, ejecución parcial y pérdida del SSO o del
plano de control. Los siguientes controles son requisitos de diseño, aún no verificados:

- Host keys verificadas por canal confiable y fijadas; cuenta remota dedicada, origen restringido,
  comando forzado, sin PTY ni forwarding. No desactivar la validación de SSH o TLS.
- Despachador remoto protegido, acciones, rutas y servicios explícitos; validación en ambos extremos,
  argumentos estructurados sin shell y protección contra symlinks y rutas no autorizadas.
- Plan y aprobación para cambios, confirmación reforzada cuando proceda, revisión de deriva,
  bloqueo y verificación real. Una prueba externa no realizada se presenta como pendiente.
- No registrar ni persistir secretos en inventario, auditoría, URL o logs. Custodia, rotación y
  entrega única requieren decisión específica; la recuperación sin SSO también está pendiente.
- No abrir firewall, instalar agentes ni modificar infraestructura real sin aprobación expresa y
  verificación del origen de gestión. El prototipo estático no es una consola segura ni operativa.

## Identidad y autorización

Delegar identidad humana en Keycloak con LDAP federado conforme a política institucional.
No almacenar contraseñas ni implementar autenticación paralela. Validar permisos y pertenencia
a recursos en cada operación susceptible de autorización; aplicar mínimo privilegio.
Definir la matriz de roles y permisos y mantenerla junto al módulo funcional.

## Datos y secretos

- Los secretos se suministrarán por un mecanismo protegido del entorno de ejecución.
- .env.example solo documenta nombres y valores inocuos; no contiene secretos. Las variables
  NEXT_PUBLIC_* son públicas. No colocar credenciales en tipos o paquetes compartidos.
- Separar credenciales por aplicación y entorno. Rotar credenciales y limitar los accesos.
- PostgreSQL: rol de aplicación separado de migraciones, reglas de acceso por IP y TLS
  con validación de CA y nombre/IP según SAN. No deshabilitar la verificación del servidor.
- Minimizar datos personales; evitar PII, tokens y contraseñas en logs, URLs y errores.
- MinIO opcional: políticas mínimas, límites de tamaño/tipo, nombres seguros, control de acceso
  y URLs firmadas de duración limitada cuando estén justificadas.

## Superficie HTTP y cliente

Aplicar HTTPS, políticas de cookies, CSRF para sesiones cuando proceda, CORS restrictivo y
cabeceras de seguridad acordes a cada aplicación. Validar body, parámetros y archivos en servidor.
Prevenir abuso (límites, cuotas, rate limiting según riesgo). No exponer endpoints administrativos,
Swagger/OpenAPI interactivo ni introspección no autorizada en producción. No confiar en cabeceras
de proxy de clientes arbitrarios.

## Evidencia y auditoría

Registrar actor, acción, recurso, resultado y fecha para operaciones críticas definidos por el negocio.
Proteger los registros contra modificaciones y accesos indebidos. Definir retención y clasificación.
Usar identificadores de correlación para seguir solicitudes; nunca guardar secretos completos.

## Verificación previa a publicar

Revisión de dependencias, escaneo de secretos, análisis de riesgos y pruebas de autorización,
incluyendo escalada de privilegios e identificación de recursos ajenos. Comprobar respaldo,
procedimiento de incidentes, responsables y canales de reporte.
