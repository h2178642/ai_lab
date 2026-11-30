---
titulo: Herramientas
estado: borrador
fecha-verificacion: 2026-11-30
fuente: pendiente
version: pendiente
---

[AI Lab](../README.md) › Herramientas

# Herramientas

Los productos de Anthropic y cómo se usan en concreto: instalación, configuración, límites y particularidades de cada uno. Los conceptos con los que se construye un sistema (agentes, skills, hooks...) están en [componentes/](../componentes/README.md).

| Herramienta | Para qué |
|---|---|
| [claude-api/](claude-api/README.md) | Messages API, tool use, caching, streaming y modelos |
| [claude-code/](claude-code/README.md) | Instalación, CLI, ajustes y permisos de Claude Code |
| [agent-sdk/](agent-sdk/README.md) | Construir agentes con código usando el Agent SDK |

## Reglas de esta carpeta

- **Aquí va lo específico del producto**; el concepto y sus ejemplos viven en [componentes/](../componentes/README.md). Cada uno enlaza al otro y no repite contenido.
- **Una herramienta nueva se añade cuando haya algo que documentar**, con su `README.md` según el formato de las demás y una fila en la tabla de arriba.
- Los nombres de modelo, las versiones y los precios se contrastan con la documentación oficial antes de escribirlos.
