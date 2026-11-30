---
titulo: Ruta de aprendizaje
estado: borrador
fecha-verificacion: 2026-11-30
fuente: plan de formación facilitado por el usuario; cursos verificados contra https://academy.claude.com/es/courses
version: catálogo consultado el 2026-11-30
---

[AI Lab](../README.md) › [Cursos](README.md) › Ruta de aprendizaje

# Ruta de aprendizaje

Qué cursos de Claude Academy corresponden a cada perfil y en qué etapa. El plan viene del usuario; los títulos, enlaces y duraciones están verificados contra el catálogo. Cada curso tiene su ficha con la estructura, y [Claude Code 101](etapa1/claude-code-101.md) tiene además el resumen de sus 12 lecciones.

## Perfiles

| Perfil | Para quién |
|---|---|
| Desarrollo | Quien programa en su día a día: analistas programadores, analistas funcionales y coordinadores que desarrollan |
| Funcional | Quien no programa: análisis funcional, datos y negocio |
| Gestión | Jefatura de proyecto |

## Etapa 1

Para Desarrollo son cinco cursos. En Funcional, *Claude Cowork* sustituye a los cursos más técnicos de Claude Code.

| Curso | Qué se aprende | Desarrollo | Funcional | Gestión |
|---|---|---|---|---|
| [Claude Code 101](etapa1/claude-code-101.md) | Uso de Claude Code en el flujo diario de desarrollo | ✔ | ✔ | ✔ |
| [Claude Code en acción](etapa1/claude-code-in-action.md) | Sesiones largas: guiarlo, configurarlo, automatizar y verificar su trabajo | ✔ | | |
| [Introducción a las Agent Skills](etapa1/introduction-to-agent-skills.md) | Crear, configurar y compartir skills | ✔ | | |
| [Introducción a los subagentes](etapa1/introduction-to-subagents.md) | Usar y crear subagentes | ✔ | | |
| [Capacidades y limitaciones de la IA](etapa1/ai-capabilities-and-limitations.md) | Cómo funciona la IA: qué hace bien y dónde falla | ✔ | ✔ | ✔ |
| [Introducción a Claude Cowork](etapa1/introduction-to-claude-cowork.md) | Delegar en Claude tareas con documentos y ficheros desde la aplicación de escritorio | | ✔ | |

## Etapa 2

Los dos primeros cursos son para todos los perfiles; quien haya terminado la etapa 1 puede ir adelantándolos.

| Curso | Qué se aprende | Desarrollo | Funcional | Gestión |
|---|---|---|---|---|
| [Claude 101](etapa2/claude-101.md) | Claude en el trabajo diario: conversaciones, proyectos y artifacts | ✔ | ✔ | ✔ |
| [AI Fluency: Marco y fundamentos](etapa2/ai-fluency-framework-foundations.md) | Trabajar con la IA de forma eficaz, responsable y segura | ✔ | ✔ | ✔ |
| [Claude Platform 101](etapa2/claude-platform-101.md) | La plataforma para desarrolladores: consola, modelos y claves de API | ✔ | | |
| [Desarrollando con la Claude API](etapa2/building-with-the-claude-api.md) | Integrar Claude en aplicaciones a través de la API | ✔ | | |
| [Introducción a Model Context Protocol](etapa2/introduction-to-model-context-protocol.md) | Conectar Claude con herramientas y datos mediante MCP | ✔ | | |
| [Uso de herramientas con la Messages API](etapa2/tool-use-with-the-messages-api.md) | Definir herramientas para que Claude las use desde la API | ✔ | | |
| [Introducción a las evaluaciones](etapa2/introduction-to-evals.md) | Medir la calidad de prompts y agentes con evaluaciones | ✔ | | |
| [AI Fluency para builders](etapa2/ai-fluency-for-builders.md) | Diseñar soluciones con IA sin necesidad de programar | | ✔ | |
| [El playbook de SDLC nativo de IA](etapa2/ai-native-sdlc-playbook.md) | Cómo cambia el ciclo de desarrollo cuando se trabaja con agentes | | | ✔ |
| [Construir equipos humano-agente efectivos](etapa2/building-effective-human-agent-teams.md) | Organizar equipos de personas y agentes | | | ✔ |

## Horas aproximadas por perfil

Suma de las duraciones del catálogo; el tiempo real depende de los ejercicios y de las prácticas.

| Perfil | Etapa 1 | Etapa 2 |
|---|---|---|
| Desarrollo | ≈ 7,5 h | ≈ 20,5 h (9 h son de *Desarrollando con la Claude API*) |
| Funcional | ≈ 7,3 h | ≈ 9,5 h |
| Gestión | ≈ 4,8 h | ≈ 8,8 h |

## Preparación específica y certificación

Además de los cursos de las dos etapas, para preparar el examen:

- [Model Context Protocol: Temas avanzados](preparacion-examen/model-context-protocol-advanced-topics.md): conviene mirar su aviso de vigencia respecto a la especificación de MCP.
- Itinerario de preparación **Developer – Foundations**: cinco módulos y unas 13 h en total: *MSO Foundations*; *Production-Grade Prompting, Agents & Tool Use*; *Claude Code, MCP & Integration*; *Production Engineering, Evals & Security*; y *Accelerators & IP Contribution*.

Los cursos de preparación y el examen están en el portal de partners de Anthropic, que no es público: no he podido verificar nada de esta sección. Los datos del examen son los que facilitó el usuario:

- Se hace en Pearson VUE, en inglés, y dura 120 minutos.
- Se aprueba con 720 puntos sobre 1.000.
- La certificación vale 12 meses y se puede renovar.

## Qué conviene saber

- **Las columnas de perfil se interpretaron:** al pegar el plan se perdió la posición de las marcas de cada fila, y las he reconstruido a partir de la posición de los huecos. Compruébalas contra el original.
- **Idioma:** el plan marca como «en inglés» seis cursos (*Claude Cowork*, *Uso de herramientas con la Messages API*, *Introducción a las evaluaciones*, *AI Fluency para builders*, *El playbook de SDLC* y *Construir equipos humano-agente*). Las páginas consultadas muestran un título y contenido en español y una versión en inglés. Puede que el plan sea anterior a la traducción, o que el vídeo siga en inglés; no se ha podido comprobar, porque no se vio ningún vídeo ni transcripción.
- **Títulos:** los del plan están en inglés y no siempre coinciden con el catálogo en español: *AI Fluency: Framework & Foundations* es *AI Fluency: Marco y fundamentos*, y *Building with the Claude API* es *Desarrollando con la Claude API*. Las fichas usan el título del catálogo en español y guardan el inglés en sus datos.
- **El plan se omite en lo que es interno** (plazos de cada etapa e instrucciones de acceso al portal de partners), por tratarse de logística de una organización.

## Relacionado

- [Cursos](README.md) — índice y estado de cada curso.
- [Uso de IA para desarrolladores](../evolucion/uso-de-ia-para-desarrolladores.md) — el contexto histórico del que parten los cursos de Claude Code y de agentes.
- [Componentes](../componentes/README.md) — las piezas que se estudian en los cursos de Claude Code (skills, subagentes, hooks, MCP).

<!-- retroenlaces:inicio -->
<!-- retroenlaces:fin -->

[← Volver a cursos](README.md)
