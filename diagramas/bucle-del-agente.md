---
titulo: Bucle del agente
fecha-verificacion: 2026-12-01
fuente: diagrama propio, basado en el contenido de las notas que lo usan (cada una cita su fuente)
version: n/a
---

[AI Lab](../README.md) › [Diagramas](README.md) › Bucle del agente

# Bucle del agente

Ciclo que repite un agente (reunir contexto, actuar y verificar) hasta completar la tarea.

```mermaid
flowchart LR
    P[Petición] --> C[Reunir contexto]
    C --> A[Actuar<br/>herramientas]
    A --> V[Verificar el resultado]
    V --> T{¿Tarea completa?}
    T -- No --> C
    T -- Sí --> R[Respuesta]
```

Las tres fases (reunir contexto, actuar y verificar) se solapan en la práctica; el diagrama las muestra en orden para ver el ciclo.

## Relacionado

- [Evolución del uso de IA para desarrolladores](../evolucion/uso-de-ia-para-desarrolladores.md#agentic-loop-bucle-del-agente) — la sección *Agentic loop* describe el ciclo y quién lo cierra en cada etapa.
- [Claude Code 101](../cursos/etapa1/claude-code-101.md) — la lección 2 explica el bucle agéntico de Claude Code.
- [Agentes](../componentes/agentes/README.md) — el componente que se construye sobre este ciclo.
- [Diagrama: flujo agéntico de tareas](flujo-agentico-de-tareas.md) — un ciclo externo que envuelve a este en cada etapa.

<!-- retroenlaces:inicio -->
<!-- retroenlaces:fin -->

[← Volver a Diagramas](README.md)
