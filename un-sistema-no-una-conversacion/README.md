# Un sistema, no una conversación

Taller teórico-práctico para pasar de chats sueltos a tu propia **wiki personal de IA**: un espacio de trabajo en texto plano con contexto (`AGENTS.md`), memoria persistente y skills reutilizables desde el que tu agente trabaja sobre tus archivos.

> **Evolución del taller:** en lugar de clonar un repositorio plantilla completo, hoy todo se configura directamente con una sola skill abierta de **[`rtovardev/skills`](https://github.com/rtovardev/skills)**: **`/wiki`** (te entrevista y arma tu wiki desde cero, adopta una carpeta de notas existente o la audita y poda cuando ya está activa).

## Dónde se dictó

| Fecha | Evento | Sede | Formato |
|---|---|---|---|
| 2026-10-19 | CONTECS 2026 | Universidad Tecnológica de Panamá (UTP) | Taller teórico-práctico de 2 horas, cada participante en su laptop |

## Requisitos

- Una laptop con un agente compatible con [Agent Skills](https://agentskills.io) y `AGENTS.md`: **Claude Code**, **Codex** u **OpenCode**.
- Node.js (para instalar el set de skills con `npx`).

## Qué cubre el taller

- Los seis saltos que llevaron de los primeros modelos a los agentes actuales: qué cambió y qué no.
- Qué es un modelo, por qué alucina, por qué desconoce hechos recientes y por qué no calcula de forma confiable.
- La ventana de contexto y la anatomía de una instrucción bien construida.
- Grounding: entregar fuentes propias y exigir respuestas trazables a esas fuentes.
- El ciclo del agente: recibir, decidir, usar una herramienta, observar e iterar.
- Las tres capas en texto plano de una wiki personal de IA:
  - **Contexto (`AGENTS.md`):** quién eres, en qué trabajas o estudias y cómo quieres que opere el agente.
  - **Memoria (`memory/`):** notas en Markdown con un índice que sobreviven al cerrar el chat.
  - **Skills (`.agents/skills/`):** instrucciones repetibles que se activan por su descripción.
- Verificación de una salida en tres capas: fuentes y hechos, supuestos y decisiones, y forma.

## Ruta práctica en tres pasos

### 1. Instalar el set de skills y montar (o mejorar) tu wiki

Crea una carpeta nueva —o abre la que ya usas— e instala el set de skills:

```bash
mkdir mi-wiki && cd mi-wiki
npx skills@latest add rtovardev/skills
```

Abre tu agente dentro de esa carpeta y ejecuta:

- **`/wiki`** (`$wiki` en Codex) — se adapta a lo que encuentra en la carpeta: si empiezas de cero, te entrevista, crea `AGENTS.md` y arma tu carpeta de memoria; si ya tienes notas o una wiki activa, la audita, detecta duplicados o notas desactualizadas y te propone mejoras o podas concretas sin sobrescribir lo que ya funciona.

### 2. Trabajar con método y sumar tus propias skills

Usa **`align`** → **`/finish`** → **`recap-session`** para delegar trabajos largos (informes, propuestas, investigación), **`study`** para montar un espacio de estudio con fuentes citadas y recall espaciado, **`document-work`** para guardar lo que vale la pena, y corre **`/tend-skills`** cada cierto tiempo para auditar qué skills usas realmente y cuáles conviene crear, unir o retirar.

### 3. Conectar herramientas externas con criterio de seguridad

Conecta tu calendario, correo o GitHub usando conectores nativos o MCP (por ejemplo con [Composio](https://composio.dev), siempre con tus claves en variables de entorno y nunca en archivos del repo).

## Seguridad básica

- Mantén activas las aprobaciones antes de enviar mensajes, escribir en servicios externos o borrar archivos.
- Nunca guardes contraseñas ni tokens dentro de tu wiki.
- Si respaldas tu wiki en GitHub, usa un repositorio **privado**.

## Siguiente paso

Cuando ya uses tu wiki a diario, puedes pasar a programar tus propios agentes en Python en [`agentes-pydantic-ai/`](../agentes-pydantic-ai/).

*(Nota histórica: la plantilla original usada el día de CONTECS 2026 sigue disponible como referencia en [`rtovardev/rtovar-aios`](https://github.com/rtovardev/rtovar-aios).)*

## Licencia

Guía bajo [CC BY 4.0](../LICENSE-CONTENT). Las skills de [`rtovardev/skills`](https://github.com/rtovardev/skills) usan licencia MIT.
