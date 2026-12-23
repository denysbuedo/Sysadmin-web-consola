# ADR-0003: Persistencia y migraciones

- Estado: Propuesto (alta en infraestructura y credenciales pendientes)

## Contexto
Se busca usar los servidores PostgreSQL corporativos por CPD, evitando cuentas compartidas
entre aplicaciones y conexiones innecesarias entre centros de datos.

## Alternativas
PostgreSQL centralizado por CPD, PostgreSQL dedicado o persistencia embebida.
La persistencia embebida puede servir para prototipos locales, pero no es el estándar corporativo.

## Decisión propuesta
Usar PostgreSQL y Drizzle ORM para acceso tipado y migraciones versionadas.
Asignar base exclusiva, rol de aplicación con mínimo privilegio y rol separado para migraciones.
Autorización de red por IP concreta de la aplicación y TLS con validación de CA y nombre/SAN.
No usar usuarios superadministradores ni credenciales de migración en el proceso web.
Las migraciones estarán en `apps/api/drizzle/`.

## Consecuencias y validación
Cambios de esquema revisados y probados primero en entorno aislado. Separar migraciones
del arranque normal y programar los cambios productivos con respaldo, evaluación de locks,
compatibilidad de versiones y recuperación. Usar cambios expandir/migrar/contraer cuando sea
necesario. No ejecutar push/reset de esquema ni borrar datos en producción.
Comprobar que el rol de aplicación no puede modificar esquema ni acceder a otras bases,
y que la restauración de respaldo cumple los objetivos acordados.
