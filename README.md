# sysadmin-web-consola

**Perfil seleccionado:** Next.js + NestJS (monorepo modular).

## Propósito de este repositorio

Plataforma unificada para administrar infraestructura MES / RedUniv, con PostgreSQL como primer
módulo funcional previsto y DNS preparado posteriormente mediante contratos y simulación.
Este repositorio todavía **no es una aplicación ejecutable**: no contiene frameworks instalados,
código de negocio, dependencias, servicios externos ni workflows activos.

## Documentación obligatoria

| Documento | Finalidad |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Reglas de trabajo para desarrolladores y agentes de IA. |
| [Estructura del repositorio](docs/architecture/ESTRUCTURA.md) | Responsabilidad de cada carpeta y límites entre capas. |
| [Arquitectura](docs/architecture/ARQUITECTURA.md) | Stack, dependencias y comunicación entre componentes. |
| [ADR](docs/adr/README.md) | Registro de decisiones arquitectónicas, estados y consecuencias. |
| [Guía de desarrollo](docs/development/GUIA.md) | Inicialización, convenciones, pruebas y revisión de código. |
| [Seguridad](docs/security/SEGURIDAD.md) | Identidad, permisos, datos y gestión de secretos. |
| [Operaciones](docs/operations/DESPLIEGUE.md) | Infraestructura, CI/CD, migraciones, respaldo y observabilidad. |
| [Requisitos](docs/architecture/REQUISITOS.md) | Alcance consolidado y criterios de aceptación. |
| [Backlog](docs/development/BACKLOG.md) | Fases y primeras historias. |
| [Prototipo visual](docs/prototipos/resumen/index.html) | Demostración estática con datos ficticios, sin autenticación ni conexiones. |
| [Fuentes originales](docs/referencias/README.md) | Documentos preservados de las propuestas anteriores. |

## Cómo comenzar

1. Leer los documentos anteriores y definir el alcance funcional y los primeros módulos.
2. Revisar los ADR propuestos; cerrar decisiones pendientes y registrar las versiones compatibles del stack.
3. Inicializar los frameworks correspondientes sin sobrescribir los documentos ni perder los manifiestos privados.
   Si se usan generadores oficiales, ejecutarlos en carpetas temporales y trasladar selectivamente su configuración
   y código base al repositorio. Los package.json actuales son manifiestos mínimos, no aplicaciones instaladas.
4. Configurar Bun, TypeScript estricto, scripts de desarrollo, lint, build, typecheck y pruebas.
   Generar y conservar el lockfile; no usar versiones flotantes en CI.
5. Configurar un entorno de desarrollo separado de producción y completar los archivos de variables de entorno locales.
6. Implementar un primer módulo vertical con validación, autorización, persistencia, pruebas y auditoría cuando aplique.
7. Configurar CI y revisar la seguridad antes de habilitar despliegues.

Para iniciar un repositorio Git nuevo, si procede:

```bash
git init -b main
git add .
git commit -m "chore: estructura y documentacion inicial"
```

No ejecutar despliegues ni migraciones hacia infraestructura compartida hasta recibir autorización.
