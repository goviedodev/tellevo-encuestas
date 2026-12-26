# Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)

> **Descripcion corta:** Guía paso a paso para desplegar la encuesta de movilidad con Worker, D1 y Pages en Cloudflare.
>
> **Descripcion larga:** Cubre el login con `wrangler`, la creación de la base D1, la configuración de `wrangler.toml`, las migraciones y el deploy del Worker. Incluye la verificación del Worker (health check, email inexistente, encuesta de prueba, duplicado) y la configuración y deploy del frontend en Pages, más la verificación end-to-end, el troubleshooting, los comandos útiles y las URLs de referencia. Este documento es ahora un indice; el contenido vive en los documentos hijos listados abajo.

> **Prerrequisito:** Tener una cuenta en [Cloudflare](https://dash.cloudflare.com) y [wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/) instalado.

| Documento | De que trata |
|---|---|
| [Paso 1: Login en Cloudflare](deploy-guia/01-paso-1-login-en-cloudflare.md) | Login en Cloudflare con wrangler. |
| [Paso 2: Crear base de datos D1](deploy-guia/02-paso-2-crear-base-de-datos-d1.md) | Creación de la base de datos D1. |
| [Paso 3: Configurar wrangler.toml](deploy-guia/03-paso-3-configurar-wrangler-toml.md) | Configuración de wrangler.toml. |
| [Paso 4: Aplicar migraciones](deploy-guia/04-paso-4-aplicar-migraciones.md) | Aplicación de migraciones. |
| [Paso 5: Deploy del Worker](deploy-guia/05-paso-5-deploy-del-worker.md) | Deploy del Worker. |
| [Paso 6: Verificar Worker](deploy-guia/06-paso-6-verificar-worker.md) | Verificación del Worker: health check, email, encuesta de prueba y duplicado. |
| [Paso 7: Configurar y deployar frontend](deploy-guia/07-paso-7-configurar-y-deployar-frontend.md) | Variables de entorno, build y deploy en Cloudflare Pages. |
| [Paso 8: Verificar end-to-end](deploy-guia/08-paso-8-verificar-end-to-end.md) | Verificación end-to-end. |
| [Troubleshooting](deploy-guia/09-troubleshooting.md) | Solución de errores frecuentes. |
| [Comandos útiles](deploy-guia/10-comandos-utiles.md) | Comandos útiles. |
| [URLs de referencia](deploy-guia/11-urls-de-referencia.md) | URLs de referencia. |
