---
titulo: Acumulación del contexto
fecha-verificacion: 2026-12-01
fuente: diagrama propio, basado en el contenido de las notas que lo usan (cada una cita su fuente)
version: n/a
---

[AI Lab](../README.md) › [Diagramas](README.md) › Acumulación del contexto

# Acumulación del contexto

Cómo crece el contexto en una conversación de varios turnos: cada petición reenvía el historial completo.

```mermaid
sequenceDiagram
    participant A as Aplicación
    participant M as Modelo
    A->>M: Turno 1: instrucciones + mensaje 1
    M-->>A: Respuesta 1
    Note over A: Historial = mensaje 1 + respuesta 1
    A->>M: Turno 2: instrucciones + historial + mensaje 2
    M-->>A: Respuesta 2
    Note over A,M: El contexto crece en cada turno hasta acercarse al límite de la ventana
```

La aplicación cliente es quien mantiene y reenvía el historial; el modelo no conserva nada entre llamadas por sí mismo.

## Relacionado

- [Contexto y ventana de contexto](../fundamentos/contexto.md) — explica qué entra en el contexto y qué pasa al llenarse la ventana.
- [Claude Code 101](../cursos/etapa1/claude-code-101.md) — la lección 6 trata la gestión del contexto en una sesión.

<!-- retroenlaces:inicio -->
<!-- retroenlaces:fin -->

[← Volver a Diagramas](README.md)
