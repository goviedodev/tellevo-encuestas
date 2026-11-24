# Comandos útiles

> **Descripcion corta:** Comandos útiles.
>
> **Descripcion larga:** Tabla de comandos frecuentes de `wrangler` para este proyecto: `wrangler dev` (Worker local), `wrangler tail` (logs en vivo), consultas directas a D1 con `d1 execute`, backup manual y listado de migraciones.

| Comando | Descripción |
|---------|-------------|
| `npx wrangler dev` | Levanta Worker en modo desarrollo local |
| `npx wrangler tail` | Muestra logs en tiempo real del Worker deployado |
| `npx wrangler d1 execute encuestas-db --command="SELECT * FROM encuestas_avanza;"` | Query directo a D1 |
| `npx wrangler d1 backup create encuestas-db` | Backup manual de la DB |
| `npx wrangler d1 migrations list encuestas-db` | Listar migraciones aplicadas |

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
