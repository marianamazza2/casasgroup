# Apps Script — Webhook Sheet → hosting (Fase 1, Paso 6)

`Code.gs` es el script que va pegado dentro del Google Sheet (**Extensiones → Apps Script**).
No corre en este repo: vive en el Sheet. Se versiona acá para tener una copia canónica.

## Qué hace

Edición en el Sheet → llama al **Deploy Hook** del hosting → se relanza el build
(`npm run build`, que corre `scripts/buildData.mjs`) → web actualizada en ~1 min.

## Mejoras sobre la versión simple de la propuesta

- **Debounce (`ESPERA_MINUTOS = 2`):** agrupa una ráfaga de ediciones en un solo
  rebuild. Sin esto, cargar las 22 columnas de un inmueble dispararía ~22 builds
  (gasta minutos de build del plan gratuito).
- **Menú `Casas Group → Publicar ahora`:** fuerza un rebuild a mano. Útil cuando
  reordenás/cambiás fotos en Cloudinary, que **no** edita el Sheet y por lo tanto no
  dispara el trigger automático.

## Validación de coordenadas

El mismo archivo valida `lat`/`lng` mientras se escriben (trigger simple `onEdit`,
no hace falta instalarlo):

- Fuera del área de trabajo (lat 40.4–42.9, lng 0.1–3.4) → celda **roja** + nota
  explicando el problema y, si se puede deducir, el valor probable.
- **lat y lng invertidos** o **punto decimal corrido** con una única lectura
  posible → los corrige y deja la celda **ámbar** con una nota de qué cambió.
  Si hay más de una lectura posible, no adivina: marca en rojo y ofrece las opciones.
- La coordenada se trata como **par**: si una mitad no tiene arreglo claro, no se
  toca ninguna de las dos.
- Menú **Casas Group → Revisar coordenadas de todas las filas** para repasar lo ya cargado.

Poné `AUTOCORREGIR = false` si preferís que solo marque y nunca modifique datos.
El rango vive en `COORD_AMBITO` y debe coincidir con `AMBITO` en `scripts/buildData.mjs`.

## Instalación

1. Crear el Deploy Hook en el hosting sobre la rama de producción y copiar la URL:
   - **Cloudflare Pages:** Settings → Builds & deployments → Deploy hooks.
   - **Vercel:** Settings → Git → Deploy Hooks.
2. Sheet: **Extensiones → Apps Script** → pegá `Code.gs`.
3. Reemplazá `DEPLOY_HOOK_URL` (línea 23) por la URL del paso 1.
4. Elegí la función `instalar` en el editor y tocá ▶ una vez (autorizá los permisos).

Pasos detallados (variables de entorno y prueba end-to-end): ver `GUIA_PROBAR_FLOW.md`,
Parte E. Para la migración a Cloudflare Pages, incluido el período en que conviene
disparar los dos hooks a la vez: ver `MIGRACION_CLOUDFLARE.md`, Fase 5.
