# AI Lab

Laboratorio de aprendizaje y documentación sobre inteligencia artificial, centrado en la tecnología de Anthropic. Reúne resúmenes de sus cursos de formación, notas sobre herramientas y estándares, ejemplos reproducibles y experimentos.

> Son apuntes personales, no material oficial de Anthropic. Los datos sobre IA caducan: cada documento indica su `fecha-verificacion` y su `estado`.

## Mapa

| Carpeta | Contenido |
|---|---|
| [fundamentos/](fundamentos/) | Conceptos generales: LLMs, tokens, contexto, prompting, límites, seguridad |
| [evolucion/](evolucion/) | Cómo ha cambiado el uso de IA, de los chats y prompts al harness actual, y las tendencias |
| [cursos/](cursos/) | Resúmenes de los cursos de formación de Anthropic |
| [estandares/](estandares/) | MCP, Agent Skills, OWASP LLM Top 10, NIST AI RMF, AI Act |
| [herramientas/](herramientas/) | Los productos y su uso concreto: Claude API, Claude Code y Agent SDK |
| [componentes/](componentes/) | Agentes, subagentes, skills, hooks, comandos, MCP, memoria, permisos, plantillas y harness, cada uno con definiciones y ejemplos |
| [glosario/](glosario/) | Documento único con los términos por letra inicial y su definición |
| [experimentos/](experimentos/) | Pruebas con hipótesis, método y resultado |
| [diagramas/](diagramas/) | Diagramas Mermaid reutilizables |
| [novedades/](novedades/) | Registro cronológico de cambios de Anthropic |
| [referencias/](referencias/) | Enlaces oficiales y bibliografía |
| [scripts/](scripts/) | Utilidades de mantenimiento (frescura, enlaces, glosario) |

## Ruta de aprendizaje sugerida

1. [fundamentos/](fundamentos/) y [evolucion/](evolucion/) para el panorama.
2. [cursos/](cursos/) para la formación estructurada.
3. [herramientas/](herramientas/) para la práctica con los productos, empezando por [Claude API](herramientas/claude-api/README.md) y [Claude Code](herramientas/claude-code/README.md).
4. [componentes/](componentes/) para diseñar sistemas: empieza por la [guía de decisión](componentes/README.md#guía-de-decisión).
5. [experimentos/](experimentos/) para comprobar por tu cuenta lo aprendido.

## Convenciones

- Documentación en **español**, con los términos técnicos en inglés. Ejemplos de código en **TypeScript**.
- Todo documento lleva frontmatter con `estado`, `fecha-verificacion`, `fuente` y `version`. Plantillas en [_meta/plantillas/](_meta/plantillas/).
- Los resúmenes de cursos están escritos con palabras propias y citan la fuente oficial.
- Los ejemplos de harness son copias saneadas y fechadas; no se activan dentro del repositorio. Instrucciones en cada ejemplo.
- Reglas completas para quien edita (persona o Claude) en [CLAUDE.md](CLAUDE.md).
