# AGENTS.md — orders-ms

Microservicio de órdenes (TCP) con Prisma y PostgreSQL.

## Stack

- NestJS 11.2.9
- TypeScript 5.7.3
- RxJS 7.8.1
- Prisma 7.5.0
- Jest 30.0.0

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run build` | `nest build` |
| `npm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `npm start` | `nest start` |
| `npm run start:dev` | `nest start --watch` |
| `npm run start:debug` | `nest start --debug --watch` |
| `npm run start:prod` | `node dist/main` |
| `npm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `npm test` | `jest` |
| `npm run test:watch` | `jest --watch` |
| `npm run test:cov` | `jest --coverage` |
| `npm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `npm run test:e2e` | `jest --config ./test/jest-e2e.json` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/orders/` | Controller (message patterns), service, DTOs, enum de estado |
| `src/prisma.service.ts` | Cliente Prisma |
| `prisma/` | Esquema (Order, OrderItem) y migraciones |
| `src/config/` | Env y tokens de servicios |

## Arquitectura

- `createMicroservice` con transporte TCP; handlers `@MessagePattern`.

## Convenciones

- Errores como `RpcException`.
- Cambios de modelo con migración Prisma.

## Precauciones

- PostgreSQL en puerto host 5433.
- Variables de entorno: `PORT`, `DATABASE_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
