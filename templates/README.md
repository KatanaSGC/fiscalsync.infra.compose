# Plantillas de Contenedores Aislados por Empresa (`HU-BASE-11`)

Cada empresa cliente corre en su propio stack aislado sin compartir contenedores ni base de datos:

1. **Empresas Pequeñas (`client-lite/`):**
   - `fiscalsync.api.client` (`.NET 10`, `DB_PROVIDER=SQLITE`, ~100 MB RAM) + SQLite local (`/data/fiscalsync.db`) + sidecar **Litestream** replicando en tiempo real hacia **Cloudflare R2** (`backups/{rtn}/fiscalsync.db`).
   - Al levantar en un host nuevo con volumen vacío, `litestream-restore` recupera la BD automáticamente desde R2 antes de iniciar la API.

2. **Empresas Medianas / On-Premise (`client-pro/`):**
   - `fiscalsync.api.client` (`.NET 10`, `DB_PROVIDER=POSTGRES`) + contenedor `postgres:19-alpine` dedicado (o RDS / Azure PostgreSQL).

3. **Frontends en el borde (Cloudflare Pages):**
   - Desplegar `fiscalsync.app.client-portal` una sola vez en Cloudflare Pages (`*.fiscalsync.hn`, costo \$0) apuntando al contenedor API de cada empresa mediante Cloudflare Tunnel.

4. **Upgrade sin pérdida de datos (`SQLite → PostgreSQL`):**
   ```bash
   podman exec fiscalsync_<slug>_api dotnet FiscalSync.Client.Api.Host.dll \
     --migrate-db \
     --source-conn "Data Source=/data/fiscalsync.db" \
     --target-conn "Host=<pg-host>;Port=5432;Database=<db>;Username=<user>;Password=<pass>"
   ```
