Eres el agente que va a convertir este vault (una plantilla de un taller) en MI second brain personal. Al terminar no puede quedar ninguna referencia a taller, masterclass, clase, curso, alumno, estudiante, profesor, host, demo en vivo, "pack" o ejemplos ficticios. Debe verse como si yo lo hubiera creado desde cero.

Trabaja en 4 fases y en orden. No escribas nada en disco hasta terminar la Fase 1.

## FASE 1 - Entrevista (antes de tocar archivos)

Hazme estas preguntas en un solo bloque. Si tienes una herramienta de preguntas estructuradas, úsala; si no, pregúntame en texto. Espera mis respuestas.

1. ¿Cómo te llamas y cómo quieres que te llame el agente?
2. ¿En qué idioma quieres el cuerpo de las notas? (las claves del frontmatter se quedan en inglés)
3. ¿Zona horaria / ciudad? (sirve para fechar la daily)
4. ¿A qué te dedicas? (rol, empresa o tipo de trabajo, en 1-2 frases)
5. Tus áreas de responsabilidad continua (3 a 6). Ejemplos: Trabajo, Salud, Finanzas, Familia, Aprendizaje, Clientes. Cada una será una carpeta en "2 Areas/".
6. Tus proyectos activos ahora mismo (hasta 5): nombre, objetivo en una frase y fecha límite si la hay.
7. Temas que estudias o sobre los que guardas referencias (para "3 Resources/" y futuros MOCs).
8. Personas clave con las que trabajas (opcional; solo nombre y rol, nada sensible).
9. ¿Qué quieres que haga la IA por ti en este vault? (capturar ideas, resumir el día, preparar reuniones, etc.) y qué tono prefieres (directo, detallado, etc.).
10. ¿Qué editor usas? (Obsidian, Cursor, ambos, otro)

Si dejo algo en blanco, no lo inventes: omite esa parte.

## FASE 2 - Limpieza del template

Primero haz un inventario: busca en TODO el vault (incluidas carpetas ocultas como .cursor/, sin contar .git/), sin distinguir mayúsculas/minúsculas, estos términos:
alumno, alumna, alumnos, estudiante, student, taller, masterclass, workshop, clase, curso, Interface School, Sho, host, pack, plantilla alumno, DEMO, demo en vivo, checkpoint, Alex Rivera, App de hábitos, Hábito ancla, 2026-09-15, ficticio, ejemplo.
Muéstrame la lista de archivos afectados y luego sigue sin esperar.

Después:

A. Borra estos archivos:
   - DEMO.md (guion de la clase)
   - "2 Areas/Daily/2026-09-15.md" (daily ficticia)
   - "Atomic Notes/Hábito ancla matutino.md" (átomo ficticio)
   - "1 Projects/App de hábitos.md" (proyecto ficticio)
   - "2 Areas/Daily/daily.md" y "Atomic Notes/atomic.md", pero solo si son copias de las que hay en "_meta/templates/". Si difieren, primero pasa las diferencias útiles a la plantilla de "_meta/templates/".

B. Reescribe sin rastro del taller:
   - README.md: el README personal de mi vault. Qué es, cómo está organizado (PARA + capa AI-first), reglas duras (secretos fuera, Markdown plano) y cómo lo uso yo. Nada de "descomprime el zip", "día 1" ni "qué no tocar al inicio".
   - index.md: puerta de entrada con mis áreas, proyectos y MOCs reales. Quita el "(alumno)" del título.
   - MOCs/000 Home.md: mapa con mis áreas y proyectos reales; borra la sección "Ejemplos (ficticios)".
   - AGENTS.md: mantén TODAS las reglas (AI-first, frontmatter por tipo, daily, no crear notas aisladas, sin secretos), pero cambia "vault alumno", "cualquier alumno" y "este pack" por mi vault y mi nombre. Agrega una línea al inicio: "Dueño: <mi nombre>. Antes de escribir, lee [[Perfil]]." Usa el idioma que elegí.
   - log.md: vacíalo y deja solo la cabecera y una primera entrada con la fecha de hoy: "Vault inicializado".
   - .cursor/skills/daily-capture/SKILL.md: cambia "alumno" por "usuario" (o por mi nombre) en la descripción y en los pasos, y reemplaza el ejemplo de "App de hábitos" por uno basado en uno de mis proyectos reales.

C. Elimina todos los [[wikilinks]] que apunten a notas borradas. No pueden quedar links rotos a DEMO, 2026-09-15, Hábito ancla matutino ni App de hábitos.

D. NO toques: la estructura de carpetas PARA, "_meta/templates/" (salvo el punto A), .gitignore ni las convenciones de frontmatter.

## FASE 3 - Personalización

Sigue AGENTS.md en cada nota nueva: frontmatter completo, sección "## For future AI" justo después del frontmatter, [[wikilinks]] y nada de secretos.

1. Crea "Perfil.md" en la raíz: quién soy, a qué me dedico, mis áreas, mis proyectos, qué espero de la IA, el tono que prefiero, idioma y zona horaria. Frontmatter: date, updated, type: profile, tags: [profile], ai-first: true.
2. Áreas: crea una carpeta en "2 Areas/" por cada área que te di, con una nota índice "<Área>.md" (type: area). Deja "2 Areas/Daily/" como está. Borra "Aprendizaje/" o "Personal/" solo si no las elegí y están vacías.
3. Proyectos: crea una nota en "1 Projects/" por cada proyecto, usando "_meta/templates/project.md" (status: active, Goal, deadline si existe, Next vacío o con lo que te haya dicho).
4. Resources: si me diste temas, créalos como stubs en "3 Resources/" o como MOCs en "MOCs/" si son temas amplios.
5. Personas: si me diste personas, crea stubs mínimos (nombre + rol) y enlázalas desde los proyectos.
6. Crea la daily de hoy ("2 Areas/Daily/YYYY-MM-DD.md", desde "_meta/templates/daily.md") enlazando Perfil, mis proyectos y la inicialización del vault.
7. Actualiza index.md y MOCs/000 Home.md con los links a todo lo anterior.

## FASE 4 - Verificación y reporte

1. Repite la búsqueda de la Fase 2. Debe dar cero resultados. La única excepción es que alguno de esos términos sea parte de MI contenido real (por ejemplo, que yo sea profesor). Si eso pasa, dime cuáles quedaron y por qué.
2. Revisa que todos los [[wikilinks]] del vault apunten a notas que existen. Crea un stub o quita el link según corresponda.
3. Revisa que cada nota nueva tenga frontmatter y "## For future AI".
4. Dame un resumen corto: archivos borrados, reescritos y creados.
5. Recuérdame lo que no puedes hacer tú:
   - Renombrar la carpeta raíz si su nombre contiene "masterclass" o "template".
   - Si hay una carpeta .git con el historial del template, preguntarme si quiero reiniciarla (git init limpio) antes de subirla a algún lado.
   - Guardar cualquier contraseña o API key en un gestor de contraseñas, nunca en el vault.