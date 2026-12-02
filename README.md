# Gestión de Productos API

API REST para la administración de productos, categorías y favoritos, con autenticación por JWT (enviado en una cookie `httpOnly`) y control de acceso basado en roles (RBAC). Construida con [NestJS](https://nestjs.com/), [TypeORM](https://typeorm.io/) y PostgreSQL (local, en Docker o remoto como [Supabase](https://supabase.com/)).

## Tabla de contenidos

- [Stack tecnológico](#stack-tecnológico)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación y configuración](#instalación-y-configuración)
- [Scripts disponibles](#scripts-disponibles)
- [Documentación interactiva (Swagger)](#documentación-interactiva-swagger)
- [Autenticación y roles](#autenticación-y-roles)
- [Módulos y endpoints principales](#módulos-y-endpoints-principales)
- [Pruebas](#pruebas)
- [Migraciones](#migraciones)

## Stack tecnológico

| Categoría | Tecnología |
|---|---|
| Framework | NestJS 11 |
| Lenguaje | TypeScript |
| Base de datos | PostgreSQL (TypeORM) |
| Autenticación | JWT (`@nestjs/jwt` + `passport-jwt`) en cookie `httpOnly` (`cookie-parser`) |
| Validación | `class-validator` / `class-transformer` |
| Documentación de API | Swagger (`@nestjs/swagger`) |
| Testing | Jest + Supertest |

## Estructura del proyecto

```
src/
├── common/               # Guards y decoradores transversales (JWT, roles)
├── modules/
│   ├── auth/              # Registro, login, logout, estrategia JWT
│   ├── users/              # Perfil del usuario autenticado, cambio de contraseña
│   ├── categories/         # CRUD de categorías (creación restringida a admin)
│   ├── products/           # CRUD de productos, búsqueda, filtros, paginación
│   └── favorites/          # Productos favoritos por usuario
├── migrations/            # Migraciones de TypeORM (fuente de verdad del esquema)
├── data-source.ts         # Configuración de conexión usada por la CLI de TypeORM
├── app.module.ts
└── main.ts                # Bootstrap: cookie-parser, CORS, ValidationPipe global, Swagger
```

Cada módulo sigue la misma convención interna: `*.controller.ts` (rutas), `*.service.ts` (lógica de negocio), `dto/` (validación de entrada) y `entities/` (modelo de datos/TypeORM).

## Requisitos previos

- Node.js 20 o superior
- Una base de datos PostgreSQL accesible: local, un contenedor Docker (ej. `postgres:17`) o remota como [Supabase](https://supabase.com/)

## Instalación y configuración

```bash
git clone <url-del-repositorio>
cd gestion-de-productos
npm install
```

Crea tu archivo de variables de entorno a partir del ejemplo:

```bash
cp .env.example .env
```

Completa `.env` con tus propios valores:

| Variable | Descripción |
|---|---|
| `PORT` | Puerto en el que corre la API (por defecto `3000`). |
| `DATABASE_URL` | Cadena de conexión a PostgreSQL. Ej. local: `postgresql://usuario:password@localhost:5432/gestion_productos`. En Supabase: **Project Settings → Database → Connection string** (*Session pooler*, puerto `5432`). |
| `DATABASE_SSL` | `true` para bases remotas que exigen SSL (Supabase); `false` (por defecto) para local/Docker. |
| `JWT_SECRET` | Clave secreta para firmar los tokens JWT. Usa un valor largo y aleatorio, nunca el del `.env.example`. |
| `JWT_EXPIRES_IN` | Vigencia del token (ej. `1d`, `12h`). |
| `COOKIE_SAMESITE` | `lax` (por defecto), `strict` o `none`. Usa `none` si el frontend está en otro dominio. |
| `COOKIE_SECURE` | `true` para enviar la cookie solo por HTTPS (obligatorio con `COOKIE_SAMESITE=none`). Por defecto `false`. |
| `COOKIE_MAX_AGE_MS` | Duración de la cookie en milisegundos (por defecto `86400000`, 1 día). |

La base de datos debe existir antes de migrar. Ejemplo con un contenedor de Postgres:

```bash
docker exec <contenedor> psql -U postgres -c "CREATE ROLE gestion_productos LOGIN PASSWORD '<password>';" -c "CREATE DATABASE gestion_productos OWNER gestion_productos;"
```

Con la base de datos ya configurada, aplica las migraciones para crear el esquema:

```bash
npm run migration:run
```

Esto crea todas las tablas y **siembra automáticamente una cuenta administradora** (ver [Autenticación y roles](#autenticación-y-roles)) — no hace falta crearla a mano.

Levanta el servidor en modo desarrollo:

```bash
npm run start:dev
```

La API queda disponible en `http://localhost:3000`.

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run start:dev` | Levanta el servidor con recarga automática. |
| `npm run start:prod` | Corre la build de producción (requiere `npm run build` antes). |
| `npm run build` | Compila el proyecto a `dist/`. |
| `npm run lint` | Corre ESLint con autofix. |
| `npm run test` | Corre los tests unitarios. |
| `npm run test:e2e` | Corre los tests end-to-end. |
| `npm run migration:run` | Aplica las migraciones pendientes. |
| `npm run migration:revert` | Revierte la última migración aplicada. |
| `npm run migration:generate` | Genera una migración a partir de cambios en las entidades. |

## Documentación interactiva (Swagger)

Con el servidor corriendo, la documentación completa de la API está disponible en:

```
http://localhost:3000/api/docs
```

Ahí puedes ver cada endpoint, su cuerpo de petición/respuesta esperado, y probarlo directamente autenticándote: haz `POST /auth/login` desde Swagger y el navegador guardará la cookie `access_token`, que se enviará automáticamente en las siguientes peticiones.

## Autenticación y roles

La API usa JWT con dos roles: `admin` y `user`. El token viaja **únicamente en una cookie**, no en el header `Authorization`.

1. El usuario se registra (`POST /auth/register`) o inicia sesión (`POST /auth/login`).
2. La API responde con el `user` en el body y envía el JWT (con `id`, `email` y `role`) en la cookie `access_token` (`httpOnly`, `Path=/`, `SameSite` y `Secure` configurables por entorno).
3. El navegador reenvía la cookie en cada petición; el JavaScript del frontend no puede leerla.

- El token expira según `JWT_EXPIRES_IN`. Si expira o es inválido, la API responde `401 Unauthorized`.
- `POST /auth/logout` borra la cookie en el navegador. El JWT es *stateless*: el servidor no lo revoca, simplemente deja de enviarse.

### CORS y frontend

CORS está abierto: la API acepta cualquier origen (lo refleja en `Access-Control-Allow-Origin`) y permite credenciales. El frontend debe enviar las cookies:

```ts
// fetch
fetch('http://localhost:3000/auth/login', { method: 'POST', credentials: 'include', /* ... */ });
// Angular HttpClient
this.http.post(url, body, { withCredentials: true });
```

Para un frontend en otro dominio (cross-site) configura `COOKIE_SAMESITE=none` y `COOKIE_SECURE=true` y sirve la API por HTTPS; en `localhost` basta con los valores por defecto.

**Cuenta admin sembrada por la migración** (solo para desarrollo/pruebas — cambia la contraseña si vas a exponer la API fuera de un entorno controlado):

- Email: `admin@examen.com`
- Password: `Admin123!`

Cualquier otra cuenta registrada desde `/auth/register` recibe el rol `user` por defecto.

### Formato de errores

Todas las respuestas de error siguen esta forma:

```json
{ "statusCode": 400, "message": "Descripción del error", "error": "Bad Request" }
```

En errores de validación, `message` es un arreglo con un string por cada campo inválido.

| Código | Significado |
|---|---|
| `400` | Datos inválidos (body no cumple las reglas de validación). |
| `401` | Falta la cookie del token, es inválido o expiró. |
| `403` | El usuario está autenticado pero no tiene el rol requerido. |
| `404` | El recurso solicitado no existe. |
| `409` | Conflicto (ej. correo o nombre duplicado). |

## Módulos y endpoints principales

| Método | Ruta | Auth | Rol |
|---|---|---|---|
| `GET` | `/` | No | — (estado de la API) |
| `POST` | `/auth/register` | No | — (fija la cookie) |
| `POST` | `/auth/login` | No | — (fija la cookie) |
| `POST` | `/auth/logout` | Sí | cualquiera |
| `GET` | `/users/me` | Sí | cualquiera |
| `PATCH` | `/users/me/password` | Sí | cualquiera |
| `GET` | `/categories` | No | — |
| `GET` | `/categories/:id` | No | — |
| `POST` | `/categories` | Sí | `admin` |
| `PATCH` | `/categories/:id` | Sí | `admin` |
| `DELETE` | `/categories/:id` | Sí | `admin` |
| `GET` | `/products` | No | — (soporta `search`, `categoryId`, `page`, `limit`) |
| `GET` | `/products/:id` | No | — |
| `POST` | `/products` | Sí | cualquiera |
| `PATCH` | `/products/:id` | Sí | cualquiera |
| `DELETE` | `/products/:id` | Sí | cualquiera |
| `GET` | `/favorites` | Sí | cualquiera |
| `POST` | `/favorites/:productId` | Sí | cualquiera |
| `DELETE` | `/favorites/:productId` | Sí | cualquiera |

Detalle completo de cada request/response (schemas, ejemplos, códigos de error) en [Swagger](#documentación-interactiva-swagger).

## Pruebas

```bash
npm run test        # unitarias
npm run test:e2e    # end-to-end
npm run test:cov    # con reporte de cobertura
```

## Migraciones

El esquema de base de datos se gestiona exclusivamente por migraciones de TypeORM (`synchronize: false`). Si modificas una entidad, genera la migración correspondiente antes de aplicar el cambio:

```bash
npm run migration:generate src/migrations/NombreDelCambio
npm run migration:run
```

No modifiques una migración ya aplicada en una base compartida; crea una nueva.
