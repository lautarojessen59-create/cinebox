# CINEBOX — cine gratis estilo Netflix sobre Internet Archive

Sitio estático de una sola página (`index.html`) que muestra películas subidas por la comunidad y de dominio público, con estética Netflix (hero destacado, filas por género, Top 10, hover con acciones, ficha en modal y reproductor integrado).

No tiene backend propio: el navegador consulta la API pública de Internet Archive y reproduce los archivos directamente desde los servidores de Archive.org. No hay claves, cuentas ni build step.

## Cómo funciona

- **Búsqueda**: `https://archive.org/advancedsearch.php` (JSON, CORS `*`) con colecciones y materias de Archive.org.
- **Ficha y video**: `https://archive.org/metadata/{id}` para listar archivos; se elige el mejor video (prioridad MP4 h.264 → MP4 → M4V → WebM → OGV) y se arma la URL `https://archive.org/download/{id}/{archivo}`.
- **Portadas**: `https://archive.org/services/img/{id}`.
- **Multiparte**: si la copia está partida (`1of5`, `part1`, etc.) se arma una playlist automática y el reproductor encadena las partes con badge "Parte X de N".
- **Mi lista**: se guarda en `localStorage` (`cinebox:list`).
- **Búsqueda**: input del header; Enter busca, "Cargar más" pagina de a 24.
- **Sorpréndeme**: abre una película al azar de tendencias.
- **Teclado**: `Esc` cierra el modal; `/` enfoca la búsqueda.

## Probar local

Doble clic en `index.html` alcanza (Archive.org permite CORS desde cualquier origen). Si preferís servidor:

```powershell
cd <carpeta-del-proyecto>
python -m http.server 8765
# abrir http://127.0.0.1:8765
```

## Publicar (URL pública)

El sitio no necesita configuración: cualquier hosting estático sirve.

- **Netlify (30 s)**: entrar a https://app.netlify.com/drop y arrastrar la carpeta `cinebox`. Netlify da una URL `https://<nombre>.netlify.app`.
- **Vercel**: `npx vercel --prod` dentro de la carpeta (o importar el repo en vercel.com).
- **Cloudflare Pages**: https://pages.cloudflare.com → "Direct Upload" → arrastrar la carpeta.
- **GitHub Pages**: subir `index.html` a un repo y activar Pages (Settings → Pages → Deploy from branch).

No hace falta `netlify.toml`, ni build command, ni variables de entorno.

## Personalizar filas

En `index.html`, dentro del `<script>`, está `ROW_DEFS`. Cada fila es un objeto:

```js
{ id:'scifi', title:'Ciencia ficción', q:'mediatype:movies AND subject:"science fiction"', sort:'downloads desc', count:24 }
```

- `q`: consulta en la sintaxis de Archive.org (colecciones `collection:feature_films`, `collection:silent_films`, materias `subject:"film noir"`, rangos `year:[1950 TO 1959]`, etc.).
- `sort`: `downloads desc`, `publicdate desc`, `rating desc`, etc.
- `count`: cantidad de tarjetas.
- `top10: true` + `from:'trending'`: fila Top 10 numerada.
- `local: true`: fila "Mi lista".

El hero usa `TRENDING_Q` y elige al azar entre las primeras 16 películas con rating ≥ 3.4, año y descripción decente, filtradas para que no salgan títulos subidos de tono en el banner.

## Fuentes investigadas (diciembre 2026)

Archive.org (los números son de su propia API):

- `collection:feature_films AND mediatype:movies`: 30.717 películas.
- `mediatype:movies AND subject:"science fiction"`: 9.078.
- `collection:feature_films AND subject:horror`: 1.227.
- `collection:feature_films AND subject:"film noir"`: 1.195.
- `collection:feature_films AND subject:comedy`: 1.736.
- `collection:feature_films AND subject:drama`: 3.583.
- `collection:feature_films AND subject:western`: 726.
- `collection:silent_films`: 3.524.
- `mediatype:movies AND subject:animation`: 133.262.
- `collection:feature_films AND year:[1950 TO 1959]`: 2.203.
- CORS verificado en `advancedsearch.php` y `/metadata`: `Access-Control-Allow-Origin: *`. Streams verificados con `Range` (HTTP 206, `video/mp4`, `Accept-Ranges: bytes`).

GitHub (búsqueda vía API, repos relevantes encontrados):

- `yelabb/cinedantan` (58★) — streaming de películas de dominio público desde Archive.org; referencia de fuentes.
- `select/movies-deluxe` (19★) — catálogo de películas libres de Archive.org y YouTube.
- `samuelpetroline/stremio-archive.org-addon` (6★) — addon de Stremio con contenido de Archive.org.
- `GorvGoyl/Clone-Wars` (37.390★) — lista de clones open source (incluye clones de Netflix).
- `SheerWill007/Netflex` (6★) — frontend Next.js + API Express con HLS (necesita backend propio; descartado para este sitio sin servidor).

GitHub no sirve para alojar el catálogo en sí (límite de tamaño por repo, archivos grandes bloqueados y reclamos DMCA); Archive.org es el que da streaming directo y gratuito con rango HTTP. GitHub quedó como referencia de UI y fuentes, no como origen de video.

## Límites conocidos

- Las portadas de `services/img/{id}` son miniaturas de ~180 px; se ven bien en tarjetas 16:9 (estilo Netflix) y el hero las desenfoca como fondo. No hay pósters en alta resolución sin consultar metadatos ítem por ítem.
- Algunas copias solo tienen formatos no reproducibles por navegador (`.avi`, `.mpg`, `.mkv`): el modal muestra "Esta copia no tiene video reproducible" y el enlace a la ficha en Archive.org.
- Algunas copias están divididas en partes: se reproducen encadenadas automáticamente.
- El catálogo depende de la disponibilidad de Archive.org; si la API falla, cada fila muestra "Reintentar".
- Si el navegador bloquea el autoplay del botón "Reproducir" del hero, el video queda cargado con los controles visibles para darle play manual.
- La búsqueda libre usa la sintaxis de Archive.org; caracteres raros (comillas, dos puntos) pueden romper la consulta y mostrar el cartel de error.

## Archivos

- `index.html` — todo el sitio (HTML + CSS + JS, sin dependencias).
- `README.md` — este documento.
