# Guía de desarrollo

## Inicialización

La estructura no instala herramientas ni configura clientes externos. El equipo deberá:
1. Confirmar versiones concretas de Node.js, Bun, Next.js, React, NestJS (si aplica),
   Drizzle y herramientas de pruebas. Registrar las versiones y comprobar compatibilidad.
2. Inicializar frameworks y adaptar sus manifiestos/package.json mínimos privados.
3. Configurar TypeScript estricto, lint, formateo, alias de importación y validación de entorno.
4. Registrar scripts consistentes: dev, lint, typecheck, test, test:integration, test:e2e, build y start.
   En monorepo, definir su alcance por workspace. No se presuponen disponibles todavía.
5. Configurar Drizzle, schema, migraciones y una base de datos de desarrollo aislada.
6. Configurar OIDC de desarrollo, permisos iniciales y usuarios de prueba autorizados.
7. Confirmar que una instalación limpia con lockfile congelado reproduce las pruebas y la compilación.

## Convenciones de código

- Carpetas y rutas en kebab-case; componentes React en PascalCase; variables/funciones en camelCase.
- Código y nombres de elementos técnicos coherentes; documentación interna preferentemente en español.
- Usar composición y dependencias explícitas. Evitar any no justificado y ciclos entre módulos.
- Validar en límites de confianza. No depender de filtros de interfaz para aplicar permisos.
- Manejar estados de carga, vacío y errores; accesibilidad por teclado y etiquetas en formularios.
- Para API: contrato claro, errores estructurados sin stack traces, paginación y límites; OpenAPI versionado.
- Para datos: transacciones donde hagan falta, consultas parametrizadas y análisis de consultas críticas.
- Versionar migraciones, pruebas y contratos junto con el cambio.

## Estrategia de pruebas

| Nivel | Herramienta de referencia | Alcance |
| --- | --- | --- |
| Unidad | Vitest | Reglas, funciones puras, componentes y casos de uso |
| Integración | Vitest y adaptadores HTTP/DB del framework | API, persistencia aislada, autorización |
| E2E | Playwright | Flujos de usuario y acceso según roles |
| Seguridad | Herramientas seleccionadas en CI | Secretos, dependencias, permisos y validación |

No definir un porcentaje de cobertura arbitrario sin valorar riesgo. Los casos críticos necesitan
pruebas de éxito y fallo, validación, permisos y efectos sobre datos. Nunca usar datos reales sin
autorización y anonimización. Las pruebas externas deben usar entornos controlados.

## Revisión y control de versiones

Ramas cortas, cambios pequeños y mensajes claros (feat, fix, refactor, docs, test, chore).
Revisar antes de fusionar a main. Mantener la rama protegida según política del proyecto.
CI debe impedir despliegue si falla alguna verificación obligatoria. No modificar bun.lock
manualmente ni aceptar dependencias nuevas sin revisión.

## Definición de terminado

- Requisito y criterios de aceptación implementados.
- Lint, tipos, pruebas y build ejecutados; fallos pendientes declarados.
- Permisos y validación servidor verificados; sin secretos.
- Migraciones revisadas y documentación/contratos actualizados.
- Cambios de operación, métricas y plan de recuperación identificados cuando corresponda.
