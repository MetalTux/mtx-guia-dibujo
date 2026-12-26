# Guía de dibujo

Aplicación web para aprender a dibujar paso a paso, pensada para copiar en papel. Incluye lecciones, creador de cómics y hoja libre.

## Usarla

Abre `index.html` en un navegador moderno. No requiere instalación, servidor ni claves de API.

Sin internet funciona igual; solo cambia el tipo de letra, que se carga desde Google Fonts.

## Publicarla

Sube `index.html` a cualquier hosting de archivos estáticos.

## Qué se guarda

El paso de cada lección, el plan del cómic y lo dibujado en pantalla quedan en el navegador de cada dispositivo (IndexedDB, base `guia-dibujo`). Esos datos no se sincronizan entre dispositivos y se pierden si se borran los datos del sitio. El archivo local y el sitio publicado guardan por separado.

## Cómo está hecha

HTML, CSS y JavaScript sin dependencias, todo en `index.html`.

| Parte | Dónde buscar |
|---|---|
| Lecciones | lista `L` |
| Plantillas de cómic | lista `T` |
| Emociones, poses y globos | `mood`, `pose`, `bub` |
| Frases de "Dame una idea" | lista `idea` |
| Colores de la aplicación | `:root`, al inicio del CSS |

### Agregar una lección

Cada lección es un objeto de la lista `L`, dibujado en una hoja de 400 x 400:

- `id`: nombre corto y único; también es su dirección (`#id`).
- `g`: sección del inicio (`char`, `paper`, `ball`, `anime`, `hand` o `free`).
- `n` y `lv`: nombre y dificultad.
- `p`: colores sugeridos.
- `c`: formas de color, en SVG.
- `s`: pasos, cada uno con `[texto, [trazos SVG]]`.

El paso de color se agrega solo al final.
