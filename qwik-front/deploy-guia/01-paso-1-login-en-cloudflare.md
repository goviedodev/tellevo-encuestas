# Paso 1: Login en Cloudflare

> **Descripcion corta:** Login en Cloudflare con wrangler.
>
> **Descripcion larga:** Primer paso de la guía de deploy (`DEPLOY.md`): autenticar `wrangler` con la cuenta de Cloudflare desde `encuesta-worker/` con `npx wrangler login` y comprobar la sesión con `npx wrangler whoami`.

Autentica `wrangler` con tu cuenta de Cloudflare.

```bash
cd encuesta-worker
npx wrangler login
```

Esto abrirá un navegador. Autoriza el acceso y vuelve a la terminal.

**Verificación:**
```bash
npx wrangler whoami
```
Debe mostrar tu email de Cloudflare.

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
