# orders-ms

Microservicio de órdenes (TCP) con Prisma y PostgreSQL.

## Stack

- NestJS 11.2.9
- TypeScript 5.7.3
- RxJS 7.8.1
- Prisma 7.5.0
- Jest 30.0.0

## Arquitectura

- `createMicroservice` con transporte TCP; handlers `@MessagePattern`.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/orders/` | Controller (message patterns), service, DTOs, enum de estado |
| `src/prisma.service.ts` | Cliente Prisma |
| `prisma/` | Esquema (Order, OrderItem) y migraciones |
| `src/config/` | Env y tokens de servicios |

## Puesta en marcha

```bash
npm install
cp .env.template .env   # completar valores
npx prisma migrate dev
npx prisma generate
npm run start:dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `PORT`
- `DATABASE_URL`

## Scripts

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

## Notas

- PostgreSQL en puerto host 5433.
