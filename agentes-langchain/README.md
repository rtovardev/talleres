# Construye tu primer agente de IA con LangChain

Taller práctico para construir un agente investigador con LangChain entendiendo el ciclo de ejecución, herramientas de búsqueda web, streaming, memoria, salida estructurada y el paso del notebook a un proyecto local en Python con `uv`.

## Dónde se dictó

| Fecha | Evento | Sede | Formato |
|---|---|---|---|
| 2026-06-27 | EurusConf 2026 · Python Edition | EurusConf | Taller práctico con laptops |

## Qué incluye esta carpeta

| Archivo | Uso |
|---|---|
| [`taller_langchain.ipynb`](taller_langchain.ipynb) | Notebook de la Parte 1 en Google Colab: agente investigador paso a paso. |
| [`brief-taller.pdf`](brief-taller.pdf) | Objetivo, temario, práctica, requisitos y siguiente paso. |
| [`resumen.pdf`](resumen.pdf) | Ideas principales y guía rápida de repaso. |

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rtovardev/talleres/blob/main/agentes-langchain/taller_langchain.ipynb)

## Qué cubre el taller

- Modelo, herramienta (`@tool`) y ciclo de ejecución de un agente.
- `create_agent` en LangChain y su relación con LangGraph.
- Búsqueda web en vivo con Tavily, streaming, memoria de conversación y salida estructurada.
- Transición del notebook a un proyecto local ordenado con `uv` y `src/`.

## Cómo correrlo

### Parte 1 — En Google Colab

1. Abre el notebook con el botón de Colab y guarda una copia en tu Drive.
2. Ten a mano tus claves propias de Google AI Studio (`GOOGLE_API_KEY`, o `OPENROUTER_API_KEY` si cambias de proveedor) y de [Tavily](https://app.tavily.com) (`TAVILY_API_KEY`). El notebook las solicita por entrada oculta o variables de entorno; no las guardes en celdas ni las subas a Git.
3. Ejecuta las celdas en orden y verifica los resultados con [`resumen.pdf`](resumen.pdf).

### Parte 2 — Del notebook a un proyecto local

Para llevar el mismo agente a un proyecto reproducible en tu equipo:

1. Crea una carpeta vacía y ejecuta `uv init`.
2. Añade las dependencias del notebook con `uv add`.
3. Separa el código en módulos dentro de `src/agente/`:
   - `prompts.py` — el `system_prompt`.
   - `tools.py` — las funciones decoradas con `@tool`.
   - `agent.py` — construcción del agente (`create_agent`).
4. Crea un `main.py` que invoque el agente con una pregunta conocida.
5. Carga las claves desde variables de entorno (`.env` fuera de Git).
6. Prueba una pregunta normal y una ambigua, y anota qué esperabas frente a lo que respondió el agente.

Ideas para extenderlo: sumar lectura de una página web, conectar un servicio de tareas con permiso explícito o consultar una API pública de datos en vivo. Empieza con una sola herramienta y un caso de aceptación verificable.

## Origen

Material consolidado desde el repositorio público archivado [`rtovardev/taller-langchain-agentes`](https://github.com/rtovardev/taller-langchain-agentes).

## Licencia

Código y notebook bajo [MIT](../LICENSE). Textos y PDF didácticos bajo [CC BY 4.0](../LICENSE-CONTENT).
