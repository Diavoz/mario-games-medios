# Bitácora — Semana 50 (8–14 dic 2026)

## Corrida del 7-dic-2026 (tarea programada semanal, lunes)

Sesión en la nube, sin puente al equipo de la tienda.

### Resumen en una línea

Corrida de análisis + noticias hecha; **NO se programó** la semana porque el
kit de render sigue sin estar en el repo (3.ª semana seguida) y, con las páginas
en estado frágil (Meta), reciclar a ciegas es riesgoso. Se deja todo listo para
destrabar en cuanto suba el kit o la tienda autorice un base reciclado.

### Bloqueo de diseño (igual que S48 y S49 — ya van 3 semanas)

No fue posible **renderizar piezas nuevas**: en el repo, `pipeline/kit`,
`pipeline/portadas` y `pipeline/catalogos` siguen **vacíos** (solo `.gitkeep`).
No están `render.py`, `render_gancho.py`, las plantillas `.j2`, las carátulas
ni los catálogos de precios. La corrida en la nube no alcanza la PC de la tienda.
Sin el kit, esta corrida **no puede producir las piezas frescas 3/día** que son
el objetivo del encargo.

### Por qué esta semana NO se programó un base reciclado (a diferencia de S49)

Se evaluó repetir el base reciclado de la S49, pero esta semana pesan más los
riesgos; se decidió **pausar la programación** y avisar a la tienda:

1. **Sin catálogos en el repo no se pueden verificar precios ni ciclo de vida.**
   Reutilizar piezas viejas (S41/S42 tienen 40–69 por página) arriesga publicar
   **precios caducos, "Preventa" de juegos ya salidos o compatibilidad Switch
   equivocada** → rompe reglas base del encargo.
2. **Páginas en estado frágil con Meta.** El FB de **Mario Games sigue
   restringido** (0 publicaciones de FB la semana pasada; solo Instagram). El
   **alcance viene bajo y en caída** en toda la red (ej. MARIO 2: 409 → ~12 de
   lun a sáb). Sumar volumen reciclado ahora es **contraproducente** y sube el
   riesgo de baneo — que es la regla #1 de la tienda.
3. **Probable choque con el contenido que la tienda produce desde su PC.** El
   contenido rico que SÍ se publicó la S49 (spotlights/versus Dic 2–6) se generó
   fuera de esta corrida en la nube. Si programo un base y además corre la PC,
   **se apilan publicaciones** → más volumen, más riesgo.
4. **autoPublish es irreversible** y nadie está presente para aprobar el
   compromiso.

Las únicas piezas 100% seguras para reciclar serían los ganchos evergreen
"¿Buscas juegos? desde $50" y las tarjetas de servicio (pagos/apartar), que son
justo lo **genérico que la tienda pidió reducir**. Por eso se prefiere esperar
luz verde en vez de llenar la semana con eso.

### Interacción de la semana pasada (Nov 30 – Dic 6) — lo que guió el análisis

- **Mario Games:** FB **sin publicaciones** (restringido). **Instagram sano**:
  publicó a diario, 13–62 likes. Lo que más rindió: **comparativas de saga**
  (Mario Kart 8 vs World 62 likes; Zelda BOTW vs TOTK 49 likes, 5 comentarios,
  1 compartido, eng 10.2) y spotlights de juego popular (Pokémon Z-A 40, Kirby
  38, Minecraft 31). → **El formato "¿cuál prefieres?" y el spotlight de 1 juego
  popular son los que mejor conectan.**
- **MARIO 2 (FB):** el pico absoluto de la semana fue la **tarjeta "De los más
  pedidos de la semana"** del 1-dic (alcance 409, eng 15.9, 5 comentarios, 7
  compartidos), muy por encima del resto (siguiente ~83). El alcance cayó fuerte
  el resto de la semana. → una tarjeta de catálogo bien hecha aún puede reventar
  alcance al inicio de semana.
- **LUIGI 2, Nintenderos, MOBA, Hyrule, Coloso (FB):** alcance bajo (unidades a
  ~50) y **engagement casi 0** toda la semana. Varias piezas con 0 reacciones.
  Señal de distribución suprimida (coherente con historial de suspensiones).
- **Patrón general:** alcance **decreciente** a lo largo de la semana en casi
  todas las páginas → recomienda **menos volumen y más calidad**, no más posts.

### Noticia gamer verificada (lista para usar en cuanto haya kit)

Verificadas en fuente oficial + 2 medios serios:

- **Professor Layton and the New World of Steam** — sale **10 dic** (esta semana)
  en **Switch 1 y 2**. Ideal Estreno/Preventa para Nintenderos, Hyrule, Mario.
  (notebookcheck, digg/Level-5).
- **Monster Hunter Wilds** — en **Switch 2 desde el 4 dic** (incluye todas las
  actualizaciones gratis). Fuerte para MOBA. (notebookcheck).
- **Otros Switch 2 de diciembre:** Xenoblade Chronicles 3 Switch 2 Edition
  (3 dic), Dragon Quest Monsters: The Withered World (3 dic, Switch 1 y 2),
  Rayman Legends Retold (3 dic, **Switch 2** — ojo: la pieza de MARIO 2 de la
  semana pasada decía "Switch 1 y 2"; **revisar compatibilidad en catálogo**).
- **PS Plus diciembre (desde 1 dic):** Tony Hawk's Pro Skater 3+4, Dragon Ball
  Xenoverse 2, Amnesia: The Bunker. (gematsu + blog.playstation).
- **Xbox Game Pass diciembre (ola 1):** The Outer Worlds 2, Mortal Kombat 1,
  Schedule I + DLC de Bethesda. (news.xbox + purexbox).

### Qué se necesita para destrabar (3.ª vez que se pide)

1. **Subir el kit al repo** desde una sesión con la PC conectada (o a mano):
   `pipeline/render.py`, `pipeline/render_gancho.py`, `pipeline/kit/*.j2`,
   `pipeline/portadas/*` (carátulas; valorar Git LFS) y `pipeline/catalogos/*.csv`
   (precios). Con eso, la corrida del lunes podrá renderizar 3/día frescas
   (spotlights, comparativas de saga, noticia de la semana) sin reciclar.
2. **O** responder a esta corrida autorizando un **base reciclado ligero**
   (como en S49): 1 feed/día + historias por página, solo piezas evergreen
   seguras, escalonado — y lo programo de inmediato.

> Registrado automáticamente por la corrida del 7-dic. No se tocó nada ya
> programado en Metricool (la semana estaba vacía en las 8 páginas). No se
> inventaron carátulas, precios ni diseños.
