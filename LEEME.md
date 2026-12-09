# drike.es — web lista para publicar

Web estática (no necesita compilarse).

- `index.html`: la página (intro, portada con órbita, póster "Creado para crear" con collage, Polaroid 3D, Trabajo, Info, Aviso legal y Privacidad).
- `assets/`: fuentes, imágenes y motor 3D (three.js r128), todo local.
- `media/`: loops de cada proyecto y sus pósters.
- `og.jpg`, `favicon-*.png`, `apple-touch-icon.png`, `favicon.ico`: imagen para compartir e iconos.
- `robots.txt`, `sitemap.xml`: para Google.

## Publicar
1. Subir esta carpeta a un repositorio de GitHub (rama main).
2. Vercel → Add New → Project → importar el repositorio. Framework Preset: Other. Sin Build Command. Output Directory: la raíz (vacío).
3. Vercel → proyecto → Settings → Domains → agregar `drike.es` y `www.drike.es`.
4. DonDominio → drike.es → Zona DNS: registro A `@` con el valor que indique Vercel (normalmente 76.76.21.21) y CNAME `www` con el valor que indique Vercel. Borrar otros registros A/AAAA de `@` y `www` que apunten a otro sitio.
