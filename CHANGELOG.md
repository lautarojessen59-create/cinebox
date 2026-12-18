# Changelog

## 2.1.0 — 2026-12-17

- Preferencias de audio y subtítulos con español por defecto: panel "Ajustes" en el encabezado y barra "Cambiar" en la ficha del título; se guardan en `localStorage` (`cinebox:prefs:v1`) y se mantienen al recargar.
- Audio: Español, Inglés, Portugués, Francés, Italiano, Alemán, Japonés, Idioma original. Subtítulos: Español, Inglés, Portugués, Francés, Sin subtítulos.
- Los servidores embebidos reciben la preferencia de idioma como parámetro de mejor esfuerzo (`lang`/`sub` en VidFast, VidLink y VidNest; `ds_lang` en VidSrc y VidSrc 2); al cambiarla se remonta el reproductor. La ficha aclara que la disponibilidad depende del servidor y que las pistas también se cambian desde el reproductor.
- Subtítulos en clásicos de Internet Archive: detección de `.srt`/`.vtt`, descarga por el espejo CORS, conversión SubRip→WebVTT en el navegador, `<track>` con selección por idioma preferido y aviso en la ficha cuando no hay pista del idioma pedido o el archivo no declara idioma. El audio de los clásicos sigue siendo el original.
- Nueva sección Anime: catálogo Cinemeta con `genre=Anime` (series y películas), filtros de tipo (Todo/Series/Películas), orden (Tendencias/Mejor valoradas) y 15 géneros en el cliente, deduplicación, "Cargar más" y scroll infinito, con avisos de filtro agotado.
- Catálogo ampliado a 48 filas: nuevas filas de películas (Aventura, Crimen, Misterio, Fantasía, Guerra, Western, Joyas ocultas y Aclamadas que quizás no viste), de series (Ciencia ficción, Acción, Animación, Misterio, Suspenso, Terror, Fantasía, Romance, Ocultas y Aclamadas) y 4 filas de Anime. "Ciencia ficción" de series incluye Westworld (2016).
- Botón "Ver todo ›" en filas principales (Películas, Series y Anime), enlaces de navegación activos y títulos de vista dinámicos (Películas/Series) en Explorar.
- Mejoras de responsive: encabezado sin desborde en mobile, botón de ajustes con ícono, grilla de 3 columnas en Anime a 390 px, panel de ajustes y barra de preferencias adaptados; `Esc` cierra ajustes antes que la ficha.
- Documentación actualizada (README con verificación y límites conocidos).

## 2.0.0 — 2026-12-17

- Catálogo general nuevo con Cinemeta: películas y series, incluidos estrenos 2025/2026, mejor valoradas y 19/22 géneros.
- Reproductor con 5 servidores embebidos intercambiables (VidFast por defecto, VidLink, VidSrc, VidNest, VidSrc 2), probados uno por uno.
- Series: selector de temporada y lista de episodios con miniaturas, rating y sinopsis desde Cinemeta.
- Búsqueda unificada: 6 catálogos Cinemeta fusionados (hasta 120 resultados) + clásicos de Internet Archive con paginación.
- Vista "Explorar" con filtros de tipo, orden y género, y scroll infinito de a 50 títulos.
- Vista "Mi lista" completa; se migra la lista de la v1.
- Hero renovado con fondo, logo, rating, duración y acciones (Reproducir, Más información, Mi lista).
- Clásicos de Internet Archive filtrados por `format:(MPEG4)` (22.487 películas reproducibles) y rating ≥ 3.5 en la fila principal.
- Enlaces directos (`#/ver/...`) y mejoras de accesibilidad (Etiquetas ARIA, Esc, `/`, foco en el modal, menú mobile con cierre al tocar afuera).
- 25 filas en portada con carga diferida.

## 1.0.0 — 2026-12-17

- Versión inicial: catálogo de dominio público y cine subido por la comunidad desde Internet Archive.
- 13 filas, hero, Top 10, Mi lista, búsqueda paginada, reproductor con playlist multiparte.
- Publicado en GitHub Pages.
