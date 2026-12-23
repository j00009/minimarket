# Minimarket

Sistema para administrar un minimarket: productos, categorías, proveedores, stock, ventas y usuarios. El backend usa NestJS, Prisma y PostgreSQL; el frontend, React con Vite.

## Cómo levantarlo

Necesitas Node.js, pnpm y Docker Desktop. Los comandos se ejecutan desde la raíz del proyecto.

```bash
pnpm.cmd run setup      # solo la primera vez
pnpm.cmd run start:dev
```

`setup` instala las dependencias, levanta PostgreSQL, aplica las migraciones y carga datos de prueba. `start:dev` levanta la base de datos, el backend y el frontend, pero no migra ni carga datos.

Los ejemplos usan `pnpm.cmd` por PowerShell en Windows. Si tu terminal ejecuta `pnpm` directamente, úsalo.

| Servicio | URL |
|---|---|
| Frontend | http://localhost:5173 |
| API | http://localhost:3000/api |
| Swagger | http://localhost:3000/docs |

## Cuentas de prueba

Las crea el seed. Son solo para desarrollo local.

| Rol | Correo | Contraseña | PIN de autorización |
|---|---|---|---|
| `SUPER_ADMIN` | `superadmin@minimarket.local` | `SuperAdmin123` | `1234` |
| `ADMIN` | `admin@minimarket.local` | `Admin123` | `2222` |
| `SUPERVISOR` | `supervisor@minimarket.local` | `Supervisor123` | `3333` |

## Base de datos

```txt
postgresql://app:secret@127.0.0.1:5431/minimarket?schema=public
```

Para hacer los pasos por separado:

```bash
docker compose -f infra/docker-compose.yml up -d
pnpm.cmd run migrate
pnpm.cmd db:seed
```

**El seed borra los datos existentes.** Después carga categorías, proveedores y 480 productos (la cantidad se cambia con `SEED_PRODUCT_COUNT`).

## API

El detalle de parámetros, respuestas y errores está en Swagger. Todas las rutas parten de `/api`.

| Recurso | Operaciones |
|---|---|
| `/auth` | `POST /login`, `GET /me` |
| `/usuarios` | listar, crear, ver, editar, eliminar |
| `/categorias` | listar, crear, ver, editar, eliminar |
| `/proveedores` | listar, crear, ver, editar, eliminar |
| `/productos` | listar, crear, ver, editar, eliminar, `GET /alertas/stock-bajo` |
| `/movimientos` | listar, crear, ver |
| `/ventas` | listar, crear, ver, eliminar |

Filtros de productos: `q`, `nombre`, `categoriaId`, `proveedorId`, `stockBajo`, `precioMin`, `precioMax`, `stockMin`, `stockMax`, `page`, `limit`.

El frontend llama a la API desde `apps/web/src/api/client.ts`.

## Validaciones

Los DTOs usan `class-validator` y `class-transformer`, con un `ValidationPipe` global (`whitelist` y `transform`) en `main.ts`. Por ejemplo, el precio y el stock no pueden ser negativos, una venta necesita al menos un ítem y el tipo de movimiento debe ser `ENTRADA`, `SALIDA` o `AJUSTE`.

## Otros scripts

| Comando | Qué hace |
|---|---|
| `pnpm.cmd run migrate:status` | Revisa el estado de las migraciones |
| `pnpm.cmd run prisma:validate` | Valida el schema de Prisma |
| `pnpm.cmd run build` | Compila backend y frontend |
| `pnpm.cmd run test` | Tests unitarios del backend |
| `pnpm.cmd run test:e2e` | Tests e2e del backend |

## Archivos no versionados

El repositorio ignora dependencias, builds, coverage y logs. El `.env` local de la base de datos y el cliente Prisma generado se mantienen en el proyecto para simplificar la ejecución local.
