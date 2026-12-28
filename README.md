# Nemi API

![Bun](https://img.shields.io/badge/Bun-1.4.4-black?logo=bun&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-9-4479A1?logo=mysql&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-0.45-C5F74F?logo=drizzle&logoColor=black)
![License](https://img.shields.io/badge/License-PolyForm_Noncommercial_1.0.0-blue)

API REST de **Nemi**, la plataforma interna de TI para administrar el ciclo de vida de los activos
tecnológicos de una organización: inventario, licencias con asientos, asignaciones, garantías,
mantenimientos, incidencias, solicitudes, reportes y auditoría.

- **Frontend (demo):** https://nemi.liuma.app
- **API en producción:** https://nemi-api.liuma.app
- **Swagger UI:** https://nemi-api.liuma.app/api/docs
- **OpenAPI JSON:** https://nemi-api.liuma.app/api/doc
- **Repositorio:** https://github.com/ivndv/nemi-api

---

## ¿Qué es Nemi?

Nemi centraliza el inventario de una empresa y todo lo que pasa alrededor de él: quién tiene cada
equipo, qué licencias existen y quién ocupa cada asiento, qué garantías están vigentes, qué
mantenimientos hay abiertos y qué incidencias o solicitudes reportan los empleados.

`nemi-api` es el motor central: expone la API REST, aplica las reglas de negocio y la seguridad por
roles, y registra una bitácora de cada operación con su diferencia antes/después.

## Características

- **Inventario centralizado** de hardware, software, licencias y servicios.
- **Licencias con asientos**: asignables a personas o equipos, con renovaciones.
- **Asignaciones y devoluciones** con fecha pactada y fecha real.
- **Garantías** múltiples por activo, sin solapamiento.
- **Mantenimientos** internos o externos, con costo y diagnóstico.
- **Solicitudes e incidencias** con flujo de aprobación y atención.
- **Reportes** por rol con alcance global o propio.
- **Auditoría:** historial de cambios con quién lo hizo, cuándo y qué valores se modificaron (anteriores y nuevos).
- **Roles**: administrador, técnico, almacén y empleado, con alcance de datos por rol.
- **Seguridad**: JWT con invalidación de sesiones (`token_version`), rate limiting, Helmet, CORS
  por origen y validación de entrada con Zod.
- **Documentación OpenAPI** generada desde los esquemas Zod.

## Stack

| Capa              | Tecnología                                         |
| :---------------- | :------------------------------------------------- |
| Runtime y gestor  | Bun `1.4.4`                                        |
| Lenguaje          | TypeScript estricto, ESM                           |
| Framework         | Express `5.3`                                      |
| Base de datos     | MySQL `9`                                          |
| ORM y migraciones | Drizzle ORM `0.45`, Drizzle Kit                    |
| Validación        | Zod `4` + `zod-openapi`                            |
| Seguridad         | JWT, Helmet, `express-rate-limit`, CORS por origen |
| Hash              | Microservicio Go + Argon2id (`HASH_SERVICE_URL`)   |
| Archivos          | Cloudflare R2                                      |
| Caché / límites   | Redis opcional (`REDIS_URL`)                       |
| Documentación     | Swagger UI + OpenAPI                               |
| Linter y formato  | Biome                                              |
| Contenedor        | Docker                                             |
| Despliegue        | Dokploy (webhook con Cloudflare Access)            |

## Arquitectura

```text
Cliente → routes (Zod + auth + permisos) → controllers → services (reglas + eventos) → Drizzle → MySQL
```

- `routes/` declara y aplica los middlewares (autenticación, permisos, validación, límites).
- `controllers/` traduce HTTP ↔ servicios; no contiene SQL ni reglas de negocio.
- `services/` concentra consultas, transacciones, eventos y autorización fina.
- Toda operación que cambia datos escribe un evento en `eventos` dentro de la misma transacción.
- Los errores de negocio se lanzan con `ErrorHttp` y los responde el middleware global.

```text
nemi-api/
├── app.ts · server.ts     → montaje de Express y arranque/apagado ordenado
├── config/                → db.ts (pool MySQL + Drizzle), env.ts (validación con Zod)
├── middleware/            → requestId, httpLog, autenticar, permisos, validar, límites, subida
├── routes/                → contratos HTTP
├── controllers/           → traducción HTTP ↔ servicios
├── services/              → reglas de negocio, consultas, autorización, reportes y eventos
├── schemas/               → validación Zod
├── openapi/               → documento OpenAPI generado desde Zod
├── db/                    → schema.ts, migrate.ts, seed.ts, verify.ts, reset.ts, crear-admin.ts
└── drizzle/               → migraciones versionadas + snapshots
```

## Seguridad

- **Autenticación:** JWT Bearer con `token_version` para invalidar sesiones al hacer logout global,
  cambiar contraseña o cambiar rol.
- **Autorización:** roles en `permisos()` y reglas de alcance en `services/autorizacion.ts`.
- **Rate limiting:** global 1000/15 min, login 5/15 min por IP + email, subidas 20/15 min, reportes
  20/hora.
- **Validación:** todas las entradas pasan por Zod; los parámetros de ruta se validan antes de
  llegar al controller.
- **Observabilidad:** `x-request-id` por petición, logs estructurados con redacción de campos
  sensibles (`contrasena`, `password`, `token`, `authorization`, `x-api-key`, `secret`, `clave`,
  `hash`, `apikey`).

## Roles y permisos

| Rol             | Alcance                                                                  |
| :-------------- | :----------------------------------------------------------------------- |
| `administrador` | Acceso total, gestión de personas y configuración global                 |
| `tecnico`       | Inventario, asignaciones, licencias, garantías, mantenimientos, reportes |
| `almacen`       | Inventario y asignaciones; licencias sin costos ni `referencia_clave`    |
| `empleado`      | Solo sus activos asignados, sus incidencias, solicitudes y adjuntos      |

Los recursos ajenos para un empleado responden **404** (no 403) para no revelar su existencia.
Los detalles de cada endpoint están en Swagger (`/api/docs`).

## Endpoints

La API se agrupa por módulo. Todas las rutas protegidas requieren `Authorization: Bearer <token>`.

| Módulo         | Prefijo                                      | Qué cubre                                                            |
| :------------- | :------------------------------------------- | :------------------------------------------------------------------- |
| Sistema        | `/`, `/api/health`, `/api/doc`, `/api/docs/` | Información, health check, OpenAPI y Swagger                         |
| Auth           | `/api/auth`                                  | Login, registro, logout de todas las sesiones, verificación de token |
| Activos        | `/api/gestion-activos`                       | Inventario, imágenes, baja lógica, catálogos, validar serial         |
| Asignaciones   | `/api/asignaciones`                          | Asignar, actualizar, devolver activos y consultar disponibles        |
| Licencias      | `/api/licencias`                             | Licencias, asientos, liberación y renovaciones                       |
| Garantías      | `/api/garantias`                             | Cobertura de proveedores por activo                                  |
| Mantenimientos | `/api/mantenimientos`                        | Intervenciones técnicas y cierre                                     |
| Incidencias    | `/api/incidencias`                           | Reporte de fallas, cambio de estado y apertura de mantenimiento      |
| Solicitudes    | `/api/solicitudes`                           | Peticiones de empleados, aprobación, rechazo y entrega               |
| Adjuntos       | `/api/adjuntos`                              | Archivos y documentos por entidad                                    |
| Historial      | `/api/historial`                             | Bitácora de eventos por activo y filtros                             |
| Reportes       | `/api/reportes`                              | Catálogo por rol, datos auxiliares y generación de reportes          |
| Dashboard      | `/api/dashboard`                             | Resumen y alertas                                                    |
| Configuración  | `/api/configuracion`                         | Configuración global, ajustes, perfil, contraseña e imagen           |
| Personas       | `/api/personas`                              | Gestión de usuarios (solo administrador)                             |

La referencia completa de métodos, rutas y roles está en Swagger y en `/api/doc`.

## CI/CD y Despliegue

### CI/CD

- **GitHub Actions** (`.github/workflows/ci-cd.yml`):
  1. `lint`: typecheck, Biome en modo CI y `db:check`.
  2. `docker`: construye la imagen.
  3. `deploy`: solo en `push` a `main` y con todo verde; dispara el webhook de Dokploy.
  4. `gitleaks`: escaneo de secretos.

### Despliegue

- **Frontend:** https://nemi.liuma.app
- **Backend (API):** https://nemi-api.liuma.app
- **Documentación:** [Swagger UI](https://nemi-api.liuma.app/api/docs) y
  [OpenAPI JSON](https://nemi-api.liuma.app/api/doc)
- **Docker:** imagen multi-etapa con `oven/bun:1.4.4-alpine`; el contenedor aplica migraciones
  pendientes y arranca el servidor. Incluye `HEALTHCHECK` contra `/api/health`.
- **Dokploy:** despliegue en VPS mediante webhook protegido con Cloudflare Access.

## Licencia

[PolyForm Noncommercial 1.0.0](LICENSE). Uso personal y no comercial; el uso comercial requiere
permiso.

© 2026 Ivan Cruz
