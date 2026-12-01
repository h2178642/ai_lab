---
titulo: Delegación a un subagente
fecha-verificacion: 2026-12-01
fuente: diagrama propio, basado en el contenido de las notas que lo usan (cada una cita su fuente)
version: n/a
---

[AI Lab](../README.md) › [Diagramas](README.md) › Delegación a un subagente

# Delegación a un subagente

El agente principal delega una tarea en un subagente con ventana propia y recibe solo un resumen.

```mermaid
sequenceDiagram
    participant P as Agente principal
    participant S as Subagente (ventana propia)
    P->>S: Tarea concreta
    Note over S: Trabaja con contexto limpio y sus propias herramientas
    S-->>P: Resumen condensado
    Note over P: Solo el resumen entra en su contexto
```

Aislar la tarea evita que el trabajo intermedio llene el contexto del agente principal.

## Relacionado

- [Contexto y ventana de contexto](../fundamentos/contexto.md) — los subagentes como técnica de gestión del contexto.
- [Claude Code 101](../cursos/etapa1/claude-code-101.md) — la lección 9 presenta los subagentes.
- [Subagentes](../componentes/subagentes/README.md) — el componente.

<!-- retroenlaces:inicio -->
<!-- retroenlaces:fin -->

[← Volver a Diagramas](README.md)
