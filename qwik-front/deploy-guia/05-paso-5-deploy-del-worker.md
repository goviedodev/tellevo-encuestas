# Paso 5: Deploy del Worker

> **Descripcion corta:** Deploy del Worker.
>
> **Descripcion larga:** Quinto paso de la guía de deploy: publicar el Worker con `npx wrangler deploy`, la salida esperada y la URL `workers.dev` que hay que copiar para configurar el frontend en el paso 7.

Compila y sube el Worker a Cloudflare.

```bash
npx wrangler deploy
```

**Salida esperada:**
```
Total Upload: xx.x KiB / gzip: xx.x KiB
Uploaded encuesta-worker (x.x sec)
Published encuesta-worker (x.x sec)
  https://encuesta-worker.tu-subdomain.workers.dev
```

**⚠️ Importante:** Copia la URL del Worker (`https://encuesta-worker....workers.dev`). La necesitarás en el paso 7.

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
