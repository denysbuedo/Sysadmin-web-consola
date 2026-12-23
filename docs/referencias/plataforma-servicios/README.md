# Plataforma de Administración de Infraestructura MES

Proyecto unificado, con InfraMES como nombre provisional. Reúne las propuestas de gestión de servicios y de administración de infraestructura. El primer módulo funcional previsto es PostgreSQL; DNS y los demás dominios se incorporarán por fases.

Este repositorio contiene la documentación inicial y un prototipo visual **con datos simulados**. No es una aplicación operativa: no autentica usuarios, no guarda información ni se conecta a servidores.

Abra [prototipo/index.html](prototipo/index.html) en un navegador para revisar la interfaz. No requiere instalación ni servicios externos.

- [Requisitos y alcance](docs/REQUISITOS.md)
- [Arquitectura y modelo de datos](docs/ARQUITECTURA.md)
- [Seguridad y amenazas](docs/SEGURIDAD.md)
- [Fases y backlog](docs/BACKLOG.md)
- [Decisiones arquitectónicas](docs/ADR/README.md)

Fuentes originales: `prompts-codex.txt`, la propuesta de proyecto existente y el prompt maestro situado en `../SysAdmin_Consola/`. Las decisiones tecnológicas relevantes siguen pendientes de validación; este prototipo no selecciona el stack definitivo.
