# Web de Group Casas — groupcasas.com

Código fuente de la web de Group Casas. Es una web estática: en cada publicación se
leen los inmuebles del Google Sheet y sus fotos de Cloudinary, y se generan todas las
páginas. No hay servidor ni base de datos que mantener.

## Cómo funciona

```
Google Sheet (inmuebles) ──┐
                           ├─► build (npm run build) ─► páginas estáticas ─► hosting ─► groupcasas.com
Cloudinary (fotos) ────────┘
```

1. El equipo carga o edita inmuebles en el **Google Sheet**.
2. Un **Apps Script** dentro del Sheet avisa al hosting (Deploy Hook) y se relanza el
   build. También hay un relanzamiento automático cada noche a las 04:00 y un menú
   **Casas Group → Publicar ahora** para forzarlo a mano.
3. El build (`scripts/buildData.mjs`) lee el Sheet, busca las fotos de cada inmueble en
   Cloudinary y genera `src/lib/generatedProperties.ts` y `public/sitemap.xml`.
4. Vite arma la web y el hosting la publica. Tarda alrededor de un minuto.

Si el build detecta un problema (falta la URL del Sheet, no encuentra ninguna foto, no
hay inmuebles publicados) se cancela y **queda en línea la última versión buena**.

## Servicios que usa

| Servicio | Para qué |
|---|---|
| GitHub | Guarda el código. Cada cambio en la rama `main` publica la web. |
| Hosting (Cloudflare Pages) | Construye y sirve la web. |
| Google Sheet + Apps Script | Fuente de los inmuebles y aviso de publicación (`scripts/apps-script/`). |
| Cloudinary | Fotos de los inmuebles, una carpeta por inmueble. |
| MapTiler | Mapa interactivo de zonas. |
| DonWeb | Registro del dominio groupcasas.com. |

## Variables de entorno

Las cinco que hacen falta están explicadas en [`.env.example`](.env.example). En el hosting
se cargan en **Production** y en **Preview**.

## Trabajar en local

Requisitos: Node 24 (ver `.node-version`).

```bash
npm install
cp .env.example .env.local   # y completar los valores
npm run dev                  # web en http://localhost:5173
npm run build                # build completo, igual que en el hosting
```

Sin variables también funciona: el build local genera la web sin inmuebles.

## Estructura

| Carpeta | Contenido |
|---|---|
| `src/routes/` | Una página por archivo (inicio, propiedades, servicios, etc.). |
| `src/components/` | Piezas reutilizables de la interfaz. |
| `src/lib/` | Datos y utilidades. `generatedProperties.ts` lo escribe el build: no se edita a mano. |
| `scripts/` | Build de datos, cabeceras de cada página, optimización de imágenes, Apps Script. |
| `public/` | Imágenes y archivos que se publican tal cual, incluidos `_redirects` y `_headers`. |

## Configuración del hosting

- **Cloudflare Pages:** comando de build `npm run build`, carpeta de salida `dist`, rama `main`.
  Las redirecciones están en `public/_redirects` y las cabeceras en `public/_headers`.
- `vercel.json` es la configuración equivalente del hosting anterior (Vercel).
