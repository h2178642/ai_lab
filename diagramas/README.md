---
titulo: Diagramas
fecha-verificacion: 2026-11-30
fuente: n/a
version: n/a
---

[AI Lab](../README.md) › Diagramas

# Diagramas

Fuentes Mermaid reutilizables, un fichero por diagrama. Si un diagrama se usa en un solo documento, va en línea en ese documento; aquí van los que pueden servir en varias notas.

## Cómo se añade un diagrama

1. Crea `<slug>.md` con frontmatter, miga de pan, un bloque `mermaid`, una línea que diga qué muestra y una sección `Relacionado` con las notas que lo usan.
2. Añádelo a la tabla de abajo en el mismo cambio.
3. Desde cada nota, enlázalo con `[Diagrama: …](../diagramas/<slug>.md)`. Markdown no incluye ficheros, así que solo se copia el bloque en la nota si es corto, bajo un comentario `<!-- fuente: ../diagramas/<slug>.md -->`; el original manda.

## Índice

| Diagrama | Qué muestra |
|---|---|
| [Bucle del agente](bucle-del-agente.md) | Ciclo que repite un agente (reunir contexto, actuar y verificar) hasta completar la tarea. |
| [Acumulación del contexto](acumulacion-del-contexto.md) | Cómo crece el contexto en una conversación: cada petición reenvía el historial completo. |
| [Modelo, harness y agente](modelo-harness-agente.md) | Un agente es un modelo rodeado de un harness que le deja actuar sobre un entorno. |
| [Delegación a un subagente](delegacion-a-subagente.md) | El agente principal delega una tarea y recibe solo un resumen. |
| [Flujo agéntico de tareas](flujo-agentico-de-tareas.md) | Una tarea recorre explorar, analizar, planificar, implementar y revisar bajo un orquestador, con dos pausas para una persona. |
