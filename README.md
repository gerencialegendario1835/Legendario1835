# Legendario 1835 — sitio web

Sitio de una sola página de Legendario 1835, café colombiano de especialidad de Ibagué, Tolima.

Es un sitio estático: HTML, CSS y JavaScript sin compilar. No hace falta instalar nada ni ejecutar ningún comando. Se sube la carpeta tal cual a cualquier alojamiento.

## Qué hay dentro

| Archivo | Qué es |
| --- | --- |
| `index.html` | La página completa: estructura, estilos y JavaScript. Es el único archivo que hay que tocar para cambiar textos, precios o fotos. |
| `temporadas.css` | Decoración por época del año: Navidad, Halloween, San Valentín, Aniversario. Es independiente del diseño base. |
| `img/` | Fotos de producto y de finca en WebP, las ramas y la guirnalda de Navidad en SVG, los iconos y la portada para compartir. |
| `vercel.json` | Controla la caché del navegador: las imágenes se guardan un año, el HTML nunca, para que los cambios se vean en cuanto se publican. |
| `robots.txt`, `sitemap.xml` | Para buscadores. |

## Dónde está publicado

En Vercel, conectado a este repositorio, con el dominio **www.legendario1835.com**. El dominio apunta a Vercel con un registro A y un CNAME; su DNS se administra en Google Cloud DNS, donde también están los registros del correo de Google Workspace.

El correo de la empresa, `comercio@legendario1835.com`, usa el mismo dominio a través de Google Workspace. Sus registros MX y TXT viven en esa misma zona DNS y no deben tocarse al cambiar la web.

## Cómo cambiar cosas

**Precios.** Están escritos en `index.html` en los elementos con `data-pz`: `p250`, `p500`, `p2500` y `cr`. Hay que cambiarlos en todos los sitios donde aparece cada uno.

**Temporada.** Para activar la decoración de Navidad para todos los visitantes, se le pone la clase a la etiqueta `<body>` de `index.html`:

```html
<body class="temp-navidad">
```

Las opciones son `temp-navidad`, `temp-halloween`, `temp-sanvalentin` y `temp-aniversario`. Sin clase, la página se ve normal. Navidad está terminada; las otras tres son borradores que por ahora solo cambian el color de acento.

Abriendo la página con `#temporadas` al final del enlace aparece un selector flotante para probar las temporadas sin publicarlas. Solo afecta a ese navegador.

**Fichas de etiqueta.** Al pulsar una bolsa se abre la información de su etiqueta. Esos datos están en el objeto `ETQ` dentro del `<script>` de `index.html`.

## Cómo verlo en local

```
python3 -m http.server 8000
```

y abrir `http://localhost:8000`. Abrir el `index.html` directamente con doble clic también funciona, aunque algunas cosas se comportan mejor servidas por HTTP.

## Paleta

Los colores de la marca están medidos y documentados aparte, en el sistema de marca de Legendario 1835. Los tokens que usa esta página están al principio del `<style>` de `index.html`, en el bloque `:root`.
