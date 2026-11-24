# Paso 2: Crear base de datos D1

> **Descripcion corta:** Creación de la base de datos D1.
>
> **Descripcion larga:** Segundo paso de la guía de deploy: crear la base D1 con `npx wrangler d1 create encuestas-db`, copiar el `database_id` que devuelve (se usa en el paso 3) y mantener el nombre alineado con `database_name` de `wrangler.toml`.

Crea la base de datos SQLite distribuida en Cloudflare.

```bash
npx wrangler d1 create encuestas-db
```

**Salida esperada:**
```
✅ Successfully created DB 'encuestas-db'
database_id = xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**⚠️ Importante:** Copia el `database_id` (UUID). Lo necesitarás en el paso 3.

**Nota:** El nombre `encuestas-db` debe coincidir con `database_name` en `wrangler.toml`.

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
