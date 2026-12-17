# fiscalsync.infra.compose

Orquestación local y configuración de contenedores para el ecosistema **FiscalSync (Fase 1)** mediante **Podman Compose**.

## Servicios Orquestados

* **PostgreSQL 19** — Esquemas aislados `platform_admin_schema` y `print_shop_schema` (`FORCE RLS`, `SOFT_DELETE_ONLY`, roles sin `SUPERUSER`/`BYPASSRLS`/`DELETE`/`TRUNCATE`).
* **S3 / MinIO local** — Almacenamiento de logotipos de imprentas y empresas clientes.
* **`fiscalsync-api-core`** — Monolito Modular .NET 10 LTS (`USER app`).
* **`fiscalsync-admin-web`** — Portal de Administración de la Empresa (`USER app`).
* **`fiscalsync-partner-web`** — Portal de Imprentas (`USER app`).

## Configuración Inicial (Zero-Secrets)

1. Copiar `.env.example` a `.env` (nunca versionar `.env`).
2. Definir llaves criptográficas válidas (mínimo 256 bits / 32 bytes para `AES-256-GCM`), secretos JWT y credenciales locales.

## Comandos de Desarrollo y Despliegue Local

```bash
# Levantar toda la plataforma
podman-compose up -d --build

# Reconstruir y recrear un servicio específico (obligatorio tras cambios)
podman-compose up -d --build --force-recreate --no-deps <service-name>

# Ver logs
podman-compose logs -f <service-name>
```

## Reglas de Seguridad

* **Zero-Secrets:** Prohibido incluir contraseñas, tokens o llaves reales en el repositorio.
* Todos los contenedores de aplicación ejecutan bajo usuario no-root (`USER app`).
