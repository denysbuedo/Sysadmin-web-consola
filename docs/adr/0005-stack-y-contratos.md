# ADR-0005: Stack y contratos de integración

- Estado: Propuesto (versiones y dependencias específicas pendientes)

## Contexto
Se necesita consistencia de herramientas, sin obligar a que cada aplicación implemente
todos los servicios compartidos.

## Alternativas
Stack corporativo TypeScript, stacks independientes por aplicación, o una combinación
según necesidades especializadas. Se permiten excepciones justificadas, como Python/FastAPI
para IA o procesamiento de datos.

## Decisión propuesta
Aplicar el stack registrado en docs/architecture/ARQUITECTURA.md. Validar entradas con Zod,
usar REST/JSON para interoperabilidad y documentar contratos OpenAPI cuando corresponda.
Emplear versiones explícitas y lockfile. Mantener contratos separados de entidades privadas
y evitar compartir lógica de dominio a través de paquetes genéricos.
MinIO, Redis/BullMQ y otros servicios serán opcionales y requerirán un caso de uso real.

## Consecuencias y validación
Revisar compatibilidad de versiones, licencias, vulnerabilidades, mantenibilidad y coste
operativo antes de añadir dependencias. Verificar contratos, errores, cambios incompatibles
y límites de paginación. Mantener documentación API restringida y no exponer Swagger en producción.
