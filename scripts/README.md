---
titulo: Scripts
fecha-verificacion: 2026-12-01
fuente: n/a
version: n/a
---

[AI Lab](../README.md) › Scripts

# Scripts

Utilidades en TypeScript sobre Node. **Aún sin escribir.** Previstos, cada uno como tarea propia:

| Script | Función |
|---|---|
| Comprobar glosario | Verifica el orden alfabético, la agrupación por letra, que cada definición no pase de 2 líneas que no haya fuentes y que los enlaces solo apunten desde el nombre del término a una nota existente |
| Control de frescura | Lista documentos con `fecha-verificacion` de más de 90 días |
| Comprobar enlaces | Detecta enlaces rotos (incluidas anclas), documentos huérfanos sin enlace entrante desde el índice de su carpeta, y documentos sin sección `Relacionado` |
| Retroenlaces | Calcula quién enlaza a cada documento y escribe «Mencionado en» entre las marcas `<!-- retroenlaces:inicio -->` y `<!-- retroenlaces:fin -->` |
| Migas de pan | Comprueba que cada documento tiene su miga de pan y que coincide con su ruta |
| Comprobar estructura | Cada componente tiene `README.md` y `ejemplos/` |

Cuando existan, su comando se declara en la tabla *Comandos* de [CLAUDE.md](../CLAUDE.md).
