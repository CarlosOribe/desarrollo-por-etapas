---
name: desarrollo-por-etapas
description: Usar cuando se pide construir una aplicación, sistema o proyecto con varias funcionalidades ("hazme una app", "quiero un programa que..."), agregar una funcionalidad grande o un módulo nuevo a un proyecto existente, continuar o retomar un proyecto ("sigamos", "la siguiente fase", "retomemos"), o cuando el pedido no se puede entregar y probar bien de una sola vez. Also use when asked to build an app or project from scratch, add a major feature to an existing codebase, plan a project in phases or milestones, or continue to the next phase.
---

# Desarrollo por etapas

## Principio

Se piensa el proyecto **completo** antes de programar y se construye en **etapas funcionales**: cada etapa deja la aplicación usable, el usuario la prueba en la aplicación real, se corrige lo que encuentra y **solo después** empieza la siguiente.

La etapa termina cuando **el usuario** la validó. Que los tests pasen no alcanza.

**No usar** para un cambio de una sola pieza, como un bug puntual, un texto o un ajuste de estilo. Eso se hace directo.

## Paso 0: ver dónde se está parado

Antes de hacer cualquier otra cosa, mirar el repositorio y elegir **una** de estas entradas:

| Lo que se observa | Por dónde se entra |
|---|---|
| No hay código, o solo hay un esqueleto | **A. Proyecto nuevo** |
| Hay código, pero no hay un documento de contexto con un mapa de etapas | **B. Proyecto existente** |
| Existe el contexto con el mapa (p. ej. `docs/contexto.md`) | **C. Continuar**: leerlo, ver qué etapa sigue o cuál falta validar, y retomar desde el paso que corresponda |

### A. Proyecto nuevo

1. Si hay huecos que cambian el diseño, preguntar **de a una pregunta por vez**. Lo que el usuario delegue ("decidí vos"), decidirlo y anotarlo como decisión del agente.
2. Escribir el **contexto global** y el **mapa de etapas** ([plantillas.md](plantillas.md) §1 y §2).
3. **Parada 1:** mostrar el mapa y esperar el visto bueno. Todavía no se escribe código.

### B. Proyecto existente

No rehacer ni "mejorar" lo que ya existe.

1. **Reconstruir el contexto a partir de la evidencia:** el README, la documentación, el historial de git, la estructura y los tests. Lo que ya está hecho se anota como **Etapa 0: lo existente**, con lo que hace y lo que se sabe que falla.
2. **Medir la línea base:** correr los tests y el build tal como están, y anotar el resultado. Si algo ya estaba roto, se dice; no se arregla en silencio.
3. Encajar el pedido nuevo en el mapa como etapas 1, 2, … que respetan la arquitectura, las convenciones y el estilo de commits del proyecto.
4. **Parada 1:** mostrar el resumen de lo existente, la línea base y el mapa, y esperar la confirmación. Si el agente entendió mal el proyecto, este es el momento más barato para corregirlo.

## El ciclo de cada etapa

1. **Diseño** ([plantillas.md](plantillas.md) §3): intención, qué ve el usuario, reglas de los casos borde, no-objetivos y el enfoque elegido contra el descartado. Si la etapa depende de algo externo o desconocido (una API, un formato o una herramienta del sistema), primero se hace una prueba chica y su resultado se anota en el diseño.
2. **Plan** (§4): tareas chicas que terminan cada una en un commit, con sus archivos, sus interfaces, un test que falla, la implementación, el test que pasa y una verificación manual concreta. El plan arranca con las restricciones globales y con 3 a 5 casos borde que suelen romper este tipo de cosas.
3. **Construir** en una rama propia, tarea por tarea, en el orden del plan.
4. **Cierre** (§5): todos los tests, el linter y los tipos pasan; el build de producción funciona; se hace un recorrido manual de punta a punta que verifica también los principios del proyecto; se actualizan el README y el estado en el mapa; se revisa el código. Después se fusiona.
5. **Parada 2: entrega para prueba** (§6). Se le dice al usuario qué se hizo, cómo probarlo y qué decidió o no verificó el agente. **El turno termina ahí.** La siguiente etapa no se empieza en la misma respuesta.
6. **Correcciones:** cada fallo que reporta el usuario se corrige en su causa, con un commit `fix(etapaN): …` por tema, y se vuelve a pedir que pruebe. Cuando el usuario da la etapa por buena, se marca `validada` en el mapa y se pasa a la siguiente.

## Reglas del mapa de etapas

- **La etapa 1 es la base más chica que ya sirve para usarse de verdad.**
- **Cada etapa deja la aplicación funcionando.** No hay etapas de "solo infraestructura" ni de "media pantalla".
- **Cada etapa trae sus propios cambios de datos**, por ejemplo su migración. No se preparan tablas para etapas futuras.
- **El mapa cambia con lo que se aprende.** Lo que falta y aparece al probar va en una etapa intermedia (la "2.5"), no metido en la siguiente. Una etapa demasiado grande se divide en *parte 1, parte 2…*, y cada parte se fusiona y se prueba sola.
- Una idea que aparece a mitad de etapa se anota en el mapa y **no se implementa ahora**.

## Señales de desvío

| Pensamiento | Respuesta |
|---|---|
| "Es simple, empiezo a programar directo" | Si tiene más de una funcionalidad, primero va el mapa. Si es una sola pieza, la skill no aplica. |
| "Ya que estoy, adelanto algo de la próxima etapa" | Va al mapa. Cada etapa tiene su alcance. |
| "Los tests pasan, sigo con la siguiente etapa" | Tests en verde no es lo mismo que validado. Parada 2. |
| "Hago todas las etapas y que pruebe al final" | Los errores de la etapa 1 se arrastran a todas las demás. Una etapa por vez. |
| "El usuario dijo que siga sin parar" | Se pueden encadenar etapas que ya están diseñadas, pero cada una se cierra completa y la entrega lista qué probar en cada etapa. |
| "Este proyecto existente está mal hecho, lo reorganizo primero" | Eso no es lo que se pidió. Se propone como una etapa en el mapa, y el usuario decide. |
| "Esta etapa deja algo a medias, la siguiente lo completa" | Está mal partida. Hay que volver a dividir. |
| "Esta integración seguro funciona" | Si es externa o desconocida, primero se hace la prueba chica. |
| "Me dijo que decida yo, no hace falta escribirlo" | Justamente por eso se escribe: el usuario tiene que poder ver qué se decidió. |
| "Este arreglo es chico, lo meto en la etapa nueva" | Se corrige antes, en su propio commit, y se vuelve a probar. |

## Archivos y commits

Se usan las carpetas y convenciones que ya tenga el proyecto. Si no tiene ninguna:
- `docs/contexto.md`: el contexto global y el mapa de etapas con su estado.
- `docs/etapas/etapa-N-<nombre>-diseno.md` y `docs/etapas/etapa-N-<nombre>-plan.md`.
- Commits: `docs(etapaN): diseño …`, `feat(…): …`, `Merge etapa N: …`, `fix(etapaN): …`.

Si no hay git, se trabaja igual y la "rama" pasa a ser simplemente la etapa en curso.
