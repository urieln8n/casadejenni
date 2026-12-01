# La Casa de Jenni — web premium 3D (demo)

Pollo payés relleno y tartas caseras por encargo. Web de una sola página con la tarta en 3D,
la carta con precios y pedido por WhatsApp.

Todo lo que se publica está en `public/` (Cloudflare lo sirve según `wrangler.jsonc`).

- `index.html` — la web
- `antes-despues.html` — comparación con la web estándar
- `aviso-legal.html`, `privacidad.html`, `cookies.html` — páginas legales (faltan los datos del titular)
- `motor-3d/` — motor 3D y pedido por WhatsApp · `libs/` — librerías y fuentes locales (sin CDN ni Google)
- `assets/` — fotos, logo y modelo 3D (`producto.glb`)

Es una DEMO: lleva `noindex` y `robots.txt` para que Google no la indexe todavía.
La versión definitiva se genera con el Kit Webs 3D: `empaquetar-web.mjs --final`.

Pendiente: foto de Jenni, foto del pollo abierto con relleno y raciones, alérgenos, datos legales del titular y registro sanitario.
`assets/jenni.css` es la capa propia de la web (portada con foto, franja de datos, huecos `.jn-hueco`).

## Rama rediseno-confianza
Rediseño completo sin motor 3D: `index.html` + `jenni.css` sobre `tokens.css` y `base.css` (Hallmark, dirección propia "mantel de domingo": crema, rojo lazo y dorado). Fuentes en `fonts/`, fotos recortadas en `img/`.
La web anterior en 3D sigue en `main`; `motor-3d/` y `libs/` ya no se cargan desde la portada.
