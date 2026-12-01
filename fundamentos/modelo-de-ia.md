---
titulo: Qué es un modelo de IA
fecha-verificacion: 2026-12-01
fuente: conocimiento general, sin contrastar con documentación oficial; se redacta a nivel de concepto, sin nombres de modelos ni cifras
version: n/a
---

[AI Lab](../README.md) › [Fundamentos](README.md) › Qué es un modelo de IA

# Qué es un modelo de IA

> **Sin contrastar.** Este documento explica el concepto con palabras propias y no cita una fuente oficial. Evita nombres de modelos, cifras y funciones de producto, que caducan. Antes de apoyarse en él para algo concreto, conviene contrastarlo con la documentación oficial.

## En una frase

Un **model (modelo)** de IA es un programa que no está escrito a mano regla a regla, sino que se ha **ajustado con datos** para producir una salida (un texto, una clasificación, una imagen) a partir de una entrada.

## De qué está hecho

Un modelo tiene dos partes:

- **Arquitectura:** la estructura de cálculo, es decir, cómo se conectan las operaciones. En los modelos actuales suele ser una **neural network (red neuronal)** de muchas capas.
- **Parámetros, o pesos:** los números que ocupan esa estructura. Son lo que el entrenamiento ajusta y lo que realmente «sabe» el modelo. Un modelo guardado es, en esencia, esa lista de números más la descripción de la arquitectura.

## Cómo se obtiene: el entrenamiento

El modelo parte de unos pesos sin significado y se ajusta con datos hasta que sus salidas se parecen a las deseadas. Para los modelos de lenguaje, el proceso suele tener fases:

1. **Pretraining (preentrenamiento)**: aprende patrones del lenguaje a partir de enormes cantidades de texto, prediciendo qué viene a continuación.
2. **Fine-tuning (ajuste fino)** y otras técnicas de ajuste posterior: se sigue entrenando con datos o señales más concretas para que siga instrucciones, mantenga un tono o evite ciertos comportamientos.

El entrenamiento es caro y ocurre **antes** de que nadie use el modelo.

## Cómo se usa: la inferencia

Usar un modelo ya entrenado se llama **inference (inferencia)**: se le da una entrada y genera una salida. En ese momento **los pesos no cambian**. El modelo no aprende de tu conversación; lo único que cambia entre una llamada y otra es lo que recibe como entrada, es decir, su [contexto](../glosario/README.md#c).

```mermaid
flowchart LR
    D[Datos] --> E[Entrenamiento]
    E --> M[Modelo: arquitectura + pesos]
    I[Entrada / contexto] --> M
    M --> S[Salida]
```

## Tipos de modelo

No hay una única clasificación. Dos ejes útiles:

- **Según lo que hacen con la entrada:** unos **predicen o clasifican** (¿es spam?, ¿qué probabilidad hay de…?) y otros **generan** contenido nuevo (texto, imagen, código).
- **Según los datos que manejan:** solo texto, solo imagen, o varias modalidades a la vez.

Un **large language model, LLM (modelo de lenguaje grande)** es un modelo generativo de texto con muchísimos parámetros. Claude pertenece a esta familia. Trabaja con **tokens**, no con palabras: trozos de texto en los que se divide la entrada.

## Qué un modelo no es

- **No es una base de datos.** No guarda hechos en un sitio al que consultar: tiene pesos que codifican patrones. Por eso puede equivocarse con apariencia fiable (alucinación).
- **No es un agente.** Un agente es un modelo dentro de un [harness](../componentes/harness/README.md) con herramientas, permisos y un bucle que le deja actuar. El modelo solo produce salidas.
- **No es determinista por defecto.** Con la misma entrada puede dar salidas distintas, porque la generación muestrea entre opciones probables; hay parámetros que lo regulan.
- **No es una persona ni «entiende» como una.** Se describe mejor por lo que hace (predecir la continuación más adecuada) y por dónde falla, que por analogías humanas.

## Relacionado

- [Glosario](../glosario/README.md#m) — la definición breve de *Model (modelo)* y de los términos de este documento.
- [Evolución del uso de IA para desarrolladores](../evolucion/uso-de-ia-para-desarrolladores.md) — cómo se ha pasado de usar un modelo en un chat a rodearlo de un harness y agentes.
- [Capacidades y limitaciones de la IA](../cursos/etapa1/ai-capabilities-and-limitations.md) — ficha del curso que profundiza en qué hacen bien y mal los modelos de lenguaje.
- [Harness](../componentes/harness/README.md) — lo que rodea a un modelo para convertirlo en agente.

<!-- retroenlaces:inicio -->
<!-- retroenlaces:fin -->

[← Volver a Fundamentos](README.md)
