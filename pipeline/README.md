# Pipeline de diseño — Mario Games y páginas hermanas

Esta carpeta existe para **versionar el kit** y que las tareas automáticas
(que corren en la nube, sin acceso a la PC de la tienda) puedan **renderizar
piezas frescas** cada semana: spotlights de un solo juego, comparativas de
saga ("¿cuál prefieres?"), estrenos, preventas, noticias, etc.

> ⚠️ Importante: estos archivos viven en la PC de la tienda y **no pueden
> subirse desde una sesión en la nube**. Hay que agregarlos y hacer `git push`
> desde una sesión con la **PC conectada** (o subirlos a mano al repo).
> Mientras esta carpeta esté vacía, las corridas automáticas NO pueden
> renderizar y solo pueden reutilizar imágenes ya terminadas del repo.

## Qué poner aquí (estructura esperada)

```
pipeline/
├── render.py              # motor principal de render por página
├── render_gancho.py       # motor de ganchos "¿Buscas juegos? desde $X"
├── kit/                    # plantillas por página (Jinja2)
│   ├── semana.html.j2
│   ├── noticia.html.j2
│   ├── luigi.html.j2
│   ├── nintenderos_a.html.j2
│   ├── moba_lista.html.j2
│   ├── coloso_lista.html.j2
│   └── ...                 # una plantilla/variante por página
├── catalogos/             # precios actuales (la fuente de los $)
│   ├── switch.csv          # lista Switch (la base de MG 1 y 2)
│   ├── playstation.csv
│   └── xbox.csv
└── portadas/              # SOLO carátulas del kit (nada de terceros)
    └── *.png / *.jpg       # ver nota sobre tamaño abajo
```

## Reglas que el render debe respetar (del encargo)

- Solo juego y precio. Nunca escribir "cuenta", "principal", "secundaria" ni
  "digital" en las piezas. Sí vale "unidades limitadas", "desde $X",
  "entrega al momento".
- Cada página con su propio diseño; rotar juegos para que no se repita el
  mismo juego el mismo día en varias páginas.
- Etiquetar cada pieza: "Noticia gamer", "De los más pedidos" / "Juego estrella",
  "Estreno" o "Preventa".
- Switch: decir "Solo Switch 2" o "Switch 1 y 2".
- Solo carátulas de `portadas/`. Nada de imágenes de terceros ni personajes
  fuera de las carátulas.
- Cierre de venta por WhatsApp (número de cada página).

## Nota sobre `portadas/` (tamaño)

La biblioteca completa de carátulas puede ser muy pesada para git normal.
Opciones: (a) usar **Git LFS** para `portadas/`, o (b) versionar solo un
**subconjunto curado** (las de los juegos que se publican) y mantener el resto
en la PC. Recomendado: Git LFS si se quiere la biblioteca completa en el repo.

## Contenido fresco pedido por la tienda (dirección creativa)

- Spotlights de **un solo juego**, dándole protagonismo a cada título.
- Comparativas/ganchos de **saga**: p. ej. "los 2 Mario Kart de Switch,
  ¿cuál prefieres?", "los 3 Mario Party", etc. Cosas dinámicas.
- Menos tarjetas genéricas de catálogo/pago; más pieza por juego/saga.
