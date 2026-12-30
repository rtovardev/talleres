# Talleres y charlas de IA

Material abierto de mis charlas y talleres sobre inteligencia artificial aplicada y agentes, organizados por tema en lugar de por evento.

Cada carpeta agrupa los notebooks, briefs, resúmenes y guías de un mismo programa junto con el registro de dónde y cuándo se dictó. Más contexto en [ricardotovar.vercel.app](https://ricardotovar.vercel.app).

## Ruta de aprendizaje

Los seis temas siguen una progresión de menor a mayor complejidad técnica:

1. **Entender** — qué hace y qué no hace un modelo, contexto, grounding, herramientas, skills y memoria ([`fundamentos-ia/`](fundamentos-ia/)).
2. **Pedir bien** — instrucciones verificables, evaluación con rúbrica y un primer agente con herramientas ([`prompting/`](prompting/)).
3. **Darle contexto** — pasar de chats aislados a un asistente personal con fuentes propias y revisión humana ([`de-chatbot-a-asistente/`](de-chatbot-a-asistente/)).
4. **Montar tu wiki personal** — construir un espacio de trabajo persistente con `AGENTS.md`, memoria en texto plano y skills usando `/wiki` de [`rtovardev/skills`](https://github.com/rtovardev/skills) ([`un-sistema-no-una-conversacion/`](un-sistema-no-una-conversacion/)).
5. **Programar agentes con Pydantic AI** — salidas tipadas y validadas, herramientas, historial y criterios para producción ([`agentes-pydantic-ai/`](agentes-pydantic-ai/)).
6. **Programar agentes con LangChain** — agente investigador con búsqueda web, streaming, memoria y salto del notebook a un proyecto local con `uv` ([`agentes-langchain/`](agentes-langchain/)).

## Índice de talleres

| Paso | Carpeta | Tema | Dónde se dictó | Práctica |
|---|---|---|---|---|
| 1 | [`fundamentos-ia/`](fundamentos-ia/) | Los fundamentos de la IA que no caducan | Congreso IEEE InnovaTech · UIP (2026-08-29) | [Abrir en Colab](https://colab.research.google.com/github/rtovardev/talleres/blob/main/fundamentos-ia/Practica_Fundamentos_IA_InnovaTech.ipynb) |
| 2 | [`prompting/`](prompting/) | Prompting y diseño de agentes de IA | FISC · IEEE CS · UTP (2026-06-13) | [Abrir en Colab](https://colab.research.google.com/github/rtovardev/talleres/blob/main/prompting/Taller_Prompting_Agentes_UTP.ipynb) |
| 3 | [`de-chatbot-a-asistente/`](de-chatbot-a-asistente/) | De chatbot a asistente personal | Delegaciones UPC (2026-07-29) y Universidad Continental (2026-08-25) · FISC · UTP | [Abrir en Colab](https://colab.research.google.com/github/rtovardev/talleres/blob/main/de-chatbot-a-asistente/Practica_Chatbot_Asistente_Personal.ipynb) |
| 4 | [`un-sistema-no-una-conversacion/`](un-sistema-no-una-conversacion/) | Un sistema, no una conversación | CONTECS · UTP (2026-10-19) | [Skills `rtovardev/skills`](https://github.com/rtovardev/skills) |
| 5 | [`agentes-pydantic-ai/`](agentes-pydantic-ai/) | Agentes de IA con Pydantic AI | FISC · UTP (2026-09-24) · PyCon Panamá 2026 · UDI (2026-10-23) | [Abrir en Colab](https://colab.research.google.com/github/rtovardev/talleres/blob/main/agentes-pydantic-ai/Taller_Agentes_Pydantic_AI_FISC_2026.ipynb) |
| 6 | [`agentes-langchain/`](agentes-langchain/) | Construye tu primer agente con LangChain | EurusConf 2026 (2026-06-27) | [Abrir en Colab](https://colab.research.google.com/github/rtovardev/talleres/blob/main/agentes-langchain/taller_langchain.ipynb) |

## Cómo usar los notebooks y Colabs

1. Entra en la carpeta del taller que te interese y haz clic en **Abrir en Colab** (o abre el archivo `.ipynb` en local con Jupyter).
2. En Google Colab, guarda una copia en tu Drive (**Archivo → Guardar una copia en Drive**) antes de editar o ejecutar celdas.
3. Si el taller usa una API externa (Google AI Studio, OpenRouter o Tavily), guarda tu clave en **Colab Secrets** o en variables de entorno locales. Nunca pegues claves dentro de una celda ni las subas a Git.
4. Revisa el `brief` y el `resumen` en PDF de cada carpeta para consultar los objetivos, requisitos y criterios de verificación.

## Repositorio de skills

- **[`rtovardev/skills`](https://github.com/rtovardev/skills)** (también en [skills.sh](https://skills.sh/rtovardev/skills)) — set de 9 skills abiertas en tres dominios —**wiki**, **productividad** y **git**— (`/wiki`, `document-work`, `align`, `/finish`, `recap-session`, `web-research`, `/tend-skills`, `git-start` y `git-ship`). Ya no hace falta clonar una plantilla completa aparte: se instala con `npx skills@latest add rtovardev/skills`.

## Licencia

Este repositorio usa licencia dual:

- **Código, notebooks (`.ipynb`) y ejemplos técnicos:** [MIT License](LICENSE). Puedes usarlos, modificarlos y distribuirlos conservando el aviso de copyright.
- **Guías, briefs, resúmenes, láminas, PDF y textos didácticos:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CONTENT). Puedes compartirlos y adaptarlos citando a **Ricardo Tovar** y enlazando a este repositorio.

Esta licencia dual rige todo el material publicado en este repositorio y reemplaza cualquier aviso anterior de «solo estudio personal» o «todos los derechos reservados» que pueda seguir impreso en el pie de PDF antiguos.

---

[Ricardo Tovar](https://ricardotovar.vercel.app) · [MART automations](https://martautomations.com) · [LinkedIn](https://www.linkedin.com/in/ricardotovar-ai) · [X](https://x.com/rtovardev) · [Instagram](https://www.instagram.com/ricardotovar.ai)
