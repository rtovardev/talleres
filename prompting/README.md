# Prompting y diseño de agentes de IA

Taller práctico para pasar de prompts aislados a instrucciones verificables con rúbrica y construir un primer agente con herramientas reales.

## Dónde se dictó

| Fecha | Evento | Sede | Formato |
|---|---|---|---|
| 2026-06-13 | Taller de prompting y agentes | FISC · IEEE CS · Universidad Tecnológica de Panamá (UTP) | Taller práctico de 2 horas |

## Qué incluye esta carpeta

| Archivo | Uso |
|---|---|
| [`Taller_Prompting_Agentes_UTP.ipynb`](Taller_Prompting_Agentes_UTP.ipynb) | Notebook original de las prácticas del taller en Google Colab (OpenRouter, LangChain, Tavily y CrewAI). |
| [`brief-taller.pdf`](brief-taller.pdf) | Objetivo, temario, práctica, requisitos y siguiente paso. |
| [`resumen.pdf`](resumen.pdf) | Ideas principales y guía rápida de repaso. |

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rtovardev/talleres/blob/main/prompting/Taller_Prompting_Agentes_UTP.ipynb)

## Qué cubre el taller

- Anatomía de una instrucción útil: tarea, contexto, restricciones, formato de salida y criterio de calidad.
- Iteración y evaluación de respuestas con una rúbrica explícita.
- Herramientas, ciclo de un agente y casos donde conviene supervisión humana.
- Prácticas guiadas en Colab con OpenRouter, búsqueda web con Tavily, un primer agente con LangChain y coordinación de varios agentes.

## Cómo correrlo

1. Abre el notebook con el botón de Colab y guarda una copia en tu Drive.
2. Configura tus claves en **Colab Secrets** y habilita **Notebook access**:
   - `OPENROUTER_API_KEY` para las llamadas al modelo.
   - `TAVILY_API_KEY` para el ejercicio de búsqueda web.
3. No pegues las claves en una celda ni las subas a Git.
4. Ejecuta las celdas en orden y compara tus resultados con los criterios de [`resumen.pdf`](resumen.pdf).

## Origen

Material consolidado desde el repositorio público archivado [`rtovardev/taller-prompting-utp`](https://github.com/rtovardev/taller-prompting-utp).

## Licencia

Código y notebook bajo [MIT](../LICENSE). Textos y PDF didácticos bajo [CC BY 4.0](../LICENSE-CONTENT).
