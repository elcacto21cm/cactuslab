# CactusLAB

Página de los juegos de CactusLAB: https://elcacto21cm.github.io/cactuslab/

Es HTML y CSS sin herramientas de compilación. Lo que llega a `main` se publica solo con GitHub Pages.

| Carpeta | Contenido |
|---|---|
| `index.html` | Inicio, con la lista de juegos |
| `recursos/` | Estilo, tipografía Nunito (licencia OFL), logo oficial y mascota |
| `ataraxia/` | Página del juego |
| `ataraxia/avances/` | Diario de avances: copia un `<article>` y ponlo arriba |
| `ataraxia/img/galeria/` | Capturas del juego (webp, 1440 de ancho) |
| `ataraxia/demo/` | Demo jugable en el navegador. Se genera sola a partir del juego; no se edita a mano |
| `ataraxia/privacidad/` | Política de privacidad (enlace para Google Play) |
| `ataraxia/terminos/` | Términos del Servicio (enlace para Google Play) |

## Agregar otro juego

1. Crea una carpeta con el nombre del juego, sin espacios ni acentos, y copia dentro `ataraxia/index.html`, `ataraxia/privacidad/` y `ataraxia/terminos/`. Cambia los textos y las imágenes.
2. Pon la demo en `nombre-del-juego/demo/index.html`. Puede ser la exportación HTML5 de GameMaker.
3. En `index.html`, copia el bloque entre `JUEGO` y `FIN DE JUEGO` y cambia los enlaces.
4. Usa rutas relativas y termina los enlaces internos en `index.html`.

## Cambiar el contacto

Busca `class="correo"` en todas las páginas.

## Límites

GitHub Pages admite sitios de hasta 1 GB y unos 100 GB de tráfico al mes. No permite usarlo como tienda en línea.

El repositorio es público: no subas aquí el código de los juegos, claves ni datos personales.
