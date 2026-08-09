# Carpeta de material — fotos y videos

Sube todo aquí, con estos nombres exactos. El sitio los toma solo.
Lo que falte no rompe nada: queda el marco con la etiqueta del archivo que espera.

**Toda escena acepta foto o video, o las dos.** Si subes las dos, el video se
monta encima y la foto queda como primer fotograma mientras carga (y como
respaldo si el video no llega). Si solo tienes foto, funciona igual.

---

## `00-general/`
| Archivo | Qué va ahí |
|---|---|
| `intro.jpg` | Fondo de apertura y de cierre. Algo tuyo, textura, taller. |
| `intro.mp4` | *(opcional)* Video de fondo para la apertura. |

## `01-zyphra/`
| Archivo | Qué va ahí |
|---|---|
| `hero.jpg` | Fondo de escena — paisaje de Puglia o render del parque eólico |
| `hero.mp4` | *(opcional)* Video de fondo del proyecto |
| `reto.jpg` | Olivares de Puglia / turbina convencional en el paisaje (vertical) |
| `render.jpg` | Render antes/después de la fachada (horizontal) |
| `parque.jpg` | Parque eólico con la fachada aplicada (cuadrada) |
| `proceso.mp4` | Video del proceso — va montado sobre el marco de `parque.jpg` |

## `02-ambar/`
| Archivo | Qué va ahí |
|---|---|
| `hero.jpg` | Fondo de escena — la luminaria encendida, ambiente nocturno |
| `hero.mp4` | *(opcional)* Video de fondo |
| `planta.jpg` | *Pistia stratiotes* — la planta o la ilustración botánica (4/3) |
| `producto.jpg` | Producto terminado con luz cálida (horizontal) |
| `carton.jpg` | Modelo 1:1 en cartón industrial (vertical) |

## `03-tokio/`
| Archivo | Qué va ahí |
|---|---|
| `hero.jpg` | Fondo de escena — el kart en pista o en taller |
| `hero.mp4` | *(opcional)* Video de fondo |
| `kart.jpg` | Kart terminado (horizontal) |
| `taller.jpg` | Manufactura y ensamblaje (vertical) |
| `pista.mp4` | Video de pruebas en pista — va montado sobre el marco de `taller.jpg` |

## `04-fondo/`
| Archivo | Qué va ahí |
|---|---|
| `hero.jpg` | Fondo de escena — del deck de Comfama |
| `hero.mp4` | *(opcional)* Video de fondo |
| `personas.jpg` | Foto del deck de presentación (vertical) |
| `ui.jpg` | Capturas del prototipo / UI (horizontal) |

---

## Recomendaciones antes de subir

**Fotos.** Los fondos de escena (`hero.jpg`) son lo más grande en pantalla:
mínimo 2000 px de ancho. Comprime a JPG calidad 80 o WebP — un fondo de 5 MB
se nota al cargar.

**Videos.** MP4 con códec H.264, sin audio (van silenciados de todos modos).
Apunta a menos de 5 MB por video de fondo; entre 8 y 15 segundos es suficiente,
porque el bucle se desvanece antes de terminar y vuelve a entrar, así que no se
percibe el corte. Los videos de figura solo empiezan a descargar cuando entran
en pantalla.

**Otras extensiones.** Si tienes `.png`, `.webp` o `.mov`, renombra el archivo
o cambia la extensión en `index.html` — están todas en un solo lugar, buscando
`media/`.
