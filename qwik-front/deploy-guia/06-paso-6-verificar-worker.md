# Paso 6: Verificar Worker

> **Descripcion corta:** Verificación del Worker: health check, email, encuesta de prueba y duplicado.
>
> **Descripcion larga:** Sexto paso de la guía de deploy, previo a conectar el frontend: pruebas con curl del Worker (health check en `/`, `email_exists` para un email inexistente, creación de una encuesta de prueba en `avanza` y verificación de que el mismo email ahora figura como duplicado).

Antes de conectar el frontend, verifica que el Worker responde correctamente.

## 6.1 Health check
```bash
curl https://encuesta-worker.tu-subdomain.workers.dev/
```

**Respuesta esperada:**
```json
{
  "service": "encuesta-worker",
  "status": "ok",
  "version": "1.0.0",
  "endpoints": [...]
}
```

## 6.2 Verificar email (no existe)
```bash
curl "https://encuesta-worker.tu-subdomain.workers.dev/api/v1/encuestas/avanza/email_exists?email=test@example.com"
```

**Respuesta esperada:**
```json
{"exists": false}
```

## 6.3 Crear encuesta de prueba
```bash
curl -X POST https://encuesta-worker.tu-subdomain.workers.dev/api/v1/encuestas/avanza \
  -H "Content-Type: application/json" \
  -d '{
    "FECHA": "2026-04-23T12:00:00Z",
    "EMAIL": "test@example.com",
    "EMPRESA": "TestCorp",
    "TIPO_TRANSPORTE": "pie",
    "ORIGEN": "Santiago Centro",
    "DESTINO": "Las Condes",
    "DIAS_ESPECIFICOS": "Lunes, Martes",
    "COMBUSTION": "No Aplica",
    "TIEMPO_TRABAJO": "-15min"
  }'
```

**Respuesta esperada:**
```json
{"id": 1, "message": "Encuesta guardada correctamente"}
```

## 6.4 Verificar duplicado
```bash
curl "https://encuesta-worker.tu-subdomain.workers.dev/api/v1/encuestas/avanza/email_exists?email=test@example.com"
```

**Respuesta esperada:**
```json
{"exists": true}
```

---

[Guía de Deploy — Encuesta Movilidad (Worker + D1 + Pages)](../DEPLOY.md)
