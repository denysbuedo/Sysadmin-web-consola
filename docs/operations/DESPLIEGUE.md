# Operación y despliegue

## Datos a definir por aplicación

- Responsable funcional, técnico y de operación.
- Dominio y CPD, VM o destino autorizado, puertos y reglas de red.
- Runtime/versiones, memoria/CPU, forma de empaquetado (systemd o contenedor).
- Direcciones de PostgreSQL, rol de aplicación y migraciones, CA, Keycloak y servicios opcionales.
- Requisitos de disponibilidad, capacidad, latencia, RPO y RTO acordados.
- Política de logs, métricas, alertas, respaldo y recuperación.

## CI/CD

GitHub Actions y runners autorizados. Proteger main. CI debe ejecutar instalación reproducible,
lint, typecheck, pruebas y build, una vez definidos. CD solamente desde main y con verificación
del commit y CI exitoso; despliegue manual también debe validar la rama. Definir bloqueo de
concurrencia por ambiente, mínimos permisos, logs sanitizados y credenciales protegidas.
No habilitar workflow de despliegue hasta disponer de infraestructura y aprobación.

## Publicación

HAProxy y Nginx publican la aplicación según la topología institucional. Cerrar puertos no necesarios.
En monorepo, decidir si API queda privada tras un BFF o se expone mediante proxy con autenticación
y controles adecuados. PostgreSQL no se publica por el proxy web.

## Base de datos y recuperación

Autorizar IPs concretas a PostgreSQL y usar TLS verificado. Solicitar alta de la base y roles a los
administradores. Revisar las migraciones antes de producción y coordinar respaldo/recuperación.
Usar la política corporativa de pgBackRest cuando esté disponible; confirmar que el proyecto esté
cubierto, que existan respaldos y que las restauraciones se prueben. No confundir una copia con
una restauración verificada. Definir RPO/RTO y realizar ensayos.

## Observabilidad

Configurar health/readiness apropiados sin revelar detalles privados; logs estructurados con Pino
u otro adaptador compatible, métricas de errores, latencia y disponibilidad, y correlación de peticiones.
Integrar con Grafana/Loki y el colector institucional. No convertir los logs en depósito de datos personales.
Preparar alertas accionables con responsables y procedimiento de actuación.

## Secuencia de entrega

1. Validar artefacto y dependencias, aprobar cambio y revisar migraciones.
2. Verificar configuración, capacidad y respaldo.
3. Ejecutar migración autorizada si es necesaria, con estrategia compatible.
4. Desplegar artefacto identificado por commit.
5. Verificar healthcheck y flujos esenciales.
6. Monitorizar errores, recursos y latencia; revertir o recuperar según procedimiento.
7. Registrar versión, alcance, resultado, incidentes y tareas pendientes.
