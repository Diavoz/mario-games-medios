# Bitácora — Semana 49 (30 nov – 6 dic 2026)

## Corrida del 30-nov-2026 (tarea programada semanal, lunes)

Sesión en la nube, sin puente al equipo de la tienda.

### Bloqueo de diseño (igual que la semana pasada)

No fue posible **renderizar piezas nuevas**: en esta sesión programada no están
el kit, los `render.py` por página, `render_gancho.py` ni los catálogos de
precios (se esperaban en `/mnt/user-data/outputs/mgm/…`, que es almacenamiento
efímero y no sobrevive entre corridas). La biblioteca completa de carátulas vive
en la PC de la tienda y la corrida en la nube no la alcanza.

### Qué SÍ se hizo esta semana (a diferencia de la semana 48)

En lugar de dejar las páginas vacías, se programó contenido **100% conforme**
reutilizando piezas ya **aprobadas y renderizadas** que viven en el repo
(ganchos "¿Buscas juegos? desde $50", hooks de catálogo, tarjetas de servicio
de `destacadas/`, y la noticia de Silksong). Criterios de seguridad:

- Solo carátulas/piezas del kit ya existentes. **Nada inventado**: ni carátulas,
  ni precios, ni diseños nuevos.
- Se evitaron piezas caducas (preventas/estrenos con fecha ya pasada).
- Cada página usa **solo sus propias piezas** (diseño propio). Ninguna imagen
  idéntica cruza entre páginas.
- Textos propios por página, con el WhatsApp de cada una, tono por marca.
- Horarios escalonados entre páginas, minutos jittered, nunca 8–11 h México.
- **Volumen moderado a propósito (1 feed/día + historias), por debajo de la meta
  de 3/día**, por cuidado con Meta (las páginas ya tuvieron suspensiones) y
  porque reutilizar un set limitado de imágenes 3×/día se vería como spam/red.

### Programado (Metricool, autoPublish, FB + IG donde aplica)

| Página      | Feeds (1–6 dic) | Historias | Red        |
|-------------|-----------------|-----------|------------|
| Mario Games | 6               | 1         | FB + IG    |
| MARIO 2     | 6               | 1         | FB + IG    |
| LUIGI 1     | 6               | 1         | FB + IG    |
| LUIGI 2     | 5               | 2         | FB         |
| Nintenderos | 6               | 0         | FB + IG    |
| MOBA        | 5               | 0         | FB + IG    |
| Hyrule      | 6 (+1 base lun) | 1 (+1)    | FB + IG    |
| Coloso      | 6 (+1 base lun) | 0 (+1)    | FB + IG    |

Total nuevo: **46 feeds + 6 historias** (+ la base del lunes de Hyrule y Coloso
que ya existía). Pokégamer y Arcane se omiten (sin diseño aprobado).

### Interacción semana pasada (lo que guió la priorización)

- Mario Games: la **noticia de Silksong/Sea of Sorrow** rindió ~2× más alcance y
  engagement (alcance 144, eng 13.9) que la lista de "más pedidos" (alcance 66,
  eng 6.1). **La noticia gamer es el formato que mejor vende** → conviene priorizar
  noticias verificadas en creativos nuevos cuando el kit esté disponible.
- Resto de páginas con muy poca actividad la semana pasada (1 post c/u, alcance bajo).

### Noticia gamer verificada (para cuando se pueda renderizar)

- PS Plus Essential de diciembre incluye Lego Horizon Adventures y Neon White
  (confirmado por Engadget, VGC y Push Square).
- Xbox Game Pass de diciembre: 5 juegos ya confirmados.
  No se pudo convertir en creativo esta corrida (sin kit); queda anotado para la tienda.

### Recomendación (para destrabar la meta de 3/día)

**Versionar el kit en el repo** (o en un lugar durable): plantillas + `render.py`
por página, `render_gancho.py`, carátulas y catálogos de precios. Así cada corrida
programada podrá renderizar piezas frescas (incluida la noticia de la semana) y
cumplir 3/día sin reciclar. Mientras tanto, conviene correr la subida a 3/día
desde una sesión con la **PC conectada**.

> Registrado automáticamente por la corrida del 30-nov. La base del lunes de
> Hyrule/Coloso quedó intacta; no se duplicó nada ya programado.
