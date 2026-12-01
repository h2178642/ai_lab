# CLAUDE.md — AI Lab

Laboratorio personal de aprendizaje y documentación sobre IA, centrado en la tecnología de Anthropic: resúmenes de sus cursos de formación, estándares, herramientas, ejemplos y experimentos.

## Módulo de stack

Este proyecto **no sigue el estándar AMAP** ni tiene skill de stack que invocar: es un repositorio de documentación con ejemplos en TypeScript. Si algún ejemplo reproduce un proyecto AMAP, va generalizado (ver *Restricciones*).

Si despachas un subagente que va a escribir contenido aquí, pásale en el prompt las reglas de *Contenido* y *Restricciones*: no ve lo que has leído.

## Comandos

Todavía no hay ninguno. Los scripts de `scripts/` (TypeScript sobre Node) se declararán aquí cuando existan: control de frescura, comprobación de enlaces y comprobación del glosario. No inventes un comando de verificación mientras no esté en esta tabla.

## Estructura

```
fundamentos/          conceptos generales de IA y LLMs
evolucion/            cómo ha cambiado el uso de IA: de chat y prompts al harness actual
  tendencias/         hacia dónde va
cursos/               resúmenes de cursos de Anthropic: cursos/<etapa>/<curso>.md
estandares/           MCP, Agent Skills, OWASP LLM, NIST AI RMF, AI Act
herramientas/         los productos y su uso concreto
  claude-api/         API, tool use, caching, modelos
  claude-code/        CLI, instalación, settings
  agent-sdk/          Agent SDK
componentes/          piezas con las que se construye un sistema
  <componente>/       README.md + documentos por tema + ejemplos/
  harness/ejemplos/   copias saneadas de configuración real
glosario/             documento único: términos por letra, definiciones de máximo 2 líneas
experimentos/         NNN-slug/: hipótesis, método, resultado, conclusión
diagramas/            fuentes Mermaid reutilizables
novedades/            registro cronológico de cambios de Anthropic
referencias/          enlaces oficiales y bibliografía
_meta/plantillas/     plantillas para escribir en el lab
scripts/              utilidades TypeScript/Node
specs/                specs y planes del flujo SDD
```

Reparto entre carpetas: el **concepto y sus ejemplos** viven en `componentes/`; lo **específico del producto** (dónde se configura, flags) en `herramientas/` (`claude-code/`, `claude-api/`...). Cada uno enlaza al otro y no repite contenido.

## Contenido

- **Idioma:** español, con los términos técnicos en inglés (*prompt*, *tool use*, *hook*).
- **Frontmatter obligatorio** en cada documento: `titulo`, `fecha-verificacion`, `fuente`, `version` (modelo o herramienta a la que se refiere). Plantillas en `_meta/plantillas/`.
- **Los datos de IA caducan.** Un dato sin `fecha-verificacion` es desinformación. Nombres de modelos, funciones de Claude Code y precios se contrastan con la documentación oficial antes de afirmarlos; no se escriben de memoria. Lo no contrastado se marca como tal en el propio texto.
- **Resúmenes de cursos con palabras propias, nunca copiados**, y con la URL oficial del curso como fuente.
- **Una sola copia de cada cosa.** Los cursos viven solo en `cursos/<etapa>/<curso>.md`; las demás carpetas enlazan. Igual con los ficheros de harness: la copia real está en `componentes/harness/ejemplos/`.
- **Glosario: un único documento, `glosario/README.md`, sin fuentes.** Una entrada por término con una definición de **máximo 2 líneas** (unos 200 caracteres), con palabras propias y atemporal: sin cifras, precios ni funciones de producto que caduquen. Sin fuentes, secciones `Relacionado` ni retroenlaces, y sin una nota por término. Único enlace permitido: el del nombre del término a la nota del proyecto que lo desarrolla (`componentes/`, `herramientas/`, `evolucion/`...), y solo si esa nota existe; un término sin nota va sin enlace. Se mantiene en el mismo cambio: al añadir un término cuya nota ya existe, o al crear una nota sobre un término que ya está en el glosario, se enlaza (y si la nota se elimina o renombra, se actualiza el enlace). Lo que necesite desarrollo o fuentes va en `fundamentos/`, `componentes/` o `cursos/`. Orden alfabético por el nombre inglés, agrupado por letra inicial (puntuación como espacio, Ñ tras N); se mantiene a mano mientras no exista un script de comprobación.
- **Nombre de un término: inglés correcto primero, español entre paréntesis.** Formato `Nombre inglés (nombre español)`, y si hay sigla, `Nombre inglés, SIGLA (nombre español)`: *Hallucination (alucinación)*, *Large language model, LLM (modelo de lenguaje grande)*, *Artificial intelligence, AI (inteligencia artificial, IA)* (si la sigla española difiere, va dentro del paréntesis). Se aplica **siempre** que se muestre el nombre como término: la entrada del glosario y la primera mención en cualquier documento. Reglas:
  - El nombre inglés se escribe como lo escribe la documentación oficial (`CLAUDE.md`, `Claude Code`, `README.md`, *fine-tuning*), no como lo escribió quien lo pidió.
  - **Nombre propio o idéntico en español → sin paréntesis** (`Claude Code`, `CLAUDE.md`, *token*). No se inventa una traducción que nadie usa.
  - Si la traducción española no es de uso establecido, se marca con `†` en el glosario (la nota al pie lo explica) hasta contrastarla; no se presenta como oficial.
  - Fuera del glosario, tras la primera mención basta el nombre inglés.
- **Diagramas:** Mermaid, y se usan siempre que aclaren más que el texto, sobre todo para **flujos** (secuencias, ciclos, decisiones, ciclos de vida). Al redactar o revisar una nota se valora si hay un flujo que merezca diagrama; no se añaden por decorar.
  - Si solo sirve en un documento, va en línea en ese documento.
  - Si puede servir en más de una nota, vive en `diagramas/<slug>.md` (un fichero por diagrama, con frontmatter, miga, el bloque `mermaid`, una línea de qué muestra y `Relacionado` con las notas que lo usan) y se añade al índice de `diagramas/`.
  - Markdown no permite incluir un fichero dentro de otro, así que las notas **enlazan** el diagrama (`[Diagrama: …](../diagramas/<slug>.md)`). Solo si es corto y aporta verlo sin salir de la nota, se copia el bloque debajo de un comentario `<!-- fuente: ../diagramas/<slug>.md -->`; la copia no se edita y manda el original.
- Los componentes se crean con su `README.md` mínimo; no se añaden carpetas que nadie vaya a llenar.

## Navegación y enlaces

El repositorio se lee en GitHub, así que la navegación debe funcionar ahí. Reglas:

- **Solo enlaces relativos de Markdown con la extensión** (`../hooks/README.md`, `hook.md`). Nunca `[[wikilinks]]` (GitHub no los renderiza), ni URL absolutas al propio repo (se rompen al cambiar de rama o de fork). Las anclas siguen las de GitHub (`#guía-de-decisión`).
- **Miga de pan** al principio de cada documento (tras el frontmatter): `[AI Lab](../README.md) › [Componentes](README.md) › Hooks`. En los `README.md` ya está insertada; en un documento nuevo se pone al crearlo. Las plantillas de `_meta/plantillas/` la incluyen.
- **Cada carpeta tiene un `README.md` que es su índice**: enlaza a todo lo que contiene. Un documento nuevo se añade a ese índice en el mismo cambio.
- **Sección `Relacionado` obligatoria** en cada documento (salvo el glosario, que no lleva referencias), con una línea de motivo por enlace (no solo la lista de enlaces). Es la **única fuente de verdad** de las relaciones: no se duplican en el frontmatter, donde divergirían.
- **Reciprocidad:** si A enlaza a B por una relación de pares, B enlaza a A. Cuando exista el script, calculará y escribirá los retroenlaces («Mencionado en») entre marcas `<!-- retroenlaces:inicio -->` y `<!-- retroenlaces:fin -->`; nada de editar a mano lo que haya entre ellas.
- **Secuencias** (módulos de un curso, etapas de `evolucion/`): al pie, `← Anterior · Índice · Siguiente →`.
- **Sin huérfanos:** todo documento debe tener al menos un enlace entrante desde el índice de su carpeta. Un documento sin enlaces entrantes no existe para quien navega.
- **Cursos ↔ temas:** los resúmenes viven en `cursos/<etapa>/<curso>.md`; los componentes enlazan a ellos, y cada curso enlaza de vuelta a lo que cubre.

## Artefactos

- **Specs y planes:** `specs/` — `NNN-<slug>-spec.md` y `NNN-<slug>-plan.md`. Nunca en `docs/superpowers/specs/`.
- **Experimentos:** `experimentos/NNN-<slug>/` con la plantilla `_meta/plantillas/experimento.md`.
- **Código de ejemplos:** TypeScript, autocontenido, con su propio `README.md`.

## Restricciones de este repositorio

- **Ningún secreto en el repo** (claves de API, tokens, credenciales de MCP). Los ejemplos usan variables de entorno. Un ejemplo que gaste tokens lo avisa en su README.
- **Los ejemplos no se activan dentro del lab.** Un `.claude/` o un `CLAUDE.md` anidado puede cargarse al trabajar en esa carpeta, y un hook se ejecutaría de verdad. Por eso los ejemplos usan `dot-claude/` y `CLAUDE.ejemplo.md`, con instrucciones de instalación (copiar y renombrar) en su README.
- **No ejecutar hooks ni scripts de `componentes/*/ejemplos/`:** son material didáctico, no del lab, y no están revisados para correr aquí.
- **Las copias de harness son fotos fechadas y saneadas.** Cada README indica la ruta de origen y la fecha. Ningún fichero se copia sin revisarlo línea a línea (secretos, rutas de usuario, correos, contenido corporativo). Nunca se edita la copia para "arreglar" el original. El contenido de AMAP y del Gobierno de Cantabria se generaliza antes de entrar.
- `.claude/` de este repo (cuando exista) es configuración **activa** del lab, no material didáctico.

## Deuda conocida

Verificado el 2026-11-30. Repositorio recién creado: estructura y READMEs mínimos, sin contenido real.

| Tema | Estado | Dónde |
|---|---|---|
| Cursos de Claude Academy: 1 resumido y 17 en esquema (lecciones sin leer; el itinerario Developer – Foundations, sin verificar) | Pendiente de leer y resumir | `cursos/README.md` |
| Scripts (frescura, enlaces, glosario) | Sin escribir | `scripts/README.md` |
| Escaneo de secretos antes de commitear | Sin configurar | `.gitignore` solo cubre nombres de fichero |
| Skills propias del lab (`.claude/skills/`) | Sin crear | — |
