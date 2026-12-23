# Requisitos y alcance unificado

## Objetivo

Una plataforma web privada para inventariar y administrar infraestructura de forma segura, modular y auditable. El núcleo es común y cada dominio incorpora sus contratos, capacidades y adaptadores propios. No es una terminal web ni sustituye herramientas de observabilidad.

## MVP propuesto

- Inventario de CPD, hosts, instancias de servicio, aplicaciones y ambientes; identidad del host por ID estable, CPD e IP.
- PostgreSQL primero: inspección fiel, alta guiada de aplicaciones, gestión acotada de accesos y configuración, y consulta de respaldos. CONECTA se importará en lectura sin duplicar objetos ni cambiar credenciales.
- Un motor común con estado observado y deseado, planes, validación, confirmación, control de deriva, bloqueos, ejecución por etapas, verificación, auditoría y recuperación de fallos parciales.
- Acceso privado, autorización por operación y ámbito, secretos protegidos, trazabilidad y recuperación del plano de control.
- DNS se prepara mediante contratos y simulación; BIND y el resto de módulos no se implementan como servicios operativos en esta fase.

## Infraestructura conocida

Dos CPD independientes: PostgreSQL en 10.46.4.2 y 10.46.6.2, sin replicación declarada. Comparten hostname observado; este no identifica unívocamente un host. La información entregada es inventario inicial por verificar, no telemetría. La IP, ruta y ubicación de la consola y la autorización de su origen de gestión están pendientes.

## Criterios de aceptación

1. El panel no depende para arrancar de los PostgreSQL administrados y distingue estado desconocido o desactualizado de salud correcta.
2. Los cambios requieren plan, revisión, autorización, ejecución por etapas, verificación y auditoría sanitizada; una revisión obsoleta se rechaza.
3. Una operación parcial puede inspeccionarse y reanudarse con seguridad sin borrar objetos preexistentes; se señalan pruebas externas pendientes.
4. PostgreSQL se prueba primero en laboratorio con aplicación ficticia; CONECTA se importa sin modificar producción.
5. Un módulo inocuo se añade por contrato sin modificar el motor ni PostgreSQL. El resto de módulos se muestra como no disponible hasta implementarse.
6. Se documentan instalación, seguridad, respaldo y recuperación, limitaciones y resultados de pruebas reales.

No se despliega ni modifica infraestructura productiva sin aceptación explícita. El prototipo actual no satisface todavía estos criterios operativos.
