---
name: daily-capture
description: >-
  Captura una idea suelta del alumno: la deja en 0 Inbox y/o la inyecta en la
  daily de hoy (2 Areas/Daily/YYYY-MM-DD.md) con wikilinks. Usar cuando el
  usuario diga "captura", "inbox", "apúntalo en el daily", o pegue una nota
  rápida sin clasificar.
---

# daily-capture

Flujo: **capture → Inbox → daily note**.

## Cuándo

- El alumno dicta o pega un pensamiento corto.
- Quiere no perder algo ahora y clasificar después.
- Menciona “inbox”, “captura”, “daily”, “apúntalo”.

## Pasos

1. **Leer contexto mínimo**
   - Si existe `AGENTS.md`, respeta frontmatter, `## For future AI`, wikilinks, sin secretos.
   - Identifica la fecha de hoy como `YYYY-MM-DD` (zona del alumno si la dice; si no, fecha local del entorno).

2. **Escribir captura en Inbox**
   - Crea `0 Inbox/YYYY-MM-DD-HHMM-slug.md` (slug corto desde las primeras palabras).
   - Frontmatter:
     ```yaml
     ---
     date: "YYYY-MM-DD"
     type: inbox
     tags: [inbox, capture]
     ai-first: true
     ---
     ```
   - `## For future AI`: una frase — qué se capturó y que aún no está clasificado.
   - Cuerpo: el texto del alumno, sin adornar.
   - Si menciona un proyecto o átomo conocido, añade `[[wikilink]]`.

3. **Inyectar en la daily**
   - Ruta: `2 Areas/Daily/YYYY-MM-DD.md`.
   - Si no existe: créala desde `_meta/templates/daily.md` (sustituye la fecha).
   - En `## Ideas / captures`, añade una viñeta con wikilink al archivo de Inbox y/o resumen de una línea.
   - Si la captura nombra un proyecto (p. ej. `[[App de hábitos]]`), menciónalo también en `## Work` solo si el alumno dijo que trabajó en ello; si no, déjalo en Ideas.

4. **No hacer**
   - No pedir ni guardar secretos, tokens, keys.
   - No archivar ni borrar otras notas.
   - No inventar proyectos: si el nombre no existe, usa texto plano o crea stub solo si el alumno lo pide.
   - No rellenar secciones Focus/Decisions con inventados.

5. **Cierre**
   - Reporta rutas tocadas (Inbox + daily).
   - Pregunta en una línea si quiere promover la captura a `Atomic Notes/` ahora (opcional; no lo hagas solo).

## Ejemplo

Entrada del alumno:

> Probar recordatorio a las 7:00 para el ancla en la app de hábitos

Salida esperada:

- `0 Inbox/2026-09-15-1905-recordatorio-7am.md` (fecha/hora según el momento real)
- Viñeta en daily → `## Ideas / captures` con link a Inbox y `[[App de hábitos]]` si ese proyecto existe en el vault
