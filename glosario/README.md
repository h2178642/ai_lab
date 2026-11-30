---
titulo: Glosario
estado: borrador
fecha-verificacion: 2026-11-30
fuente: definiciones propias, sin referencias por decisión del proyecto
version: n/a
---

[AI Lab](../README.md) › Glosario

# Glosario

Documento único. Cada término tiene una definición de máximo dos líneas, con palabras propias y sin enlaces ni fuentes. Quien necesite el detalle lo encontrará en [fundamentos/](../fundamentos/README.md), [componentes/](../componentes/README.md) o [cursos/](../cursos/README.md).

Nombre: inglés primero y español entre paréntesis; sin paréntesis si es un nombre propio o es idéntico. Orden: alfabético por el nombre inglés, agrupado por letra inicial. † = traducción propuesta por este lab, no de uso establecido.

**Ir a:** [A](#a) · [C](#c) · [F](#f) · [G](#g) · [H](#h) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [R](#r) · [S](#s) · [T](#t)

## A

- **Agent (agente)** — Sistema en el que un modelo decide por sí mismo los pasos y el uso de herramientas para cumplir un objetivo.
- **Agent graph (grafo de agentes)** † — Flujo de trabajo modelado como nodos (pasos o agentes) y aristas (transiciones) que fijan cómo se orquestan.
- **Agent loop (bucle del agente)** † — Ciclo que repite un agente (reunir contexto, actuar y verificar el resultado) hasta completar la tarea.
- **Agent memory (memoria de agente)** † — Información que un agente conserva entre sesiones para no empezar de cero cada vez.
- **Agentic development (desarrollo agéntico)** † — Desarrollo de software en el que un agente lee código, ejecuta comandos y hace cambios, y la persona dirige y verifica.
- **Artificial intelligence, AI (inteligencia artificial, IA)** — Campo que construye sistemas capaces de tareas que normalmente exigen inteligencia humana, como percibir, razonar o aprender.

## C

- **Claude Code** — Herramienta de codificación agéntica de Anthropic que lee código, edita ficheros y ejecuta comandos desde la terminal, el IDE u otras interfaces.
- **CLAUDE.md** — Fichero Markdown de instrucciones persistentes, escrito por la persona, que Claude Code carga al inicio de cada sesión.
- **Computation graph (grafo de cómputo)** — Grafo dirigido de operaciones y variables que representa el cálculo de una red neuronal y permite entrenarla.

## F

- **Fine-tuning (ajuste fino)** — Seguir entrenando un modelo ya preentrenado con datos adicionales para que adopte los patrones de ese conjunto.

## G

- **Graph (grafo)** — Estructura de nodos y aristas. En IA tiene tres usos distintos: grafo de conocimiento, de agentes y de cómputo.

## H

- **Hallucination (alucinación)** — Texto que un modelo genera con apariencia fiable pero factualmente incorrecto o incoherente con el contexto dado.

## K

- **Knowledge graph (grafo de conocimiento)** — Conocimiento representado como grafo de entidades (nodos) y relaciones entre ellas (aristas).

## L

- **Large language model, LLM (modelo de lenguaje grande)** — Modelo de lenguaje con muchísimos parámetros, entrenado con grandes cantidades de texto, que genera texto, responde y resume.

## M

- **Machine learning (aprendizaje automático)** — Rama de la IA en la que un sistema mejora en una tarea a partir de datos, en lugar de seguir reglas escritas a mano.
- **Model (modelo)** — Programa entrenado con datos que, dada una entrada, produce una salida; aquí, normalmente un modelo de lenguaje como Claude.

## N

- **Neural network (red neuronal)** — Modelo de capas de unidades simples conectadas, cuyos pesos se ajustan con datos para aproximar una función.

## R

- **README.md** — Fichero Markdown en la raíz de un repositorio o carpeta que explica qué contiene y cómo usarlo, dirigido a personas.

## S

- **Skill** — Directorio con un SKILL.md que contiene instrucciones o un flujo de trabajo que Claude carga cuando la tarea lo requiere.
- **Spec-driven development, SDD (desarrollo guiado por especificaciones)** † — Trabajar escribiendo primero una especificación (qué y por qué) que guía el plan y la implementación y contra la que se valida.
- **Subagent (subagente)** — Asistente especializado con su propia ventana de contexto, instrucciones, herramientas y permisos, que devuelve un resumen al agente principal.

## T

- **Test-driven development, TDD (desarrollo guiado por pruebas)** — Escribir primero una prueba que falla, luego el código mínimo que la pasa y después refactorizar.
- **Token** — Unidad mínima de texto que procesa un modelo: una palabra, una subpalabra, un carácter o un byte.
