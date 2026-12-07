# desarrollo-por-etapas

Una skill para agentes de programación (Claude Code, Antigravity, Gemini CLI, Codex y otros que lean `SKILL.md`) que les enseña a trabajar en proyectos así:

1. **Pensar el proyecto completo antes de programar:** el problema, los principios irrenunciables, las funcionalidades numeradas y el stack con su porqué.
2. **Dividirlo en etapas funcionales:** cada etapa deja la aplicación usable.
3. **Por cada etapa:** diseño, plan, construcción, cierre, fusión.
4. **Parar y dejar que el usuario pruebe**, corregir lo que encuentre y **solo entonces** pasar a la siguiente etapa.

Sirve tanto para un proyecto nuevo como para uno que ya existe: en ese caso el agente primero reconstruye el contexto a partir del código, mide la línea base y recién después propone las etapas nuevas.

Salió de cómo se construyó de verdad una aplicación de escritorio en cinco fases, con etapas intermedias y fases partidas en partes.

## Instalación

Copiar o enlazar la carpeta `skills/desarrollo-por-etapas` en el directorio de skills del agente:

| Agente | Carpeta |
|---|---|
| Claude Code | `~/.claude/skills/` (o `.claude/skills/` dentro del proyecto) |
| Antigravity CLI / Gemini CLI | `~/.gemini/skills/` |
| Codex, Copilot CLI y otros | `~/.agents/skills/` |

```bash
git clone https://github.com/CarlosOribe/desarrollo-por-etapas.git
ln -s "$PWD/desarrollo-por-etapas/skills/desarrollo-por-etapas" ~/.gemini/skills/desarrollo-por-etapas
```

## Uso

Se activa sola cuando se pide algo como "hazme una app que…", "agreguemos <funcionalidad grande> a este proyecto" o "sigamos con la siguiente fase". También se puede pedir por su nombre: "usa la skill desarrollo-por-etapas".

## Cómo comparar con y sin la skill

Hacer el mismo pedido en dos sesiones sobre una copia del mismo proyecto: una con la skill instalada y otra sin ella. Fijarse en:

- ¿Empieza a escribir código enseguida o primero entiende el proyecto y propone un mapa?
- En un proyecto existente, ¿corre los tests y el build antes de tocar nada?
- ¿Se detiene a esperar tu visto bueno antes de programar (parada 1)?
- ¿Termina la etapa diciendo qué probar y se detiene ahí (parada 2), o sigue de largo?
- ¿Se mete a "mejorar" código que no le pediste tocar?

Si tienes instaladas otras skills de planificación (por ejemplo `brainstorming` o `writing-plans`), pueden activarse en lugar de esta. Para una comparación limpia conviene probarla sin ellas o pedirla por su nombre.

## Archivos

- `skills/desarrollo-por-etapas/SKILL.md`: el método.
- `skills/desarrollo-por-etapas/plantillas.md`: plantillas del contexto, el mapa, el diseño, el plan, el cierre y el mensaje de entrega.
