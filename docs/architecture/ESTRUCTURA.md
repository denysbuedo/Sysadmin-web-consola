# Estructura del repositorio

Perfil: **Next.js + NestJS (monorepo modular)**.

## Carpetas comunes

| Ruta | Qué contiene |
| --- | --- |
| docs/architecture/ | Arquitectura, estructura, diagramas C4 y límites de módulos. |
| docs/adr/ | Una decisión arquitectónica por archivo; conservar el historial. |
| docs/development/ | Guías para instalación, desarrollo, convenciones y pruebas. |
| docs/operations/ | Procedimientos de operación, despliegue, recuperación y monitorización. |
| docs/security/ | Política de seguridad, modelo de amenazas y controles de acceso. |
| docs/referencias/ | Fuentes originales conservadas como material histórico. |
| docs/prototipos/ | Prototipos estáticos de revisión, no operativos. |
| scripts/development/ | Automatizaciones reproducibles para desarrollo y datos de prueba. |
| scripts/operations/ | Automatizaciones operativas revisadas; nunca secretos embebidos. |
| tests/e2e/ | Pruebas completas de usuario e integración entre capas, con Playwright. |
| .github/workflows/ | Definiciones de CI/CD revisadas; inicialmente vacía y sin despliegues. |
| .gitignore | Exclusión de resultados de compilación, dependencias, configuración privada y secretos. |
| .editorconfig | Convenciones básicas de edición y formato. |
| package.json | Manifiesto mínimo privado; completar dependencias y scripts durante la inicialización. |
| AGENTS.md | Reglas de arquitectura, seguridad y calidad aplicables a agentes y personas. |
| README.md | Entrada al proyecto y guía de incorporación al equipo. |

## Carpetas específicas del perfil

### apps/web — Next.js

| Ruta | Responsabilidad |
| --- | --- |
| apps/web/ | Aplicación web; manifiesto propio, configuración Next.js y variables de entorno propias. |
| apps/web/src/app/ | App Router: layouts, rutas, páginas y handlers de UI/BFF estrictamente necesarios. |
| apps/web/src/features/ | Componentes, hooks, formularios y clientes de API por funcionalidad. |
| apps/web/src/components/ | Componentes reutilizables de esta aplicación. |
| apps/web/src/components/ui/ | Primitivas de interfaz gráfica y adaptación de shadcn/ui. |
| apps/web/src/lib/ | Cliente HTTP, adaptación de sesión y funciones auxiliares de la web. |
| apps/web/src/config/ | Configuración tipada de frontend; separar variables públicas y privadas. |
| apps/web/src/types/ | Tipos locales que no son contratos públicos. |
| apps/web/public/ | Recursos estáticos públicos autorizados. |
| apps/web/tests/unit/ | Pruebas de comportamiento de componentes y lógica de frontend. |

**Límite:** Next.js no conecta directamente con PostgreSQL, ni reproduce los casos de uso de NestJS.
Puede actuar como BFF si se acuerda el flujo OIDC. No exponer secretos ni tokens al cliente sin necesidad.

### apps/api — NestJS

| Ruta | Responsabilidad |
| --- | --- |
| apps/api/ | Backend con su manifiesto, configuración NestJS y variables exclusivas del servidor. |
| apps/api/src/ | Punto de entrada y composición NestJS; crear main.ts y app.module.ts al inicializar. |
| apps/api/src/modules/ | Módulos funcionales NestJS por capacidad de negocio. |
| apps/api/src/core/ | Capacidades transversales compartidas del backend. |
| apps/api/src/core/auth/ | Adaptación OIDC, autenticación y validación de identidad. |
| apps/api/src/core/authorization/ | Guards, políticas y comprobaciones de permisos. |
| apps/api/src/core/database/ | Conexión, configuración Drizzle y esquema de persistencia transversal si se necesita. |
| apps/api/src/core/logging/ | Instrumentación y registros estructurados sin información sensible. |
| apps/api/src/core/errors/ | Errores comunes, filtros y traducción segura a respuestas HTTP. |
| apps/api/src/core/audit/ | Registro de operaciones que requieren trazabilidad. |
| apps/api/src/integrations/ | Adaptadores para MinIO, notificaciones y otros servicios externos. |
| apps/api/src/config/ | Lectura y validación en arranque de configuración del backend. |
| apps/api/drizzle/ | Migraciones SQL y metadatos generados por Drizzle. Configuración Drizzle en apps/api/ al inicializar. |
| apps/api/tests/unit/ | Pruebas unitarias de dominio y casos de uso. |
| apps/api/tests/integration/ | Pruebas con base de datos aislada, API y adaptadores. |

### packages — código compartido

| Ruta | Responsabilidad |
| --- | --- |
| packages/contracts/src/ | DTO, validaciones Zod y contratos públicos API compartidos. Nunca importar entidades persistentes. |
| packages/ui/src/ | Componentes visuales reutilizables entre aplicaciones web, cuando haya reutilización real. |
| packages/config/src/ | Configuración común de herramientas, tipos y esquemas no secretos. |
| packages/logger/src/ | Formato y funciones comunes para observabilidad; sin dependencias de navegador en código servidor. |
| packages/utils/src/ | Funciones puras y genéricas; no convertirlo en un contenedor de lógica de negocio. |

Cada paquete tiene manifiesto privado propio; completar exports y dependencias solo si se utiliza.
No hay paquete database compartido por defecto: la API es propietaria de persistencia.
No crear apps/worker hasta existir un trabajo asíncrono justificado. Si se incorpora, acordar
cómo comparte contratos y casos de uso sin saltarse las reglas de acceso a datos.


## Anatomía de un módulo funcional

Crear un directorio por capacidad, dentro de `apps/api/src/modules/`.

```text
<modulo>/
├── domain/          # Entidades, invariantes, reglas, interfaces de dominio
├── application/     # Casos de uso, puertos y orquestación
├── infrastructure/ # Repositorios Drizzle, adaptadores externos, mapeos
└── presentation/   # Controladores o entradas de servidor y DTO de presentación
```

En full-stack, añadir ui/ al módulo cuando tenga componentes que no deban compartirse.
En monorepo, utilizar apps/web/src/features/<modulo>/ para la parte visual. Los controladores
NestJS y los archivos de composición del módulo ensamblan los casos de uso y adaptadores.
Crear solo las subcarpetas justificadas por el módulo; no fabricar capas vacías por cada entidad pequeña.

Dependencias: presentación → aplicación → dominio. Infraestructura implementa los puertos definidos
por las capas internas. La composición externa conecta implementaciones e interfaces.
No importar infraestructura desde dominio. Evitar ciclos y acceso directo a repositorios de otro módulo;
publicar operaciones explícitas por medio de servicios/casos de uso.

## Dónde incorporar una nueva funcionalidad

1. Definir el módulo, comportamiento, permisos y sus contratos.
2. Implementar reglas y casos de uso; definir puertos de persistencia si son necesarios.
3. Implementar adaptadores y cambios de esquema, con migración separada y revisable.
4. Exponer la operación por HTTP o mediante una entrada del servidor Next.js.
5. Construir la UI, añadir manejo de estados y errores, y comprobar accesibilidad.
6. Añadir pruebas unitarias, de integración y E2E según el riesgo; actualizar documentos.

Las carpetas vacías incluyen .gitkeep para que Git las conserve; al añadir archivos reales,
se puede eliminar ese marcador. El generador no crea un módulo de negocio ficticio.
