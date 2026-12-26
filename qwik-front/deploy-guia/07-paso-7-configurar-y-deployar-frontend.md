# Paso 7: Configurar y deployar frontend

> **Descripcion corta:** Variables de entorno, build y deploy en Cloudflare Pages.
>
> **Descripcion larga:** Séptimo paso de la guía de deploy: apuntar `VITE_API_BASE_URL` al Worker de Cloudflare (reemplaza al backend anterior `ms-encuesta`) y fijar `VITE_GOOGLE_MAPS_APIKEY` en `.env`, ejecutar `npm run build` y desplegar `dist/` en Pages con Wrangler, integración Git o carga manual.

## 7.1 Actualizar variables de entorno

En la raíz del proyecto Qwik, edita `.env`:

```bash
# Antes (backend anterior)
# VITE_API_BASE_URL=https://ms-encuesta.tellevoapp.com:443

# Nuevo (Worker de Cloudflare)
VITE_API_BASE_URL=https://encuesta-worker.tu-subdomain.workers.dev
VITE_GOOGLE_MAPS_APIKEY=AIzaSyDzPh8jhXNP1fHcHJhch8QTutTbdmCai40
```

## 7.2 Build de producción

```bash
cd ..  # volver a raíz si estás en encuesta-worker/
npm run build
```

Esto genera la carpeta `dist/` con el bundle de producción.

## 7.3 Deploy en Cloudflare Pages

**Opción A: Wrangler CLI**
```bash
npx wrangler pages deploy dist
```

**Opción B: Git integration**
Conecta el repositorio Git a Cloudflare Pages para deploy automático en cada push.

**Opción C: Drag & Drop**
En el dashboard de Cloudflare Pages, crea un proyecto nuevo y sube la carpeta `dist/` como zip.

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
