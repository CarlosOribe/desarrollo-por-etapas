# Plantillas: desarrollo por etapas

Los documentos son cortos y concretos. Se borra la sección que no aplique; no se rellena por rellenar.

## §1 Contexto global (`docs/contexto.md`)

```markdown
# <Proyecto>: contexto

## Problema
<Qué le pasa hoy al usuario, en sus palabras.>

## Solución
<Qué hace el producto, en un párrafo.>

## Principios irrenunciables
1. <Regla que ninguna etapa puede romper. Ej.: "nunca modifica los archivos del usuario".>
2. …

## Funcionalidades
### 2.1 <Nombre>
- <Comportamiento concreto.>
### 2.2 …

## Stack y por qué
| Pieza | Elección | Por qué |
|---|---|---|

## Decisiones técnicas críticas
- <Lo que, si se hace mal, rompe todo en esta plataforma.>

## Mapa de etapas
(ver §2)
```

**Proyecto existente:** agregar una sección `## Lo existente (Etapa 0)` con: qué hace hoy, cómo está organizado, cómo se corre y se testea, la **línea base** (resultado de tests y build hoy) y los fallos conocidos.

## §2 Mapa de etapas

```markdown
| Etapa | Contenido (funcionalidades) | Estado |
|---|---|---|
| 0. Lo existente | <solo en proyectos existentes> | validada |
| 1. Base usable | 2.1, 2.2, 2.3 (sin <X>) | en curso |
| 2. <Nombre> | 2.4, 2.6 | pendiente |

Estados: pendiente → diseñada → en curso → entregada (esperando prueba) → validada.

Ideas anotadas para después:
- <Lo que surgió a mitad de una etapa.>
```

## §3 Diseño de una etapa

```markdown
# Etapa N: <nombre> (diseño)

Estado: <aprobado por el usuario | decisiones delegadas al agente: todo lo de abajo lo decidió el agente>

## Intención
<Una o dos frases: para qué le sirve esto al usuario.>

## Qué se construye
- <Lo que el usuario ve y puede hacer.>

## Reglas
- <Cómo se resuelve cada caso ambiguo: el borde, el vacío, el error.>

## No-objetivos
- <Lo que esta etapa no hace a propósito, y las limitaciones que se aceptan.>

## Enfoques
- **Elegido:** <cuál> y por qué.
- **Descartado:** <cuál> y por qué.

## Prueba previa (si hay algo externo o desconocido)
<Qué se probó, cómo y qué resultó.>
```

## §4 Plan de una etapa

```markdown
# Etapa N: <nombre> (plan)

**Objetivo:** <una frase>
**Arquitectura:** <dos o tres frases>
**Diseño:** <ruta al diseño>

## Restricciones globales
- <Los principios irrenunciables, más las reglas técnicas que toda tarea respeta.>

## Foco de revisión (casos que suelen romper esto)
1. <Caso borde> → se testea en la tarea <n>.

---

### Tarea 1: <nombre>
**Archivos:** crea `<ruta>`; modifica `<ruta>`
**Interfaces:** produce `<función/tipo>`; consume `<…>`

- [ ] Test que falla: `<nombre del test>`: <qué verifica>.
- [ ] Correrlo → FALLA.
- [ ] Implementar.
- [ ] Correrlo → PASA.
- [ ] Verificación manual: <qué abrir, qué hacer, qué tiene que pasar>.
- [ ] Commit `feat(<área>): <qué>`.

### Tarea final: cierre de la etapa
(ver §5)
```

## §5 Checklist de cierre

- [ ] Todos los tests, el linter y el chequeo de tipos pasan (se pega el resultado, no se resume).
- [ ] El build de producción sale sin errores.
- [ ] Recorrido manual de punta a punta con la aplicación construida, incluidos los casos del foco de revisión.
- [ ] Los principios irrenunciables se verifican de forma concreta (ej.: el hash de un archivo del usuario antes y después).
- [ ] Revisión del código de la etapa, con sus correcciones en `fix: correcciones de la revisión`.
- [ ] Se actualizan el README (qué hace y cómo se usa) y el estado del mapa a `entregada`.
- [ ] Se fusiona la rama: `Merge etapa N: <nombre>`.

## §6 Mensaje de entrega (parada 2)

Exactamente estas cuatro partes, en este orden:

```markdown
**Etapa N lista para probar: <nombre>**

**Qué hay nuevo:** <2–4 viñetas en lenguaje de uso, no de código>

**Cómo probarlo:**
1. <Abrir…, hacer…, debería pasar…>
2. <Un caso borde a propósito: …>

**Decidido sin preguntar / no verificado:** <lista corta, o "nada">

Cuando lo pruebes, contame qué falló o si la damos por buena y paso a la etapa N+1 (<nombre>).
```
