# NaN LibreChat para Coolify

Stack listo para desplegar **LibreChat + NaN** en **Coolify**.

## Qué incluye

- LibreChat
- Admin Panel
- Nginx reverse proxy con un solo dominio
- MongoDB
- Meilisearch
- PGVector + RAG API
- Configuración de **NaN** como endpoint OpenAI-compatible
- Carpeta `skill/` para tus skills Markdown de LibreChat

## Despliegue en Coolify

1. Crea una app nueva desde este repo.
2. Elige **Docker Compose**.
3. Expón solo el servicio `proxy`.
4. Añade las variables de `.env.example`.
5. Pon tu dominio en `DOMAIN_CLIENT`.
6. Añade tu `NAN_API_KEY`.
7. Deploy.

> En Coolify, el servicio `proxy` **no debe publicar `80:80`** en el host.
> El enrutado público lo hace el proxy de Coolify mediante el dominio asignado.

## Variables mínimas

Coolify puede generarte automáticamente estos secretos:

- `CREDS_KEY`
- `CREDS_IV`
- `JWT_SECRET`
- `JWT_REFRESH_SECRET`
- `MEILI_MASTER_KEY`
- `ADMIN_PANEL_SESSION_SECRET`

Si los dejas vacíos, el compose usa las Magic Environment Variables de Coolify.

## Si prefieres fijarlos manualmente

```bash
openssl rand -hex 32
openssl rand -hex 16
```

## Rutas públicas

- `/` → LibreChat
- `/admin/` → Admin Panel

## Endpoint NaN

La configuración está en `librechat.yaml`:

- Base URL: `https://api.nan.builders/v1`
- API key: `NAN_API_KEY`

## Skills propias

Guarda tus skills en `skill/`.

LibreChat las leerá dentro de `/app/skill`.

## Archivos clave

- `docker-compose.yml` — stack para Coolify
- `nginx/default.conf` — reverse proxy para `/` y `/admin/`
- `.env.example` — variables a copiar en Coolify
- `librechat.yaml` — config de LibreChat + endpoint NaN
- `skill/README.md` — cómo meter tus skills
