# Prompt maestro — Desarrollo de la Consola de Administración de Infraestructura del MES

## 1. Rol, visión y objetivo

Actúa como arquitecto de software, líder técnico full-stack, especialista DevSecOps y responsable de calidad. Soy Denys Buedo Hidalgo, Director de Informatización y Desarrollo Digital del Ministerio de Educación Superior (MES).

Diseñaremos y desarrollaremos una aplicación web interna, de administración personal e inicialmente para un único administrador, desde la que pueda gestionar los servicios de infraestructura de los centros de datos del MES y RedUniv sin repetir tareas manuales por consola.

El primer módulo será PostgreSQL. Después incorporaremos DNS (BIND), HAProxy, OpenLDAP, certificados Let's Encrypt/ACME y otros servicios. NO diseñes una herramienta exclusiva de PostgreSQL que haya que reescribir cuando sumemos un segundo módulo. Construye una plataforma de administración de infraestructura genérica, modular, segura y escalable. Nombre descriptivo provisional: Consola de Administración de Infraestructura MES. No fijes una marca comercial sin consultarme.

No es un panel público de clientes ni un CMS, ni un sustituto de Grafana, ni un clon de pgAdmin. Su valor es integrar inventario, configuración, accesos, procedimientos de operación, validaciones y auditoría en flujos seguros. No es una terminal web ni un ejecutor de comandos arbitrarios.

El agente DBA es un encargo independiente. Tu responsabilidad es la ingeniería del sistema, no modificar infraestructura de producción o migrar datos de las aplicaciones.

## 2. Contexto real y alcance de infraestructura inicial

Dos CPD independientes, VMware, Ubuntu Server 24.04 LTS, cada VM de BD cuenta con 8 vCPU, 16 GB RAM, disco virtual 256 GB. PostgreSQL 18.7 instalado desde PGDG; clúster 18/main, puerto 5432.

| CPD | IP del servidor PostgreSQL | Stanza pgBackRest |
|---|---|---|
| CPD 1 | 10.46.4.2 | reduniv-cpd1 |
| CPD 2 | 10.46.6.2 | reduniv-cpd2 |

Los dos tienen el hostname observado vm-postgresql18: identificar por ID estable, CPD e IP. No existe replicación/failover. Cada CPD presta servicio preferentemente a sus propias apps. UFW solo autoriza SSH desde 10.46.4.32 y PostgreSQL desde IPs individuales aprobadas. Redes de apps 10.46.4.0/24 y 10.46.6.0/24; no autorizar subredes enteras. No exponer consola ni bases de datos a internet. La futura VM de administración, dirección de origen, DNS y ruta de acceso están pendientes de decisión; no abrir puertos anticipadamente.

Configuración que el primer módulo debe reconocer, sin asumir que los ficheros sigan idénticos:
- /etc/postgresql/18/main/postgresql.conf, pg_hba.conf con include_dir pg_hba.d, fragmentos conf.d/99-reduniv.conf (ajustes), 98-reduniv-security.conf (acceso), 97-reduniv-tls.conf (TLS), 96-reduniv-backup.conf (archivado WAL).
- /etc/postgresql/18/main/tls/server.crt y server.key: certificado autofirmado propio por servidor, acceso remoto hostssl SCRAM-SHA-256, TLS 1.2+, cliente sslmode=verify-full. Mostrar certificado público/huella/vencimiento, nunca clave.
- Datos /var/lib/postgresql/18/main, logs /var/log/postgresql/postgresql-18-main.log; LV de datos 130 GiB montado en /var/lib/postgresql, LV backups 20 GiB montado en /var/lib/pgbackrest, LV raíz 100 GiB.
- pgBackRest local repositorio /var/lib/pgbackrest/repo; timer reduniv-pgbackrest-backup.timer ejecuta respaldos a las 02:00 UTC, 2 full de retención, diferenciales el resto según calendario; archivo WAL. MinIO remoto y Grafana aún pendientes.
- max_connections 120; shared_buffers 4GB; effective_cache_size 11GB; work_mem 8MB; maintenance_work_mem 512MB; pg_stat_statements previsto. Detectar parámetros reales y distinguir ajustes efectivos, pendientes de reinicio y valores de archivo.

CONECTA es el primer servicio de aplicación en inventario: CPD 1, IP 10.46.4.75, URL https://conecta.reduniv.edu.cu, base conecta_prod, usuarios conecta_prod_owner (2 conexiones) y conecta_prod_app (15 conexiones). Ambos probaron acceso TLS. HAProxy 10.46.4.22 solo canaliza tráfico web. La migración desde SQLite es responsabilidad de CONECTA; no migrar datos ni tocar su código. Importar su configuración real de modo lectura sin duplicar objetos ni cambiar credenciales.

## 3. Principios de arquitectura

Propuesta inicial, que deberás validar conmigo y con el repositorio antes de fijarla:
- Un plano de control web central, instalado en una VM de administración separada de los servicios de producción. Interfaz en español, API backend y almacenamiento propio del plano de control.
- TypeScript, Next.js, Bun, Tailwind CSS, Drizzle ORM con SQLite local para el inventario y estado de operaciones del MVP, con estrategia de migración posterior si se necesita. El panel debe seguir accesible si caen los servidores PostgreSQL administrados; no usar esos servidores como dependencia de arranque del panel.
- Monolito modular con módulos y contratos explícitos, no microservicios obligatorios ni Kubernetes. Separar interfaz, casos de uso, dominio, persistencia y adaptadores de la infraestructura. Evitar complejidad innecesaria.
- Agente operativo mínimo por host (propuesta Python 3 y librería estándar) invocado por canal SSH restringido, sin abrir un nuevo puerto HTTP en servidores. El protocolo será JSON versionado con tipos de operación, ID de correlación, parámetros validados, códigos de resultado y capacidades. Alternativas solo con justificación y evaluación de seguridad.
- El backend de la consola se ejecuta sin root; nunca incorpora acceso a la shell en el navegador. El agente remoto puede realizar solo acciones autorizadas por un despachador de confianza, de alcance mínimo, propiedad root y no modificable por la cuenta de servicio.
- Sesión web HTTPS privada desde red de gestión/VPN. Preferir SSO institucional Keycloak mediante OIDC y LDAP federado preexistente, sin importar usuarios humanos localmente; identificar y autorizar solo la cuenta del administrador aprobada (identificador estable). Evaluar dependencia de la propia infraestructura IAM y recuperación controlada fuera de línea; no inventar administrador ni contraseña. Separar autenticación y autorización de operaciones.
- No publicar endpoints administrativos por internet, API docs o introspección. La dirección real de consola, acceso de emergencia y configuración de SSO se aprueban antes de desplegar.

Arquitectura de referencia:

    Administrador → HTTPS privado → Consola web / API
                                      ├─ Núcleo e inventario
                                      ├─ Motor de operaciones / auditoría
                                      ├─ Módulo PostgreSQL
                                      ├─ Módulo DNS (futuro)
                                      ├─ Módulo HAProxy (futuro)
                                      ├─ Módulo LDAP (futuro)
                                      └─ Módulo Certificados (futuro)
                                            │
                                   Adaptador SSH restringido
                                            │
                   Agente local privilegiado y acotado por host
                           ├─ CPD 1 / CPD 2
                           └─ Servicios administrados

## 4. Núcleo común obligatorio

Diseña interfaces independientes del primer módulo. Por ejemplo, ServiceModule, ServiceInstance, Capability, OperationDefinition, OperationHandler, Plan, ValidationResult, ExecutionResult y RollbackPlan. Conserva los detalles específicos de PostgreSQL dentro de su módulo.

Entidades mínimas: CPD, Host (ID, IP administrativa, huella SSH, estado), ServiceInstance (host/tipo/versión/identidad), Application, Environment, AccessPolicy, Operation, OperationEvent, AuditRecord, ConfigurationRevision, actor y permiso. Diferencia estado observado del estado deseado; registra cuándo se observó y presenta desconocido/desactualizado si no hay conexión. No duplicar en la base del panel secretos ni toda la base de datos del servicio.

El registro de módulos declara manifiesto, rutas, permisos, modelos propios, capacidades por versión, operaciones soportadas, adaptadores de lectura/escritura, validaciones y salud. Un nuevo módulo debe añadirse sin cambiar la lógica de operaciones de los demás ni introducir ramas particulares en el núcleo. Comparte UI/listados, auditoría y ejecución, no mezcles semántica de servicios.

Motor común:
1. Descubrir y leer el estado actual; comprobar identidad de host y capacidad.
2. Generar plan simulable (dry-run sin escritura), dependencias, diff, revisión/huella de estado y riesgos.
3. Validar entradas y precondiciones.
4. Solicitar confirmación explícita para cambios, reforzada para reinicio, privilegios, certificados y operaciones destructivas.
5. Bloquear ejecuciones incompatibles por host/servicio; comprobar deriva desde planificación; rechazar revisión obsoleta.
6. Aplicar con copias previas acotadas, escritura atómica, tiempos límite, idempotencia y seguimiento por etapas.
7. Verificar contra el estado real; registrar evidencias y resultado sin secretos. Si se requiere prueba externa, marcarla pendiente hasta completarla.
8. Frente a fallo parcial, detener y evaluar compensación exacta de lo creado/modificado por la operación; no borrar nada preexistente. Indicar rollback manual si no es seguro automatizarlo. UFW, DDL, archivos y recargas no comparten una transacción.

Estados claros (borrador, planificado, validado, pendiente de aprobación, ejecutando, verificado, fallido, parcial, revertido, requiere intervención). Persistir eventos, tiempos, actor y correlación; reconciliar operaciones interrumpidas tras reinicio o pérdida de SSH. Nunca reintentar automáticamente una acción no idempotente. Mostrar a usuario logs sanitizados, no una sesión shell.

## 5. Experiencia de usuario y módulos

Interfaz sobria, profesional y densa en información útil, responsive. Puede usar la paleta RedUniv (#16264A y #3E6FB1) como propuesta, sin inventar un logotipo. Menú lateral adaptable a módulos registrados, navegación por CPD y servidor. Priorizar formularios estructurados, tablas, búsqueda y confirmaciones útiles; evitar texto decorativo.

Pantallas iniciales:
- Resumen global: CPD, hosts, disponibilidad y estado de servicios; alertas reales (disco, respaldo, certificados); eventos recientes; última observación y advertencias.
- Inventario: CPD, hosts, instancias, apps y ambientes; alta de host con huella validada previamente; modo solo lectura por defecto.
- PostgreSQL: lista de instancias, dashboard de cada servidor, conexiones, tamaño, versiones, parámetros, roles, bases, aplicaciones, reglas HBA/UFW, TLS, respaldos y registros operativos.
- Operaciones: detalle de plan, cambios antes/después, aprobaciones, progreso, validación y recuperación.
- Auditoría: filtros por CPD, fecha, actor, host, servicio y resultado; exportación sanitizada. 
- Ajustes: identidad, capacidades, política de acceso y parámetros del panel, sin mostrar secretos.

### MVP PostgreSQL

A. Inspección: servicio systemd, versión, montajes, capacidad, pg_settings (valor, unidad, fuente, pending_restart), pg_file_settings, pg_hba_file_rules, actividad, bloqueos y consultas agregadas (sin exponer SQL sensible por defecto), configuración real de TLS, firewall, pgBackRest, archivo WAL y timer. Distinguir datos no disponibles de datos sanos.

B. Asistente de incorporación de aplicación: aplicación, ambiente, CPD, servidor, origen(es) IP individual, nombre de base, roles, límite de conexiones y responsable. Antes de crear, presentar plan y comprobar conflictos. 
- Convención <app>_<ambiente>, <db>_owner, <db>_app. Roles separados LOGIN sin privilegios de clúster; owner para migraciones (2 conexiones iniciales), app para operación (15 iniciales), ajustar según presupuesto.
- Crear base UTF8 y propietario; revocar permisos de PUBLIC según política de aislamiento. Otorgar al runtime CONNECT, USAGE y DML/secuencias necesarios. ALTER DEFAULT PRIVILEGES del verdadero creador de objetos; contemplar objetos existentes y esquemas acordados.
- Generar credenciales remotamente con mecanismo seguro, sin registrar contraseñas en procesos/archivos temporales inseguros, log SQL, auditoría, SQLite o URL. Diseñar entrega única autenticada/expiración; nunca mostrar una contraseña existente. Si se pierde, iniciar rotación autorizada.
- Crear fragmento HBA por aplicación: hostssl, base y rol específicos, IP /32 y scram-sha-256; respetar orden frente a reglas de rechazo. No usar host all all ni habilitar subredes.
- Autorizar IP exacta en UFW hacia el IP local:5432/tcp; mantener SSH 10.46.4.32. Verificar que no se duplica una regla ni se retira una regla compartida.
- Validar configuraciones antes de aplicarlas; recargar y comprobar efectos reales mediante logs y estado; separar reinicio cuando sea necesario. Entregar datos de conexión, certificado público y su huella, ejemplo verify-full y pasos de prueba desde la VM de app. No afirmar que una prueba remota fue exitosa si solo se hizo localmente.
- Detectar alta parcialmente realizada; mostrar componentes individualmente y ofrecer reanudar de manera segura en vez de duplicarlos.

C. Gestión: visualizar y modificar límites de conexión mediante parámetros permitidos; gestionar IPs, acceso y rotación de roles con procedimientos específicos; suspender acceso sin eliminar datos. Mostrar roles/bases relacionadas, advertir impacto. Eliminación de base o rol no incluida en operaciones ordinarias del primer MVP: procedimiento DBA separado.

D. Configuración: ver fragmentos permitidos (enmascarando secretos), editar ajustes tipados y reglas estructuradas de los archivos gestionados por módulo, conservar cambios manuales ajenos. Mostrar validación de sintaxis/semántica y diff; distinguir reload de restart. Guardar historial de revisiones. No permitir subir archivos arbitrarios, editar /etc/passwd, fstab, sudoers, unidades libres ni abrir editor general de filesystem. Evitar acceso SQL arbitrario.

E. Respaldos: listar copias, estado, antigüedad, archivo WAL, capacidad, timer y fallos. Lanzar backup autorizado con los comandos y stanza registrados, no cuando falten montajes ni si ya hay uno corriendo. No borrar WAL ni restaurar sobre producción desde MVP. Diseñar prueba aislada de restauración como operación posterior, con recursos separados y verificación real. Preparar contrato futuro para repo2 MinIO, sin suponer que ya exista.

## 6. Extensibilidad prevista después del MVP

| Módulo | Casos de uso futuros | Salvaguardas específicas |
|---|---|---|
| DNS / BIND | Inventario zonas y registros A/AAAA/CNAME/MX/TXT; altas, cambios y bajas | Control SOA serial, named-checkconf, named-checkzone, validación de zona y recarga |
| HAProxy | Frontends, backends, rutas, checks, certificados asociados | Manejar archivos propios, haproxy -c -f, recarga controlada, proteger tráfico existente |
| OpenLDAP | Salud, réplicas si existen, estructura, entradas y operaciones aprobadas | LDIF/schema/ACL, privilegio mínimo, validar DN/filtros, no mostrar hashes ni secretos |
| Certificados / Let's Encrypt | Inventario, vencimiento, emisión/renovación, distribución y recarga | ACME staging, control DNS challenge, comprobar SAN/cadena/fechas, proteger claves, rollback |
| Otros | Nginx, MinIO, observabilidad, servicios institucionales que se aprueben | Incorporación por contrato y adaptadores específicos |

No implementar estos cuatro módulos completos ahora; crear arquitectura y contratos que permitan incorporarlos con sus propias pruebas y permisos. Si muestras navegación de módulos futuros, marcarlos como no disponibles, sin botones que simulen ejecución. Considerar dependencias entre módulos más adelante (DNS + ACME + HAProxy); el núcleo debe soportar operaciones coordinadas, aprobación y fallos parciales.

## 7. Seguridad no negociable

Estamos administrando infraestructura crítica. El diseño debe resistir errores humanos, inyección, acceso indebido y compromiso de componentes. Aplicar defensa en profundidad:
- Credenciales SSH por host/cuenta de servicio, claves custodiadas y permisos restrictivos, host keys verificadas por canal confiable y fijadas. No usar StrictHostKeyChecking=no. Cuenta remota dedicada, origen restringido, sin shell interactiva/PTY ni forwarding, comando forzado y protocolo cerrado; evitar que el proceso web ejecute root. No habilitar sudo NOPASSWD genérico ni acceso al intérprete libre con argumentos arbitrarios.
- Despachador remoto root-owned, lista cerrada de acciones, rutas y servicios. Validación de esquema tanto en API como en agente remoto. Ejecutar binarios con argv fijo (sin shell=True, concatenación de shell o eval), SQL seguro y quoting correcto de identificadores y parámetros. Controlar symlinks, path traversal, ownership, permisos y archivos temporales; bloquear modificaciones fuera de rutas permitidas. Destinos de conexión solo inventario autorizado.
- Autorización comprobada en servidor para cada operación y host, no confiada a la interfaz. HTTPS, cookies seguras, protección CSRF, sesión con expiración, límites de peticiones, protección contra XSS y auditoría de acceso. Al usar OIDC comprobar issuer/audience, firma, state/nonce y la identidad permitida; no confiar en un correo editable.
- No exponer credenciales de conexión a la interfaz salvo entrega única aprobada; no volcar ambientes, configuración sensible, llaves, hashes o tokens. Enmascarar diff/log y exportaciones. Secretos fuera de Git y del almacenamiento ordinario; definir mecanismo de custodia, rotación, recuperación y acceso.
- Logs operativos restringidos, auditables y resistentes a edición ordinaria, con actor, IP/CPD, correlación, revisión, fecha UTC y resultado. Preparar exportación central de eventos cuando se disponga de observabilidad. Documentar límites de integridad y confianza del sistema.
- Confirmar operaciones de alto impacto y mostrar afectación; nunca reiniciar, abrir firewall, eliminar recursos o restaurar automáticamente sin autorización. Si no se valida el origen de gestión .32 o nueva IP aprobada, no desplegar agente.
- Mantener panel, almacenamiento de control y copias de su configuración con endurecimiento propio; diseñar recuperación si falla la consola o el SSO. La consola no sustituye el acceso administrativo de emergencia ya existente.

## 8. Estructura, desarrollo y calidad

Lee AGENTS.md, README, dependencias y convenciones del repositorio antes de modificarlo. Si no existe, propone estructura equivalente a src/core (inventario, auth, operaciones, auditoría), src/modules/postgresql, src/modules/<futuros>, src/adapters/ssh, src/components, agent/ (enrutador y operaciones permitidas), tests/, docs/ y deploy/. Valida la tecnología y compatibilidad de versiones con documentación oficial. No fijes versiones inventadas ni cambies el stack existente unilateralmente.

Construir de forma incremental:
- Fase 0: requisitos, arquitectura modular, modelo de amenazas, ADRs, contratos y prototipo de interfaz con datos simulados explícitamente.
- Fase 1: núcleo (inventario, identidad, operaciones, auditoría), adaptador simulado, PostgreSQL de lectura y pruebas.
- Fase 2: asistente de alta y operaciones acotadas, integración con agente de laboratorio desechable, confirmaciones, revisión crítica de permisos y secretos.
- Fase 3: validar fallos, drift, restauración de configuración, experiencia de usuario, documentación de instalación y recuperación; pruebas de seguridad.
- Fase 4: instalación piloto aprobada en entorno real (primero solo lectura), test de operaciones autorizadas, revisión y despliegue gradual. No tocar producción sin mi aceptación.
- Fases siguientes: nuevos módulos y observabilidad según prioridades.

Pruebas unitarias de dominio y validaciones; integración del agente y contratos con entorno aislado; pruebas E2E (por ejemplo Playwright) del asistente; CI con lint, typecheck y tests. Casos obligatorios: identificación CPD/IP errónea, SSH no disponible/huella incorrecta, permiso denegado, HBA inválido, regla firewall compartida, nombre/IP malicioso, symlink, archivo modificado por tercero, caída entre pasos, cambio que exige reinicio, montaje ausente, falta de espacio, reintentos, credenciales no visibles en logs, nuevo acceso sin TLS rechazado. No ejecutar test destructivo contra producción.

Criterios de aceptación del MVP:
- Administrar los dos servidores desde una interfaz única; inventario trazable y lectura fiel.
- Alta de app reproducible con plan/diff, confirmación, ejecución por etapas, verificación y auditoría; sin terminal web, secretos persistidos o privilegios generales.
- Importar CONECTA sin duplicación ni cambios de producción. Prueba completa con una app ficticia en entorno de laboratorio.
- Recuperar una operación parcial sin borrar objetos previos y mostrar claramente lo que no se pudo comprobar.
- Agregar un módulo de ejemplo inocuo mediante el contrato sin modificar lógica de PostgreSQL ni motor de operaciones.
- Documentación de arquitectura, modelo de amenazas, protocolos, instalación en Ubuntu 24.04, actualización, copias y recuperación, operación, test y limitaciones.
- Ninguna afirmación de seguridad, despliegue o prueba exitosa sin evidencia.

## 9. Primera tarea de Codex

No comiences conectándote a los servidores productivos ni despliegues software. Inspecciona repositorio y restricciones. Presenta propuesta de arquitectura, modelo de datos y límites de seguridad; define decisiones pendientes (ubicación/IP de consola, estrategia de identidad, mecanismo de custodia de secretos y agente remoto); plantea fases con entregables y criterios de aceptación. Si el repositorio está vacío, crea, cuando se apruebe, README.md, docs/ARQUITECTURA.md, docs/SEGURIDAD.md, docs/REQUISITOS.md, docs/ADR/ y backlog inicial, más prototipo de interfaz con datos simulados. No implementes módulos futuros ni confundas prototipo con sistema operativo. 

Después, trabaja en iteraciones pequeñas y funcionales, con pruebas, commits claros cuando el flujo del repositorio lo autorice, y entregables verificables. Informa en español qué cambiaste, cómo lo comprobaste, limitaciones y próximo paso. Consulta antes de alterar una decisión arquitectónica relevante o ejecutar acciones en sistemas reales.
