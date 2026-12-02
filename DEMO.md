# DEMO — guion en vivo (≤15 min)

Host: Sho. Alumnos siguen en su copia del vault. Sin fecha acoplada al script: usa “hoy” del día de la clase.

## Setup (antes de empezar, 1 min)

- Vault abierto en Obsidian (recomendado) y/o Cursor.
- Plantillas en `_meta/templates/` visibles.
- Skill: `.cursor/skills/daily-capture/SKILL.md`.

---

## Checkpoint 1 — Abrir vault (≈2 min)

1. Mostrar la carpeta raíz del pack.
2. En Obsidian: *Open folder as vault*.
3. Abrir [[index]] → explicar que es la puerta de entrada.
4. Mencionar [[README]]: secretos fuera; Markdown plano.

**Listo cuando:** todos ven `index.md` y la estructura PARA.

---

## Checkpoint 2 — Crear daily (≈4 min)

1. Ir a `2 Areas/Daily/`.
2. Copiar `_meta/templates/daily.md` → `YYYY-MM-DD.md` (fecha de hoy).
3. Rellenar `## For future AI` en 2 frases.
4. En `## Focus` escribir una línea real del alumno (o del host en demo).
5. Comparar con el ejemplo ficticio [[2026-09-15]] (Alex Rivera) — mismo shape, otro contenido.

**Listo cuando:** existe la daily de hoy con frontmatter + `## For future AI`.

---

## Checkpoint 3 — Atomic con wikilink (≈4 min)

1. Crear nota en `Atomic Notes/` (desde `_meta/templates/atomic.md` o a mano).
2. Una sola idea. Ejemplo en vivo: título libre del alumno, o reusar el patrón de [[Hábito ancla matutino]].
3. Añadir wikilink a la daily de hoy: `[[YYYY-MM-DD]]`.
4. Desde la daily, link de vuelta al átomo en `## Ideas / captures`.
5. (Opcional) Link al proyecto si aplica — ver [[App de hábitos]].

**Listo cuando:** átomo ↔ daily están enlazados con `[[wikilinks]]`.

---

## Checkpoint 4 — Correr skill ejemplo `daily-capture` (≈4 min)

1. En Cursor, abrir el vault.
2. Invocar el skill `daily-capture` (slash menu / pegar instrucción del `SKILL.md`).
3. Dar una captura suelta, p. ej.: `Probar recordatorio a las 7:00 para el ancla`.
4. El agente debe:
   - Dejar rastro en `0 Inbox/` **o** inyectar directo en la daily de hoy
   - Enlazar con wikilink si menciona proyecto/átomo conocido
   - Respetar frontmatter y `## For future AI` (no inventar secretos)
5. Mostrar el diff en la daily.

**Listo cuando:** la captura aparece reflejada en Inbox y/o daily según el skill.

---

## Cierre (≈1 min)

- Recordar: secretos fuera.
- Dejar de tarea: una daily real + un átomo propio antes de la siguiente sesión.
- Apuntar a [[AGENTS]] si van a dejar que un agente escriba solo.

## Anti-patrones a señalar en vivo

- Pegar API keys en una nota.
- Daily sin `## For future AI`.
- Átomo sin link a nada (isla).
