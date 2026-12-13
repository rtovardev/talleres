# Agentes de IA con Pydantic AI

Material del taller práctico y de la charla técnica sobre cómo construir agentes en Python con Pydantic AI: herramientas como funciones, salidas tipadas y validadas con Pydantic, historial de mensajes y criterios de ingeniería para llevar un agente a producción.

## Dónde se dictó

| Fecha | Evento | Sede | Formato |
|---|---|---|---|
| 2026-09-24 | Taller FISC: construye agentes de IA con Pydantic AI | FISC · Universidad Tecnológica de Panamá (UTP) | Taller práctico de 2 horas |
| 2026-10-23 | PyCon Panamá 2026 — Agentes de IA con Pydantic AI: de cero a producción | Universidad del Istmo (UDI) | Charla técnica de 25 minutos |

## Qué incluye esta carpeta

| Archivo | Uso |
|---|---|
| [`Taller_Agentes_Pydantic_AI_FISC_2026.ipynb`](Taller_Agentes_Pydantic_AI_FISC_2026.ipynb) | Notebook ejecutable del taller en Google Colab (~40 minutos de recorrido base + extensiones opcionales). |
| [`brief-taller-fisc.pdf`](brief-taller-fisc.pdf) | Brief de cuatro páginas del taller: conceptos, comandos, proyecto final y opciones de práctica. |
| [`resumen.pdf`](resumen.pdf) | Mapa breve de conceptos y prácticas del taller. |
| [`Guia-de-la-charla-Agentes-de-IA-con-Pydantic-AI.pdf`](Guia-de-la-charla-Agentes-de-IA-con-Pydantic-AI.pdf) | Guía completa de la charla de PyCon Panamá 2026: informe de cada tema, código comentado línea por línea, glosario, cuatro pasos para practicar, cursos y lecturas sugeridas. |

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rtovardev/talleres/blob/main/agentes-pydantic-ai/Taller_Agentes_Pydantic_AI_FISC_2026.ipynb)

## Qué cubre el programa

- Distinguir agente, herramienta (`tool`), MCP, skill y memoria.
- Crear un `Agent`, registrar funciones con `@agent.tool_plain` / `@agent.tool`, validar salidas con `BaseModel` de Pydantic y continuar una conversación con historial de mensajes.
- Elegir entre un agente sencillo y un patrón de revisión (*writer/reviewer*) cuando existe un criterio verificable para medir la mejora.
- Llevar el agente a un proyecto local con un coding agent definiendo objetivo, entrada, contrato de salida, límites y casos difíciles.
- Qué cambia rumbo a producción (charla de PyCon): límites de uso, reintentos, trazas, revisión humana y pruebas.

> Una salida validada cumple un contrato de forma; no garantiza que el contenido sea verdadero ni que cada ejecución acierte. Para eso hacen falta pruebas, límites y revisión.

## Cómo correr el taller

Necesitas conocimientos básicos de Python, una cuenta de Google y una clave propia de Google AI Studio (sujeta a las cuotas de tu cuenta).

1. Abre el notebook con el botón de Colab y guarda una copia en tu Drive.
2. Guarda tu clave de Google AI Studio en **Colab Secrets** con el nombre `GOOGLE_API_KEY` y activa el acceso del notebook. No pegues la clave en una celda.
3. Ejecuta las celdas en orden. El recorrido principal dura unos 40 minutos e incluye extensiones opcionales (inspección de mensajes, límites de solicitudes, clasificador con herramienta local y ejemplo de *writer/reviewer*).
4. Usa [`brief-taller-fisc.pdf`](brief-taller-fisc.pdf) y [`resumen.pdf`](resumen.pdf) como referencia mientras armas un proyecto propio (extractor de acuerdos, asistente sobre una guía corta o clasificador de incidencias).
5. Para profundizar en el salto a producción, lee [`Guia-de-la-charla-Agentes-de-IA-con-Pydantic-AI.pdf`](Guia-de-la-charla-Agentes-de-IA-con-Pydantic-AI.pdf).

## Referencias oficiales

- [Documentación de Pydantic AI](https://pydantic.dev/docs/ai/overview/)
- [Patrones multiagente en Pydantic AI](https://pydantic.dev/docs/ai/guides/multi-agent-applications/)
- [Skill oficial de Pydantic AI para coding agents](https://pydantic.dev/docs/ai/overview/coding-agent-skills/)
- [Pydantic Evals](https://pydantic.dev/docs/ai/evals/evals/)

## Origen

Material consolidado desde los repositorios públicos originales:

- [`rtovardev/taller-agentes-pydantic-ai-fisc-2026`](https://github.com/rtovardev/taller-agentes-pydantic-ai-fisc-2026) (archivado)
- [`rtovardev/pydantic-pycon`](https://github.com/rtovardev/pydantic-pycon)

## Licencia

Código y notebook bajo [MIT](../LICENSE). Guías, brief, resumen y textos didácticos bajo [CC BY 4.0](../LICENSE-CONTENT) (esta licencia reemplaza el pie de «material para estudio personal» que figura en el PDF original del brief).
