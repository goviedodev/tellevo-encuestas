# Paso 4: Aplicar migraciones

> **Descripcion corta:** Aplicación de migraciones.
>
> **Descripcion larga:** Cuarto paso de la guía de deploy: aplicar con `npx wrangler d1 migrations apply encuestas-db` la migración `V1__init.sql` y verificar que existan las tablas `encuestas_avanza` y `encuestas_movilidad`.

Ejecuta el SQL de creación de tablas en la base de datos D1.

```bash
npx wrangler d1 migrations apply encuestas-db
```

Wrangler detectará automáticamente el archivo `src/db/migrations/V1__init.sql` y lo ejecutará.

**Verificación (opcional):** Puedes verificar las tablas creadas:
```bash
npx wrangler d1 execute encuestas-db --command="SELECT name FROM sqlite_master WHERE type='table';"
```

Debe mostrar:
```
encuestas_avanza
encuestas_movilidad
```

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
