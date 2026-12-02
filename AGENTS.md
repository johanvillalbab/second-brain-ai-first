# AGENTS — reglas de escritura (vault alumno)

Manual genérico para agentes de IA que lean o escriban en este vault. Sin reglas de un dueño concreto: aplícalo a cualquier alumno.

## 0. Vault AI-first (no negociable)

Toda nota durable cumple:

1. **Autocontenida** — la nota explica qué / por qué / cuándo.
2. **`## For future AI`** — 2–3 frases justo después del frontmatter. Un agente decide en ~10 s si le importa.
3. **Frontmatter rico** — al menos `date`, `type`, `tags`, `ai-first: true`.
4. **`[[wikilinks]]`** — personas, proyectos, conceptos, decisiones. Si no existe la nota destino, crea stub o deja el link igual.
5. **Sin secretos** — credenciales, tokens, keys, contraseñas: fuera del vault. Nunca las inlines en una nota.

## 1. Frontmatter por tipo

```yaml
# daily
date: "YYYY-MM-DD"
type: daily
tags: [daily]
ai-first: true

# project
date: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
type: project
status: active   # active | planning | completed | archived | on-hold
tags: [project]
ai-first: true

# atomic / zettel
date: "YYYY-MM-DD"
type: zettel
tags: [zettel]
status: seedling  # seedling | growing | evergreen
ai-first: true
links: []
```

Plantillas: `_meta/templates/daily.md`, `project.md`, `atomic.md`.

## 2. Daily: inyección del día

Al crear o actualizar la daily de hoy:

- Ruta: `2 Areas/Daily/YYYY-MM-DD.md`
- Enlaza lo que pasó: proyectos tocados, átomos nuevos, decisiones.
- Capturas sueltas van primero a `0 Inbox/`; el skill `daily-capture` las mueve/enlaza a la daily.

## 3. No crear en aislamiento

| Creas… | También… |
|--------|----------|
| Nota atómica | Link desde la daily de hoy + proyecto relacionado si aplica |
| Proyecto | Link desde daily; opcional entrada en un MOC |
| Decisión | Sección `## Decisions` del proyecto + mención en daily |

## 4. Idioma y tono

- Cuerpo en el idioma del alumno (este pack: español).
- Frontmatter keys en inglés corto.
- Directo. Sin relleno corporativo.

## 5. Qué no hacer

- No inventar secretos ni pedir pegarlos en el vault.
- No copiar notas de otro vault personal a este pack.
- No borrar `_meta/templates/` sin reemplazo.
- No usar la daily como basurero eterno: procesa Inbox → daily → átomo/proyecto.

