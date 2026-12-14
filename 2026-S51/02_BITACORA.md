# Bitácora — Semana 51 (14–20 dic 2026)

## Corrida del 14-dic-2026 (tarea programada semanal, lunes)

Sesión en la nube, sin puente a la PC de la tienda.

### Resumen en una línea

Análisis + noticias hechos. **NO se programó** la semana: el kit de render sigue
sin estar en el repo (**4.ª semana seguida**). Señal nueva y grave: **la red se
quedó casi en silencio la semana pasada** (la PC de la tienda tampoco publicó),
así que las páginas se están apagando. Se deja todo listo para destrabar con una
sola respuesta de la tienda.

### Bloqueo de diseño (igual que S48, S49 y S50 — ya van 4 semanas)

En el repo, `pipeline/kit`, `pipeline/portadas` y `pipeline/catalogos` siguen
**vacíos** (solo `.gitkeep`). Faltan `render.py`, `render_gancho.py`, las
plantillas `.j2`, las carátulas y los catálogos de precios. Sin carátulas no se
puede diseñar una pieza de juego que cumpla la regla ("solo carátulas del kit,
nada de terceros") y sin catálogos no se puede verificar ningún precio ni el
ciclo de vida (Preventa/Estreno). Desde la nube no hay forma de bajar carátulas
(serían imágenes de terceros, prohibidas) ni de alcanzar la PC. Por eso esta
corrida **no puede producir las piezas frescas 3/día** del encargo.

### Interacción de la semana pasada (Dic 7–13) — SEÑAL NUEVA

Revisado por marca en Metricool (evolución FB + IG). Lo relevante:

- **La red se quedó casi en silencio.** A diferencia de la semana Dic 2–6 (que
  SÍ tuvo spotlights/versus hechos desde la PC), del 7 al 13 **casi no se publicó
  nada** en ninguna página: una historia suelta de FB el 7-dic en varias páginas,
  1 post de IG en Mario Games (7-dic, alcance 64, 1 like) y 1 post de FB en
  Hyrule. **El contenido que la PC producía ya no apareció.** → La suposición de
  la S50 ("la tienda cubre desde su PC") ya **no se cumple**; las páginas se
  están quedando sin contenido.
- **Único pico:** **MARIO 2**, 1 post de FB el 9-dic → alcance **408**,
  **39 interacciones** (eng 8.0), muy por encima del resto. Confirma: una buena
  tarjeta de FG a inicio de semana todavía revienta alcance.
- **FB suprimido en toda la red** (alcance diario casi 0). El FB de **Mario Games
  sigue sin actividad** (restringido).
- **IG es el canal vivo:** aunque con pocos seguidores, el alcance de IG se
  mantiene alto en varias páginas: **LUIGI 1** ~1,400–2,180/día, **Hyrule**
  ~930–1,360, **MOBA** ~340–960, **Coloso** hasta ~1,000, **MARIO 2** ~280–1,126.
  Nintenderos IG en 0. → Priorizar **IG** cuando se reactive la programación.
- **Recomendación de contenido (cuando haya kit):** spotlight de 1 juego popular
  y comparativa de saga ("¿cuál prefieres?") siguen siendo el formato que mejor
  conecta (histórico S49/S50); cargar hacia IG; **menos volumen, más calidad**
  mientras FB siga suprimido.

### Noticia gamer verificada (lista para publicar HOY desde la PC)

Verificadas en fuente oficial + medios serios. Precios y carátulas los pone la
tienda desde su PC (aquí no hay catálogo ni portadas):

- **GTA VI** — salió el **19-nov-2026** en **PS5 y Xbox** (anuncio oficial de
  Rockstar). Es el estreno más grande de la generación y está en ventana de
  **Estreno / de los más pedidos**. Gancho fuerte para **Coloso** y **MOBA**
  (PS/Xbox). (Rockstar Games oficial + Gameluster/Tech-Insider).
- **Professor Layton and the New World of Steam** — salió el **10-dic-2026**,
  **Switch 1 y 2**. Estreno reciente. Ideal para **Mario**, **Nintenderos**,
  **Hyrule**. (notebookcheck + Gamereactor / Level-5).
- **Monster Hunter Wilds en Switch 2** — desde el **4-dic-2026**, **Solo Switch 2**
  (incluye todas las actualizaciones gratis). Fuerte para **MOBA** y **Coloso**.
  (notebookcheck + Gamereactor).
- **Xenoblade Chronicles 3 — Edición Switch 2** — **3-dic**, **Solo Switch 2**
  (los dueños del original pagan $9.99 por el paquete de actualización).
  Para **Nintenderos** / **Hyrule**. (notebookcheck).
- **Dragon Quest Monsters: The Withered World** — **3-dic**, **Switch 1 y 2**.
  Para **Nintenderos**. (notebookcheck).
- **Suscripciones de diciembre** (verificado S50): **PS Plus** — Tony Hawk's Pro
  Skater 3+4, Dragon Ball Xenoverse 2, Amnesia: The Bunker. **Xbox Game Pass
  (ola 1)** — The Outer Worlds 2, Mortal Kombat 1, Schedule I.
- **Ojo esta semana (14–20 dic):** NO hay estrenos grandes de Switch/PS; el
  calendario oficial de Xbox trae solo indies pequeños. La "noticia que vende"
  esta semana son los estrenos recientes de arriba, ya en ventana de Estreno.

### Por qué NO se programó un base reciclado (4.ª evaluación)

Se volvió a evaluar reciclar imágenes ya terminadas del repo. Se descartó por el
mismo motivo de fondo, agravado esta semana:

1. **Sin catálogos no se puede verificar nada.** Las únicas piezas de juego que
   quedan en el repo son spotlights con fecha (S49, Dic 2–6) con **precios y
   etiquetas sin verificar**. Reciclarlas arriesga publicar precio caduco,
   "Preventa" de un juego **ya salido** (p. ej. Professor Layton salió el 10-dic)
   o compatibilidad Switch equivocada → rompe reglas base.
2. **Meta está suprimiendo la red AHORA** (alcance FB casi 0, Mario restringido).
   Sumar volumen reciclado en este momento sube el riesgo de **otro baneo**, que
   es la regla #1 de la tienda. Un baneo es **irreversible**; una semana callada
   se recupera.
3. **autoPublish es irreversible y nadie está presente** para aprobar.
4. Lo único 100% seguro de reciclar son las **tarjetas de servicio**
   (`destacadas/*/apartar.png`, `pagos.png`) y los ganchos "desde $X" — justo lo
   **genérico que la tienda pidió reducir**. No vale la pena gastar la cuota de
   publicaciones (y el riesgo de baneo) en eso sin luz verde.

### Cómo destrabar (una sola respuesta de la tienda)

- **Opción A — subir el kit** desde una sesión con la PC conectada (o a mano al
  repo): `pipeline/render.py`, `pipeline/render_gancho.py`, `pipeline/kit/*.j2`,
  `pipeline/portadas/*` (carátulas; valorar Git LFS) y `pipeline/catalogos/*.csv`.
  Con eso, la corrida del lunes rinde 3/día frescas (spotlights, versus de saga,
  noticia de la semana), con precios y compatibilidad verificados.
- **Opción B — responder a esta corrida autorizando un base reciclado ligero**:
  1 feed/día por página + historias, solo piezas evergreen seguras, cargado a IG
  y escalonado. Si me responden "sí, programa el base", lo dejo programado de
  inmediato (aun sabiendo que es contenido genérico, para que las páginas no se
  apaguen del todo).

> Registrado automáticamente por la corrida del 14-dic. No se tocó nada ya
> programado en Metricool (las 8 páginas tenían la semana vacía). No se
> inventaron carátulas, precios ni diseños.
