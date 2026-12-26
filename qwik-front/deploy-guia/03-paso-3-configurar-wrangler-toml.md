# Paso 3: Configurar wrangler.toml

> **Descripcion corta:** Configuración de wrangler.toml.
>
> **Descripcion larga:** Tercer paso de la guía de deploy: reemplazar `PENDING_CREATION` por el `database_id` real en el binding `DB` de `encuesta-worker/wrangler.toml`, con el antes y después del bloque `[[d1_databases]]`.

Abre `encuesta-worker/wrangler.toml` y reemplaza `PENDING_CREATION` con el `database_id` real.

**Antes:**
```toml
[[d1_databases]]
binding = "DB"
database_name = "encuestas-db"
database_id = "PENDING_CREATION"
```

**Después:**
```toml
[[d1_databases]]
binding = "DB"
database_name = "encuestas-db"
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

**Guarda el archivo.**

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
