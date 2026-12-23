# Instrucciones para desarrolladores y agentes de IA

## Antes de modificar el proyecto

- Leer README.md, docs/architecture/ESTRUCTURA.md y los ADR pertinentes.
- Identificar el perfil, los módulos afectados y los límites de responsabilidad.
- Revisar el código y las pruebas existentes. No asumir que los servicios externos están disponibles.
- Si un ADR está propuesto, no tratar la decisión pendiente como implantada.
- Mantener las decisiones funcionales en documentación; no inventar reglas del negocio.

## Arquitectura

- TypeScript estricto. Usar módulos organizados por capacidad de negocio, no por pantalla o tabla.
- Mantener dominio independiente de frameworks e infraestructura; aplicación orquesta casos de uso;
  infraestructura implementa adaptadores; presentación valida entradas y traduce respuestas.
- No acceder a PostgreSQL desde componentes cliente. En el perfil monorepo solo el backend es propietario
  del acceso a datos; el frontend consume su API. No duplicar lógica de negocio en Next.js.
- Usar Drizzle y migraciones versionadas. Validar entradas con Zod en los límites de confianza.
- Separar DTO/contrato público de entidades de dominio y persistencia. No filtrar datos sensibles.
- No añadir microservicios, dependencias, paquetes compartidos ni capas innecesarias sin justificación.
- No implementar almacenamiento local de contraseñas de usuarios humanos: usar identidad federada Keycloak/LDAP.

## Seguridad y trabajo con la infraestructura

- No registrar, publicar ni devolver secretos, tokens, datos sensibles o credenciales.
- No utilizar credenciales productivas en desarrollo o pruebas. No alterar infraestructura real ni ejecutar
  migraciones en producción sin autorización explícita y procedimiento revisado.
- Proteger permisos en servidor, no solo ocultar controles en la UI.
- No desactivar TLS ni la validación de certificados. No publicar Swagger o consolas administrativas sin protección.
- No ejecutar operaciones destructivas ni sobrescribir trabajo ajeno.

## Cambios y calidad

- Realizar cambios pequeños, explícitos y coherentes; evitar refactorizaciones ajenas al objetivo.
- Añadir o actualizar pruebas de éxito, error y acceso denegado; respetar lint, typecheck y build una vez configurados.
- No afirmar que una prueba pasó si no se ejecutó. Reportar limitaciones y pruebas pendientes.
- Documentar nuevas variables en .env.example (sin valores secretos).
- Actualizar README, contratos y ADR cuando una decisión afecte arquitectura o interoperabilidad.
- La automatización debe ser reproducible; mantener bun.lock y scripts en control de versiones.
- Al finalizar: informar archivos relevantes, decisiones, pruebas ejecutadas, riesgos y variables nuevas.
