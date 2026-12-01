---
titulo: Modelo, harness y agente
fecha-verificacion: 2026-12-01
fuente: diagrama propio, basado en el contenido de las notas que lo usan (cada una cita su fuente)
version: n/a
---

[AI Lab](../README.md) › [Diagramas](README.md) › Modelo, harness y agente

# Modelo, harness y agente

Un agente es un modelo rodeado de un harness que le deja actuar sobre un entorno.

```mermaid
flowchart LR
    subgraph Agente
        H[Harness<br/>instrucciones, herramientas, permisos y bucle]
        M[Modelo<br/>arquitectura + pesos]
        H -- contexto --> M
        M -- salida o petición de herramienta --> H
    end
    H -- acciones --> E[Entorno<br/>ficheros, comandos, servicios]
    E -- resultados --> H
```

El modelo solo produce salidas; el harness decide qué contexto recibe y ejecuta lo que el modelo pide.

## Relacionado

- [Qué es un modelo de IA](../fundamentos/modelo-de-ia.md) — distingue el modelo del agente.
- [Harness](../componentes/harness/README.md) — el componente que rodea al modelo.

<!-- retroenlaces:inicio -->
<!-- retroenlaces:fin -->

[← Volver a Diagramas](README.md)
