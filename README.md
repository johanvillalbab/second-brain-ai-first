# Second Brain AI-first — plantilla alumno

Pack de vault para la masterclass de Interface School. Markdown plano; Obsidian recomendado. Sirve igual en Cursor u otro editor con agentes.

## Cómo abrir el vault

1. Descomprime el zip (o clona/copia esta carpeta).
2. En Obsidian: *Open folder as vault* → apunta a esta carpeta.
3. En Cursor: *Open Folder* → misma carpeta. El skill de ejemplo vive en `.cursor/skills/daily-capture/`.

No hace falta plugin raro para el día 1. Wikilinks `[[así]]` funcionan en Obsidian; en Cursor el agente los lee igual.

## Día 1 — qué hacer

1. Lee [[index]] (puerta de entrada).
2. Lee [[AGENTS]] (reglas para cuando uses un agente de IA).
3. Crea tu daily de hoy en `2 Areas/Daily/YYYY-MM-DD.md` (copia `_meta/templates/daily.md`).
4. Mira los ejemplos ficticios:
   - `2 Areas/Daily/2026-09-15.md`
   - `Atomic Notes/Hábito ancla matutino.md`
   - `1 Projects/App de hábitos.md`
5. Prueba el skill `daily-capture` (ver [[DEMO]]).

## Qué no tocar (al inicio)

- `_meta/templates/` — son plantillas; edítalas solo si sabes por qué.
- `.cursor/skills/` — skills de agente; cámbialos cuando quieras extender el sistema.
- Los ejemplos ficticios (Alex Rivera / App de hábitos): déjalos o bórralos; no son tuyos.

## Reglas duras

### (a) Secretos fuera del vault

Credenciales, tokens, API keys, contraseñas: **fuera** de este vault.  
El vault puede terminar en git, sync o compartirse.

### (b) Export / agnóstico

Todo es Markdown plano. Obsidian es la UI recomendada; no dependes de su base de datos. Puedes abrir las mismas notas en Cursor, VS Code, iA Writer, etc.

## Estructura (PARA + overlay AI-first)

```
0 Inbox/          captura rápida, sin clasificar
1 Projects/       proyectos con fecha fin
2 Areas/Daily/    notas diarias (YYYY-MM-DD.md)
3 Resources/      material de referencia
4 Archive/        cerrado / frío
Atomic Notes/     una idea por nota
MOCs/             mapas de contenido (índices)
_meta/templates/  plantillas
.cursor/skills/   skills para agentes (Cursor)
```

## Archivos de arranque

| Archivo | Para qué |
|---------|----------|
| [[index]] | Dónde mirar primero |
| [[AGENTS]] | Cómo debe escribir un agente |
| [[DEMO]] | Guion de demo en vivo (≤15 min) |

## Idioma

Copia orientada al alumno en español. Frontmatter en inglés corto (`type`, `tags`, `ai-first`) — convención estable para agentes.

