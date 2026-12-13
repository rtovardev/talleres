# Un sistema, no una conversación

Taller teórico-práctico para montar tu propio sistema operativo de IA (AIOS): un espacio de trabajo en texto plano con contexto, memoria y capacidades propias desde el que un agente opera sobre tus archivos.

La plantilla completa vive en su propio repositorio para que puedas copiarla con **Use this template**: **[`rtovardev/rtovar-aios`](https://github.com/rtovardev/rtovar-aios)**.

## Dónde se dictó

| Fecha | Evento | Sede | Formato |
|---|---|---|---|
| 2026-10-19 | CONTECS 2026 | Universidad Tecnológica de Panamá (UTP) | Taller teórico-práctico de 2 horas, cada participante en su laptop |

## Plantilla del taller

- **Repositorio plantilla:** [`https://github.com/rtovardev/rtovar-aios`](https://github.com/rtovardev/rtovar-aios)
- **Requisitos:** una laptop y [OpenCode](https://opencode.ai) (versión 1, de código abierto y gratuito). La plantilla sigue el estándar `AGENTS.md` y Agent Skills, así que también funciona con Codex y Claude Code.

## Qué cubre el taller

- Los seis saltos que llevaron de los primeros modelos a los agentes actuales: qué cambió y qué no.
- Qué es un modelo, por qué alucina, por qué desconoce hechos recientes y por qué no calcula de forma confiable.
- La ventana de contexto y la anatomía de una instrucción bien construida.
- Grounding: entregar fuentes propias y exigir respuestas trazables a esas fuentes.
- El ciclo del agente: recibir, decidir, usar una herramienta, observar e iterar.
- Las tres capas en texto plano de un sistema personal de IA:
  - **Contexto (`AGENTS.md`):** quién eres, qué estudias o trabajas y cómo quieres que opere el agente.
  - **Memoria (`memory/`):** notas en Markdown con un índice que sobreviven al cerrar el chat.
  - **Capacidades (`.agents/skills/`):** instrucciones repetibles que se activan por su descripción.
- Verificación de una salida en tres capas: fuentes y hechos, supuestos y decisiones, y forma.

## Ruta práctica en tres pasos

### 1. Montar tu AIOS y auditarlo

Instala OpenCode (v1.19.3) y clona la plantilla (o crea tu copia privada en GitHub con **Use this template**):

```bash
git clone https://github.com/rtovardev/rtovar-aios.git mi-sistema
cd mi-sistema
opencode
```

Dentro de OpenCode, ejecuta:

1. `/conoceme` — el agente te entrevista una pregunta a la vez, llena tu `AGENTS.md`, organiza tus carpetas y crea la primera nota en `memory/`.
2. `/audit` — revisa tu espacio, te da un puntaje sobre 100 y propone tres mejoras concretas. Aplica al menos una y vuelve a correrlo.

### 2. Escribir tu propia skill

Usa `/crear-skill` (o crea una carpeta dentro de `.agents/skills/`) para convertir una tarea que repites en una capacidad reutilizable, y comprueba en vivo por qué la **descripción** —y no el nombre— es lo que dispara la skill cuando pides la tarea en lenguaje natural.

### 3. Conectar herramientas externas y publicar algo real

Usa `/conectar` para vincular herramientas externas (calendario, correo o GitHub) mediante [Composio](https://composio.dev) con tu clave en la variable de entorno `COMPOSIO_CONSUMER_KEY` (nunca en archivos del repo), y prueba cerrar un flujo completo publicando una página web desde tu propio AIOS.

## Seguridad básica

- Mantén activas las aprobaciones de `opencode.json` para editar archivos, correr comandos o invocar herramientas externas.
- Lee el nombre de cada acción externa antes de aprobarla (`SEND`, `CREATE`, `UPDATE`, `DELETE`).
- Si respaldas tu sistema personal en GitHub, usa un repositorio **privado**.

## Siguiente paso

Cuando ya uses tu sistema a diario, puedes sumar skills reutilizables desde [`rtovardev/skills`](https://github.com/rtovardev/skills) o pasar a programar tus propios agentes en Python en [`agentes-pydantic-ai/`](../agentes-pydantic-ai/).

## Licencia

Guía bajo [CC BY 4.0](../LICENSE-CONTENT). La plantilla [`rtovardev/rtovar-aios`](https://github.com/rtovardev/rtovar-aios) usa licencia MIT.
