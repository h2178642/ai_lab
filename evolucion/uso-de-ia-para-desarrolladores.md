---
titulo: Evolución del uso de IA para desarrolladores
estado: borrador
fecha-verificacion: 2026-11-30
fuente: hitos contrastados con fuentes primarias donde se indica; ver cada etapa y la sección «Qué no está confirmado»
version: n/a
---

[AI Lab](../README.md) › [Evolución del uso de IA](README.md) › Uso de IA para desarrolladores

# Evolución del uso de IA para desarrolladores

Las nueve etapas por las que ha pasado la IA en el trabajo de un desarrollador, de sugerir una línea a coordinar varios agentes. **Los años de inicio y fin son estimaciones de este lab**: el inicio lo marca el primer hito relevante de la etapa y el fin, el momento en que deja de ser la forma dominante de trabajar. Casi todas siguen vigentes como complemento de las posteriores.

## Resumen

| Nº | Etapa | Inicio | Fin | Qué cambia para el desarrollador |
|---|---|---|---|---|
| 1 | Autocompletado en el editor | 2021 | 2023 | Acepta o rechaza sugerencias de unas líneas |
| 2 | Chat y prompts | 2022 | 2024 | Pega código en una conversación y copia la respuesta |
| 3 | Chat integrado en el IDE | 2023 | 2025 | El chat vive en el editor y trabaja con el código abierto |
| 4 | Herramientas y primeros agentes | 2023 | 2025 | El modelo deja de solo responder y empieza a actuar |
| 5 | Modo agente en el editor | 2024 | 2026 | El agente edita varios ficheros e itera sobre los errores |
| 6 | Agentes de terminal | 2025 | en curso | El agente es el centro; la persona dirige y revisa |
| 7 | Agentes asíncronos y en la nube | 2025 | en curso | La tarea se ejecuta sin que la persona esté mirando |
| 8 | Harness y personalización | 2025 | en curso | El valor se desplaza del modelo al entorno que lo rodea |
| 9 | Orquestación de varios agentes | 2026 | en curso | Se supervisan agentes coordinados, no uno solo |

```mermaid
gantt
    title Etapas (años estimados; las barras abiertas siguen en curso)
    dateFormat YYYY
    axisFormat %Y
    section Editor y chat
    1 Autocompletado           :2021, 2024
    2 Chat y prompts           :2022, 2025
    3 Chat en el IDE           :2023, 2026
    section Agentes
    4 Herramientas y primeros agentes :2023, 2026
    5 Modo agente en el editor :2024, 2027
    6 Agentes de terminal      :2025, 2027
    7 Asíncronos y en la nube  :2025, 2027
    section Entorno
    8 Harness y personalización :2025, 2027
    9 Orquestación multiagente :2026, 2027
```

## Etapas

### 1. Autocompletado en el editor (2021–2023)

El editor sugiere la continuación de lo que se escribe. Sin contexto del proyecto y sin forma de pedir algo en lenguaje natural, de ahí que la siguiente etapa fuera un chat.

- GitHub Copilot, *technical preview*: 29 jun 2021 ([fuente](https://github.blog/2021-06-29-introducing-github-copilot-ai-pair-programmer/), solo búsqueda).
- GitHub Copilot, disponibilidad general para desarrolladores individuales: 21 jun 2022 ([fuente](https://github.blog/2022-06-21-github-copilot-is-generally-available-to-all-developers/)).

### 2. Chat y prompts (2022–2024)

Se conversa con un modelo en el navegador: se pega código, se describe el problema y se copia la respuesta de vuelta al editor. Fuerte en explicar, generar fragmentos y depurar; débil porque el modelo no ve el proyecto y todo el contexto lo lleva la persona a mano.

- ChatGPT: 30 nov 2022 ([fuente](https://openai.com/index/chatgpt/)).
- GPT-4: 14 mar 2023 ([fuente](https://openai.com/index/gpt-4/)).

### 3. Chat integrado en el IDE (2023–2025)

El chat se mueve al editor y trabaja con el código abierto, sin copiar y pegar.

- GitHub Copilot Chat, anuncio en *technical preview*: 22 mar 2023 ([fuente](https://github.blog/2023-03-22-github-copilot-x-the-ai-powered-developer-experience/)). Disponibilidad general: 29 dic 2023 ([fuente](https://github.blog/2023-12-29-github-copilot-chat-now-generally-available-for-organizations-and-individuals/), solo búsqueda).
- Cursor, editor con IA: ya existía y tenía decenas de miles de usuarios en oct 2023 ([fuente](https://techcrunch.com/2023/10/11/anysphere-raises-8m-from-openai-to-build-an-ai-powered-ide)). **La fecha de su primera versión no está confirmada.**

### 4. Herramientas y primeros agentes (2023–2025)

El modelo puede invocar funciones y servicios en lugar de limitarse a generar texto. Aparecen los primeros intentos de «ingeniero de software IA» y se formaliza la diferencia entre *workflows* (el código fija los pasos) y *agents* (el modelo decide). Quedaba un problema: cada integración se hacía a mano, herramienta por herramienta, lo que motivó un protocolo común.

- *Function calling* en la API de OpenAI: 13 jun 2023 ([fuente](https://openai.com/index/function-calling-and-other-api-updates/)).
- Devin, presentado como primer ingeniero de software IA: 12 mar 2024 ([fuente](https://cognition.ai/blog/introducing-devin), solo búsqueda). Sus afirmaciones fueron discutidas.
- Model Context Protocol (MCP), anunciado por Anthropic: 25 nov 2024 ([fuente](https://www.anthropic.com/news/model-context-protocol)).
- *Building effective agents*, Anthropic: 19 dic 2024 ([fuente](https://www.anthropic.com/research/building-effective-agents)).

### 5. Modo agente en el editor (2024–2026)

El agente vive en el IDE: edita varios ficheros, ejecuta comandos y corrige a partir de los errores, en lugar de proponer un solo cambio.

- Windsurf Cascade: 13 nov 2024 ([fuente](https://devin.ai/blog/windsurf-launch)).
- GitHub Copilot, *agent mode* en VS Code Insiders: 6 feb 2025 ([fuente](https://github.blog/news-insights/product-news/github-copilot-the-agent-awakens/)); en VS Code estable: 24 feb 2025 ([fuente](https://github.blog/2025-02-24-github-copilot-agent-mode-activated/), solo búsqueda); para todos los desarrolladores e IDEs: 19 may 2025 ([fuente](https://developer.microsoft.com/blog/agent-mode-for-every-developer/), solo búsqueda).
- Cursor: el agente pasó a ser el modo por defecto en la versión 0.46, el 19 feb 2025 según el *changelog* ([fuente](https://cursor.com/changelog/0-46-x), solo búsqueda). Una versión temprana del agente es anterior, **sin fecha confirmada**.

### 6. Agentes de terminal (2025–en curso)

El agente se ejecuta en la terminal, con el repositorio como entorno, y el editor pasa a ser un apoyo. La persona deja de escribir la mayor parte del código y pasa a dirigir y revisar. En la cultura del sector aparece entonces el *vibe coding*, programar pidiendo y aceptando sin revisar con detalle.

- Claude Code, *research preview*: 24 feb 2025 ([fuente](https://www.anthropic.com/news/claude-3-7-sonnet)); disponibilidad general: 22 may 2025 ([fuente](https://www.anthropic.com/news/claude-4)).
- Término *vibe coding*, de Andrej Karpathy: 2 feb 2025. **Fecha tomada de fuentes secundarias**: la publicación original no se pudo consultar.

### 7. Agentes asíncronos y en la nube (2025–en curso)

La tarea se entrega a un agente que trabaja por su cuenta, en la nube o en segundo plano, y devuelve un resultado para revisar, normalmente un *pull request*. Permite lanzar varias tareas a la vez.

- GitHub Copilot *coding agent*, *public preview*: 19 may 2025 ([fuente](https://github.blog/changelog/2025-05-19-github-copilot-coding-agent-in-public-preview/), solo búsqueda). Se había anticipado el 6 feb 2025 como Project Padawan.
- App Codex de OpenAI para macOS, pensada para varios agentes en paralelo: 2 feb 2026 ([fuente](https://openai.com/index/introducing-the-codex-app/), solo búsqueda).
- Claude y Codex como agentes dentro de GitHub, *public preview*: 4 feb 2026 ([fuente](https://github.blog/changelog/2026-02-04-claude-and-codex-are-now-available-in-public-preview-on-github/), solo búsqueda).

### 8. Harness y personalización (2025–en curso)

Con modelos ya capaces, la diferencia la marca lo que los rodea: instrucciones persistentes, permisos, skills, subagentes, hooks y la gestión del contexto. Se habla de *context engineering* y se estandarizan piezas como AGENTS.md, MCP y las skills.

- AGENTS.md como convención abierta: **fecha de anuncio no confirmada**, con evidencia de ago 2025 ([Factory](https://factory.com/agents-md), 19 ago 2025; [InfoQ](https://infoq.com/news/2025/08/agents-md/), 27 ago 2025).
- Claude Code SDK renombrado a Claude Agent SDK: 29 sep 2025 ([fuente](https://claude.com/blog/building-agents-with-the-claude-agent-sdk)).
- *Effective context engineering for AI agents*, Anthropic: 29 sep 2025 ([fuente](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)).
- Plugins de Claude Code, *public beta*: 9 oct 2025 ([fuente](https://claude.com/blog/claude-code-plugins)).
- Agent Skills: 16 oct 2025, y estándar abierto el 18 dic 2025 ([fuente](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)).
- AGENTS.md, MCP y goose pasan a la Agentic AI Foundation de la Linux Foundation: 9 dic 2025 ([fuente](https://openai.com/index/agentic-ai-foundation/)).
- Subagentes y hooks de Claude Code: hacia jul 2025. **Fechas tomadas de un agregador de terceros, sin confirmar con el *changelog* oficial.**

### 9. Orquestación de varios agentes (2026–en curso)

De un agente a varios coordinados, que trabajan en paralelo sobre partes distintas de un mismo objetivo. El desarrollador supervisa y resuelve conflictos en lugar de dirigir cada paso.

- *Agent teams* en Claude Code, *research preview*, con Claude Opus 4.6: 5 feb 2026 ([fuente](https://www.anthropic.com/news/claude-opus-4-6)).
- Cursor 3 con la *Agents Window* para ejecutar muchos agentes a la vez: 2 abr 2026 ([fuente](https://cursor.com/changelog/3-0), solo búsqueda).

## Lectura transversal

Criterio de este lab, no una fuente externa:

- **La unidad de trabajo crece:** de una línea (1) a un fragmento (2-3), a una tarea completa (4-6) y a un objetivo repartido entre agentes (7-9).
- **El papel de la persona cambia:** de escribir código, a revisarlo y, después, a dirigir y supervisar.
- **El cuello de botella se desplaza:** del modelo (¿sabe hacerlo?) al contexto y al entorno (¿tiene lo necesario y los límites correctos?). Por eso la etapa 8 es el centro de [componentes/](../componentes/README.md).
- Una fuente de opinión que describe la evolución en tres generaciones (autocompletado, agentes en el IDE desde 2024 y agentes en todo el ciclo desde 2025) es [TechRadar, 24 jul 2025](https://www.techradar.com/pro/the-three-generations-of-ai-coding-tools-and-what-to-expect-through-the-rest-of-2025), de un directivo de un fabricante del sector: tiene sesgo comercial.

## Qué no está confirmado

- Fecha de la primera versión de Cursor, de los hooks y los subagentes de Claude Code, del anuncio de AGENTS.md y del primer agente de Cursor.
- Tweet original de *vibe coding*: fuente primaria inaccesible.
- Las fuentes marcadas «solo búsqueda» se basan en el resultado de una búsqueda y no se abrió la página.
- Los hitos de 2026 de GitHub, Codex y Cursor están por contrastar con una segunda fuente.
- Los años de inicio y fin de cada etapa son estimaciones de este lab, no datos.

## Relacionado

- [Evolución del uso de IA](README.md) — índice de la carpeta y enfoque de la narrativa.
- [Tendencias](tendencias/README.md) — hacia dónde apuntan las etapas 6 a 9, planteado como hipótesis fechadas.
- [Componentes](../componentes/README.md) — las piezas que se describen en la etapa 8 (hooks, skills, subagentes, harness).
- [Glosario](../glosario/README.md) — definiciones de los términos que aparecen aquí.

<!-- retroenlaces:inicio -->
<!-- retroenlaces:fin -->

[← Volver a Evolución del uso de IA](README.md)
