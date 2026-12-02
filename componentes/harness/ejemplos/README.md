---
titulo: Ejemplos de harness
fecha-verificacion: 2026-12-01
fuente: n/a
version: n/a
---

[AI Lab](../../../README.md) › [Componentes](../../README.md) › [Harness](../README.md) › Ejemplos de harness

# Ejemplos de harness

Copias **saneadas y fechadas** de configuración real: instrucciones, agentes, subagentes, skills, hooks, comandos y `settings.json`.

## Estructura de un ejemplo

```
<ejemplo>/
├── README.md             qué demuestra, ruta de origen, fecha de la copia, qué se saneó
├── CLAUDE.ejemplo.md     instrucciones (globales o de proyecto)
└── dot-claude/           réplica de .claude/: settings.json, agents/, skills/, hooks/, commands/
```

## Cómo instalar un ejemplo

Copia su contenido a **otro** proyecto o a `~/.claude/`, renombrando `dot-claude/` a `.claude/` y `CLAUDE.ejemplo.md` a `CLAUDE.md`. No lo hagas dentro de este repositorio: se activaría sobre el lab.

## Antes de añadir un ejemplo

1. Revisa **cada fichero línea a línea**: secretos, tokens, rutas de usuario, correos, nombres de cliente.
2. Generaliza lo corporativo (estándares internos, nombres de organización).
3. Lee los scripts de hooks completos: ejecutan código.
4. Anota en su README la ruta de origen y la fecha. La copia es una foto: no se edita para corregir el original.
5. Nunca copies `settings.local.json` ni ficheros de credenciales.

## Relacionado

- [Ejemplos del Agent SDK](../../../herramientas/agent-sdk/ejemplos/README.md) — un ejemplo propio con la misma convención de `dot-claude/`, para usar agentes desde código.
