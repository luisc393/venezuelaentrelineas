# Venezuela Entrelíneas

- Sitio Jekyll publicado con GitHub Pages (build nativo de Pages, sin Actions). El dominio venezuelaentrelineas.com está en Namecheap y apunta aquí vía el archivo `CNAME`.
- Todo el contenido va en español. Tono: positivo, cercano, con valores.
- Enfoque (Luis, 2026-12-10): la fundación hace material educativo y rescata y resguarda archivos históricos (sección /archivo/: Mi Film, Vértice, Leer Entrelíneas). Por ahora el sitio no se presenta como medio de "noticias buenas".
- Noticias: `_posts/AAAA-MM-DD-slug.md` con front matter `layout: post`, `title`, `categoria`, `resumen`, `autor` y opcional `imagen`. Ver README.md.
- Imágenes en `assets/img/`, optimizadas (ancho máximo ~1600px, JPG/WebP).
- Solo plugins permitidos por GitHub Pages (jekyll-feed, jekyll-seo-tag, jekyll-sitemap ya activos).
- El repo es público: nunca subir datos personales (cédulas, teléfonos, direcciones), claves ni documentos internos de la fundación o de Gráficas Capriles.
- Perfiles de Venezolanos Entrelíneas: `_venezolanos/slug.md` (español) y, si tiene traducción, `en/venezolanos/slug.md` (inglés, `lang: en`). Los dos se enlazan con el campo `traduccion`. Cada cambio en un perfil en español se aplica también en su versión en inglés en el mismo PR.
