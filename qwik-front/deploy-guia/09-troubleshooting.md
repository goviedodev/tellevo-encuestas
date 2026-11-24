# Troubleshooting

> **Descripcion corta:** Solución de errores frecuentes.
>
> **Descripcion larga:** Errores frecuentes del deploy con su causa y solución: `database_id not found`, `No such table`, CORS sin `access-control-allow-origin`, `Failed to fetch` por `VITE_API_BASE_URL` incorrecta y fallos de TypeScript en el build.

## Error: "database_id not found"
**Causa:** El `database_id` en `wrangler.toml` no es válido o la DB no existe.
**Solución:**
```bash
npx wrangler d1 list
# Verifica que 'encuestas-db' aparezca. Si no, vuelve al Paso 2.
```

## Error: "No such table: encuestas_avanza"
**Causa:** Las migraciones no se aplicaron.
**Solución:**
```bash
npx wrangler d1 migrations apply encuestas-db
```

## Error CORS en el frontend
**Causa:** El Worker no devuelve headers CORS correctos.
**Verificación:**
```bash
curl -I https://encuesta-worker.tu-subdomain.workers.dev/api/v1/encuestas/avanza/email_exists?email=test@test.com
```
Debe incluir `access-control-allow-origin: *`.

Si falta, verifica que `src/index.ts` tenga:
```typescript
app.use('*', cors({ origin: '*', ... }));
```

## Error: "Failed to fetch" en el frontend
**Causa:** El `VITE_API_BASE_URL` apunta a una URL incorrecta.
**Solución:** Verifica que `.env` tenga la URL del Worker (sin barra final).

## Error de TypeScript al build
```bash
cd encuesta-worker && npx tsc --noEmit
cd .. && npm run build.types
```
Ambos deben pasar sin errores antes de deployar.

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
