---
titulo: Componentes
estado: borrador
fecha-verificacion: 2026-11-30
fuente: pendiente
version: pendiente
---

[AI Lab](../README.md) › Componentes

# Componentes

Las piezas con las que se construye un sistema con Claude. Cada carpeta tiene su `README.md` (definición, cuándo usarlo, anatomía), documentos por tema y una carpeta `ejemplos/`.

| Componente | Para qué |
|---|---|
| [agentes/](agentes/) | Modelo en bucle con herramientas hacia un objetivo |
| [subagentes/](subagentes/) | Delegar una parte del trabajo con contexto propio |
| [skills/](skills/) | Conocimiento y procedimientos que se cargan bajo demanda |
| [hooks/](hooks/) | Automatismos en puntos concretos del ciclo |
| [comandos/](comandos/) | Atajos que lanza el usuario |
| [mcp/](mcp/) | Conexión a herramientas y datos externos |
| [memoria/](memoria/) | Instrucciones persistentes y contexto |
| [permisos/](permisos/) | Qué se permite, qué se pregunta, qué se prohíbe |
| [plantillas/](plantillas/) | Prompts, `CLAUDE.md` y agentes reutilizables |
| [harness/](harness/) | La composición de todo lo anterior |

## Guía de decisión

_Pendiente de redactar tras contrastar con la documentación oficial._ Será una tabla de «necesito X → uso Y» que compare skill, subagente, hook, comando y MCP, con el criterio que decide cada caso. Hasta entonces, no se afirma ningún criterio de memoria.

## Reglas de esta carpeta

- El concepto y los ejemplos viven aquí; lo específico del producto, en [herramientas/](../herramientas/README.md) ([claude-code/](../herramientas/claude-code/README.md), [claude-api/](../herramientas/claude-api/README.md)...).
- Un ejemplo de una sola pieza va en `ejemplos/` de su componente. Los que combinan varias piezas, en [harness/ejemplos/](harness/ejemplos/).
- Los ejemplos no se activan dentro del lab: usan `dot-claude/` y `CLAUDE.ejemplo.md`. Ver [harness/ejemplos/README.md](harness/ejemplos/README.md).
