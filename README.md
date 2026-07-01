# NaN LibreChat para Coolify

Stack listo para desplegar **LibreChat + NaN** en **Coolify**.

## Qué incluye

- LibreChat
- Admin Panel
- MongoDB
- Meilisearch
- PGVector + RAG API
- Configuración de **NaN** como endpoint OpenAI-compatible
- Carpeta `skill/` para tus skills Markdown de LibreChat

## Despliegue en Coolify

1. Crea una app nueva desde este repo.
2. Elige **Docker Compose**.
3. Añade las variables de `.env.example`.
4. Pon tu dominio en `DOMAIN_CLIENT`.
5. Añade tu `NAN_API_KEY`.
6. Deploy.

## Variables mínimas

Genera secretos fuertes para:

- `CREDS_KEY`
- `CREDS_IV`
- `JWT_SECRET`
- `JWT_REFRESH_SECRET`
- `MEILI_MASTER_KEY`
- `ADMIN_PANEL_SESSION_SECRET`

## Comandos útiles para generar secretos

```bash
openssl rand -hex 32
openssl rand -hex 16
```

## Endpoint NaN

La configuración está en `librechat.yaml`:

- Base URL: `https://api.nan.builders/v1`
- API key: `NAN_API_KEY`

## Skills propias

Guarda tus skills en `skill/`.

LibreChat las leerá dentro de `/app/skill`.

## Archivos clave

- `docker-compose.yml` — stack para Coolify
- `.env.example` — variables a copiar en Coolify
- `librechat.yaml` — config de LibreChat + endpoint NaN
- `skill/README.md` — cómo meter tus skills
