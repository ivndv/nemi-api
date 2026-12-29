# AGENTS.md — Nemi API (`nemi-api`)

## 1. Visión general

**nemi-api** es la API REST de **Nemi**, la plataforma interna de TI para administrar el ciclo de vida de los activos tecnológicos de una organización: hardware, software, licencias, garantías, mantenimientos, solicitudes e incidencias.

- **Propósito:** gestionar el ciclo de vida de los activos TI (hardware, software, licencias, garantías, mantenimientos, solicitudes e incidencias) con seguridad por roles.
- **Dominio:** `https://api.tu-dominio.com` (placeholder; el real vive en el entorno)
- **Swagger:** `https://api.tu-dominio.com/api/docs`
- **Frontend:** `https://nemi.tu-dominio.com`
- **Repositorio:** [https://github.com/ivndv/nemi-api](https://github.com/ivndv/nemi-api)
- **Arquitectura:** `docs/diseno-y-arquitectura.md`
- **Modelo de datos:** `docs/MODELO.md`

## 2. Antes de tocar código

- Lee `docs/diseno-y-arquitectura.md`: capas, flujos, seguridad y despliegue.
- Lee `docs/MODELO.md`: es la fuente de verdad del modelo.

**CodeGraph** (índice de símbolos del repo): usa `codegraph_explore` (`query`, `maxFiles`, `projectPath`) antes de un grep masivo o de leer varios archivos; devuelve fuente verbatim, rutas de llamada e impacto.

- `codegraph sync /home/ivan/software-dev/nemi-api` tras editar, pull o cambiar de rama (incremental, uso normal).
- `codegraph index /home/ivan/software-dev/nemi-api` solo al crear el índice, tras `codegraph upgrade` o si `status` avisa `built by vX` (rebuild completo).
- `codegraph status /home/ivan/software-dev/nemi-api` para comprobar el estado.

## 3. Stack tecnológico

| Capa              | Tecnología                                         |
| :---------------- | :------------------------------------------------- |
| Runtime y gestor  | Bun `1.4.4`                                        |
| Lenguaje          | TypeScript estricto, ESM (`nodenext`)              |
| Framework         | Express `5.3`                                      |
| Base de datos     | MySQL `9`                                          |
| ORM y migraciones | Drizzle ORM `0.45.4`, Drizzle Kit `0.31.11`        |
| Validación        | Zod `4.6.7`                                        |
| Seguridad         | JWT, Helmet, `express-rate-limit`, CORS por origen |
| Hash              | Microservicio Go + Argon2id (`hash-service`)       |
| Archivos          | Cloudflare R2 (`assets-mgdc/nemi/`)                |
| Documentación     | Swagger UI + `zod-openapi`                         |
| Linter            | Biome `2.6.4`                                      |
| Despliegue        | Docker + Dokploy (webhook con Cloudflare Access)   |

## 4. Estructura del código

```text
nemi-api/
├── app.ts · server.ts     → montaje de Express y arranque/apagado ordenado
├── config/                → db.ts (pool MySQL + Drizzle), env.ts (validación con Zod)
├── middleware/            → requestId, httpLog, autenticar, permisos, validar, límites, subida
├── routes/                → contratos HTTP
├── controllers/           → traducción HTTP ↔ servicios
├── services/              → reglas de negocio y consultas
│   ├── presentacion.ts    → códigos de BD ↔ etiquetas del frontend
│   ├── eventosService.ts  → bitácora de eventos con diff
│   ├── contexto.ts        → requestId por AsyncLocalStorage
│   ├── errors.ts          → ErrorHttp (mensaje + status)
│   └── reportes/          → patrón estrategia por slug
├── schemas/               → validación Zod
├── db/                    → schema.ts (fuente de verdad), migrate.ts, seed.ts, verify.ts, reset.ts
└── drizzle/               → migraciones versionadas + snapshots
```

Reglas de capas:

- `routes` declara y aplica middlewares.
- `controllers` no contiene SQL ni reglas de negocio.
- `services` concentra consultas, transacciones y eventos.
- Toda operación que cambia datos escribe un evento en la misma transacción.
- Los errores de negocio se lanzan con `ErrorHttp` y los responde el middleware global.
- La documentación OpenAPI se genera desde Zod en `openapi/` (`bun run openapi:check`).

## 5. Arquitectura y flujo de datos

| Dimensión              | Valor                                                                                               |
| :--------------------- | :-------------------------------------------------------------------------------------------------- |
| **Tipo de aplicación** | API REST (Express 5 + Drizzle + MySQL, Docker/Dokploy)                                              |
| **Arquitectura**       | Capas `routes → controllers → services → db` + eventos                                              |
| **Modelo de datos**    | MySQL (organización, inventario, movimientos, auditoría); baja lógica                               |
| **Renderizado**        | No aplica (API)                                                                                     |
| **Estado**             | No aplica (stateless)                                                                               |
| **i18n**               | No aplica (API; mensajes en español)                                                                |
| **Auth**               | JWT + roles (`token_version`)                                                                       |
| **Rate limiting**      | Global 1000/15 min; login 5/15; subidas 20/15                                                       |
| **Validación**         | Zod + OpenAPI                                                                                       |
| **Migraciones**        | Drizzle Kit: `db:generate` + `db:migrate` (`drizzle/`); prohibido `drizzle-kit push` fuera de local |

### 5.1 Flujo de datos

```text
Cliente → routes (Zod + auth) → controllers → services (reglas + eventos) → Drizzle → MySQL
```

### 5.2 Modelo de datos

Resumen (detalle en `docs/MODELO.md`):

- **Organización:** `roles`, `sedes`, `ubicaciones` (árbol), `departamentos`, `personas`.
- **Catálogos:** `tipos_activo`, `proveedores`, `acciones`, `tipos_reporte`.
- **Inventario:** `activos`, `licencias`, `adjuntos`.
- **Movimientos:** `asignaciones`, `asignaciones_licencia`, `mantenimientos`, `solicitudes`, `incidencias`, `renovaciones_licencia`.
- **Cobertura:** `garantias`.
- **Reportes:** `tipos_reporte`, `tipos_reporte_roles`, `reportes_generados`.
- **Auditoría y sistema:** `eventos`, `configuracion`.

Reglas clave:

- Nada se borra: baja lógica con `deleted_at`.
- Una asignación activa por activo de hardware y una por asiento de licencia (índices únicos).
- Solo un mantenimiento abierto por activo.
- Garantías sin solapamiento.
- Los roles son `administrador`, `tecnico`, `almacen`, `empleado`.
- Los índices con baja lógica usan columnas generadas `*_activo`.
- El estado de una licencia se deriva de sus asientos y se sincroniza en `activos.estado`.
- Los roles viven en `roles` y `personas.rol_id`; los reportes por rol en `tipos_reporte_roles`.
- Los reportes no guardan resultados; solo auditoría en `reportes_generados`.
- Las etiquetas visibles viajan como `*_label` (`estado_label`, `tipo_label`, etc.).
- `valor_compra` es adquisición; `licencias.costo` es el costo del periodo.

**Migraciones:**

- El esquema **solo** se cambia editando `db/schema.ts` y generando una migración.
- **Prohibido `drizzle-kit push`** fuera de una base local de pruebas.
- Migraciones hacia adelante; rollback = restaurar respaldo.
- `db/seed.ts` no se ejecuta en producción.
- En producción, el contenedor ejecuta `db:migrate` antes de arrancar el servidor.

### 5.3 Endpoints

- Públicos: `GET /`, `GET /api/health`, `GET /api/doc`, `GET /api/docs/` y `POST /api/auth/login`.
- Protegidos: JWT Bearer + `permisos()` por rol; el alcance fino (empleado solo lo suyo, 404 en
  recursos ajenos) vive en `services/autorizacion.ts`.
- Referencia completa y actualizada de métodos, rutas y roles: `docs/API.md` (local) y Swagger
  `/api/docs` (generado desde Zod; verificar con `bun run openapi:check`).

## 6. Variables de entorno

| Variable                                                                                       | Descripción                                                          |
| :--------------------------------------------------------------------------------------------- | :------------------------------------------------------------------- |
| `SERVER_PORT`                                                                                  | Puerto HTTP (3030 por defecto)                                       |
| `NODE_ENV`                                                                                     | `development` / `test` / `production`                                |
| `API_PUBLIC_URL`                                                                               | URL pública de la API (OpenAPI; por defecto `http://localhost:3030`) |
| `FRONTEND_URL`                                                                                 | Origen permitido por CORS                                            |
| `CORS_ORIGINS`                                                                                 | Lista separada por comas; reemplaza a `FRONTEND_URL`                 |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`                                      | Conexión MySQL (`DB_NAME=nemi-db`)                                   |
| `JWT_SECRET`, `JWT_EXPIRES_IN`                                                                 | Firma y vigencia del token                                           |
| `HASH_SERVICE_URL`, `HASH_SERVICE_KEY`                                                         | Microservicio Argon2id                                               |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` | Credenciales y URL pública de Cloudflare R2                          |
| `REDIS_URL`                                                                                    | Redis opcional (caché y rate limit)                                  |
| `LOG_LEVEL`                                                                                    | `debug` / `info` / `warn` / `error`                                  |
| `SEED_PASSWORD`                                                                                | Contraseña de los usuarios de ejemplo (obligatoria para `db:seed`)   |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_NOMBRE`                                                | Bootstrap del primer administrador (`db:admin`)                      |

## 7. Comandos

```bash
bun run dev                # Servidor de desarrollo con recarga
bun run build              # Compilación TypeScript
bun run typecheck          # Verificación de tipos sin emitir
bun run check              # Biome (corrige)
bun run lint               # Solo lint
bun run format             # Solo formato
bun run db:generate        # Genera SQL desde schema.ts
bun run db:migrate         # Aplica migraciones
bun run db:seed            # Datos iniciales (idempotente)
bun run db:verify          # Verifica invariantes
bun run db:reset           # Borra tablas (solo local)
bun run db:studio          # Interfaz visual de Drizzle
bun run db:check           # Consistencia de migraciones
bun run db:admin           # Crea el primer administrador en una base nueva
bun run openapi:check      # Verifica la documentación OpenAPI
```

### 7.1 Puesta en marcha y verificación

- **Prerrequisitos:** Bun `1.4.4+` y MySQL `9`; opcionales Redis, credenciales de Cloudflare R2 y el microservicio de hash (`HASH_SERVICE_URL`).
- **Puesta en marcha (flujo):**

  ```bash
  bun install          # dependencias
  cp .env.example .env # ajusta credenciales
  bun run db:migrate   # migraciones
  bun run db:seed      # datos de ejemplo (desarrollo)
  bun run dev          # servidor (en producción: bun run db:admin)
  ```

- **Datos de ejemplo (seed):** los correos y la contraseña de ejemplo están en `docs/desarrollo-local.md` (privado, no versionado).
- **Base nueva en producción:** no uses `db:seed`; crea el primer administrador con `bun run db:admin` (toma `ADMIN_EMAIL`, `ADMIN_PASSWORD` y `ADMIN_NOMBRE`).
- **Verificación antes de PR:**

  ```bash
  bun run typecheck
  bunx biome ci . --assist-enabled=false
  bun run db:check
  bun run openapi:check
  ```

## 8. Convenciones y reglas críticas

### 8.1 Ejecución de checks

- No ejecutar tests ni linter de forma reactiva tras cada cambio; acumula los cambios y corre todo una sola vez al final.

### 8.2 Estilo de código

- Español en variables de negocio, comentarios y documentación.
- Tipado estricto: prohibido `any`; usa tipos inferidos de Drizzle.
- No uses navegadores headless en este backend; verifica con `curl`.

### 8.3 Reglas de negocio y seguridad

1. Usa siempre **Bun**; nunca `npm`, `yarn` ni `pnpm`.
2. Toda entrada se valida con Zod.
3. No relajes autenticación ni permisos sin autorización.
4. Todo cambio de esquema requiere migración versionada.

## 9. Flujo de Git y despliegue

- **Prohibido** hacer commit o push sin la aprobación explícita del usuario.
- El desarrollo va en `develop`; el merge a `main` solo se hace con aprobación.
- Mensajes de commit con _Conventional Commits_, en minúsculas y en español.
- El despliegue es con **Docker + Dokploy**; el webhook está protegido con Cloudflare Access.

## 10. CI/CD

- **Disparadores:** `push` y `pull_request` a `main`/`develop`; `concurrency` con cancelación de ejecuciones previas.
- **Jobs (`.github/workflows/ci-cd.yml`):** `lint` (typecheck + Biome + migraciones) → `docker` (build) → `deploy`.
  - `deploy` dispara el webhook de **Dokploy** por HTTPS con un Service Token de Cloudflare Access (sin SSH), solo en `push` a `main` y con todo verde.
- **Escaneo de secretos:** `gitleaks` (workflow reutilizable `ivndv/.github`).
