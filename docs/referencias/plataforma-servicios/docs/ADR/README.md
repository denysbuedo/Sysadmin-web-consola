# Decisiones arquitectónicas

## ADR-001 — Plataforma y primer módulo

**Estado:** acordado en conversación, sujeto a evolución. Se unifican las dos propuestas en una plataforma modular en `plataforma-servicios`. PostgreSQL es el primer módulo funcional; DNS se prepara por contrato y simulación. Las propuestas originales se conservan como fuentes.

## Decisiones por resolver

Persistencia del plano de control; stack y versiones; procesamiento asíncrono; proveedor de identidad y recuperación; custodia de secretos; agente remoto; ubicación, red y acceso de la consola. Se documentarán como ADR separados al aprobarse. Ninguna elección se considera implementada por el prototipo.
