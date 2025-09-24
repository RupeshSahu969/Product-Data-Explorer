# Book Explorer — Frontend

 Next.js frontend to browse books, view details and reviews, and surface related products.

Status: Draft · Next.js 15 · React 19 · TypeScript · Tailwind CSS · React Query

---

## Overview

Book Explorer is a Next.js frontend that consumes a REST API to provide:

- Category and product (book) browsing  
- Product detail pages with metadata and reviews  
- Related product recommendations  
- Responsive UI and optimized production builds  
- Data fetching and caching via React Query

This README documents setup, development, deployment, and conventions to keep the repo maintainable.

---

## Key features

- Server-side rendering / static rendering where appropriate (Next.js routing)  
- Client-side caching & background refresh with @tanstack/react-query  
- Type-safe API interactions with Axios + TypeScript types  
- Tailwind CSS utility-first styling with responsive components  
- Linting and formatting hooks for consistent code quality

---

## Tech stack

- Framework: Next.js 15  
- UI: Tailwind CSS  
- Data fetching / caching: @tanstack/react-query  
- HTTP client: Axios  
- Language: TypeScript (recommended strict mode)  
- Linting: ESLint (eslint-config-next)  
- Formatting: Prettier (optional)  
- Node: 18+ (runtime & build)

---

## Prerequisites

- Node.js 18+ and npm (or pnpm)  
- Git

---

## Quick start

Clone, install, and run locally:

```bash
git clone <repo-url>
cd frontend
# install
npm install
# or: pnpm install

# run dev server
npm run dev
# Open http://localhost:3000
```

Create a production build:

```bash
npm run build
npm run start      # if using a server runtime
# or
npm run export     # if configured for static export
```

---

## Environment variables

Create a `.env.local` at the project root. Keep secrets out of source control.

Example:

```env
NEXT_PUBLIC_API_BASE_URL=https://api.example.com
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXX
NEXT_PUBLIC_FEATURE_FLAG_X=true
```

Guidelines:
- Prefix public variables with NEXT_PUBLIC_ for client access.
- Store server-only secrets in platform environment settings (Vercel/Netlify).

---

## Run scripts

Recommended scripts in package.json:

```json
{
    "scripts": {
        "dev": "next dev",
        "build": "next build",
        "start": "next start",
        "export": "next export",
        "lint": "next lint",
        "typecheck": "tsc --noEmit",
        "test": "vitest" // or jest if configured
    }
}
```

Use pre-commit hooks (husky) to run linting/formatting before pushes.

---

## Project structure (recommended)

Adapt this to your repo. Keep components small and composable.

- public/                 # static assets
- src/
    - app/                  # Next.js app dir (routes + layout)
    - components/           # UI components (atomic)
    - features/             # domain features (products, reviews)
    - hooks/                # custom hooks (useProduct, useQueryClient)
    - services/             # api.ts, axios instances, types
    - lib/                  # utils/helpers
    - styles/               # global styles / tailwind config
    - types/                # shared TypeScript types
    - tests/                # unit / integration tests
- .env.local
- next.config.js
- tailwind.config.js
- tsconfig.json
- package.json
- README.md

---

## API contract (example)

Define and keep a single source of truth for endpoints & types in src/services/api.ts and src/types.

Example endpoints:

- GET /categories
    - Response: [{ id, name, slug }]
- GET /categories/:slug/products
    - Response: [{ id, title, author, price, coverImage, slug }]
- GET /products/:id
    - Response: { id, title, description, author, publisher, publishedDate, isbn, images[], reviews[] }
- GET /products/:id/related
    - Response: [{ id, title, slug, coverImage }]

Keep error shapes consistent:
{ status: number, message: string, details?: any }

Use TypeScript interfaces for responses and centralize axios error handling (retry, interceptors if auth required).

---

## Deployment

CI:
- Run lint, typecheck, tests, and build on PRs.
- Example GitHub Actions jobs: install, lint, typecheck, test, build, and upload artifacts.

---

## Code quality & testing

- ESLint: enable `eslint-config-next` and custom rules for imports and accessibility.  
- TypeScript: enable strict mode, incremental builds.  
- Formatting: Prettier with a consistent config.  
- Tests: unit tests for components and hooks; integration tests for pages. Use Vitest or Jest + React Testing Library.  
- Use React Query devtools in development only.

CI checklist for PRs:
- Lint passes
- Typecheck passes
- Tests pass
- Preview deploy (optional)

---

## Contributing

- Follow the branch strategy (main, develop, feature/*).  
- Open PRs with a clear description and linked issue.  
- Run linters and typechecks locally: npm run lint && npm run typecheck.  
- Document new API contracts and environment variables.

For contributions, add a CONTRIBUTING.md with PR template and code style guidelines.

---
# Backend — Product Data (NestJS)

This README describes a professional, step-by-step guide to install, run and maintain the NestJS backend for the Product Data service. It explains project layout, environment setup, common commands, and implementation notes for controllers, services and modules used by this project (product, category, navigation, scrape, view-history).

## Requirements
- Node.js 20+
- npm (or yarn)
- MongoDB (or the DB used in src; example uses MongoDB ObjectId style)
- Git (recommended)

## Quick start (development)
1. Clone repository
  - git clone <repo-url>
  - cd backend

2. Create .env (see example below)
3. Install dependencies
  - npm install
  - or yarn

4. Start in development (hot-reload)
  - npm run start:dev
  - or yarn start:dev

5. Default server base URL
  - http://localhost:8080 (or value of PORT env)

## Environment example (.env)
Create a .env at project root:
```
PORT=8080
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/product-data
LOG_LEVEL=info
JWT_SECRET=replace-with-secure-value
```

## Common npm scripts
- npm run start:dev — development (Nest hot reload)
- npm run start:prod — start built app (production)
- npm run build — compile TypeScript to /dist
- npm run test — run unit tests
- npm run test:watch — run tests in watch mode
- npm run lint — ESLint checks
- npm run format — code formatting (Prettier)
- npm run seed — (optional) seed database with demo data

Adjust/extend scripts in package.json as needed.

## Folder structure (recommended)
- src/
  - modules/
   - product/
    - product.module.ts
    - product.controller.ts
    - product.service.ts
    - dto/
    - schemas/ (or entities)
   - category/
   - navigation/
   - stationery-scrape/ (or scrape/)
   - view-history/
  - common/
   - filters/
   - pipes/
   - interceptors/
   - guards/
  - main.ts
  - app.module.ts

## Controllers, Services, Modules — responsibilities
- module.ts: wire controller, service, providers, and exported providers.
- controller.ts: route definitions, request validation, mapping to DTOs, and return HTTP responses. Throw Nest exceptions (BadRequestException, NotFoundException).
- service.ts: business logic, DB operations, external APIs, and data transformation. Keep controllers thin.
- dto/: request/response DTOs with validation decorators (class-validator + class-transformer).
- schemas/entities: DB models or ORM entities.

Implementation checklist for adding a new resource (example: product)
1. Create DTOs in src/modules/product/dto (CreateProductDto, UpdateProductDto).
2. Create a schema/entity and repository or model.
3. Add product.service.ts with methods: create, findAll, findOne, update, remove, search, paginate.
4. Add product.controller.ts mapping HTTP routes to service methods and applying validation pipes and guards.
5. Register everything in product.module.ts and import the module in app.module.ts.
6. Write unit tests for service and controller.

## Important DTO examples
StartScrapeDto
```ts
export class StartScrapeDto {
  @IsUrl()
  url: string;
}
```
CreateViewHistoryDto
```ts
export class CreateViewHistoryDto {
  @IsString()
  productId: string;

  @IsOptional()
  @IsString()
  userId?: string;

  @IsISO8601()
  @IsOptional()
  viewedAt?: string;
}
```

## Endpoints (examples)
Base: http://localhost:8080

Product
- GET /product — list products
- GET /product/:id — get product by id

Category
- GET /category — list all
- GET /category/:slug — categories by navigation slug

Navigation
- GET /navigation — list all

Scrape (stationery)
- POST /stationery/start — body: { "url": "<page>" }

View History
- GET /view-history
- POST /view-history — create record (see DTO)

Example cURL:
curl http://localhost:8080/product
curl -X POST http://localhost:8080/stationery/start -H "Content-Type: application/json" -d '{"url":"https://example.com"}'

## Validation, Errors & Logging
- Use DTOs + class-validator for input validation.
- Throw Nest exceptions for HTTP errors to provide proper status codes.
- Use Nest Logger or a structured logger (winston/pino) for production logging.
- Centralized exception filter and validation pipe recommended.

## Swagger / API docs
Add @nestjs/swagger to generate OpenAPI docs:
- Register SwaggerModule in main.ts for interactive docs, e.g., /docs.

## Testing & CI
- Write unit tests for services and controllers.
- Add integration tests for endpoints (supertest).
- Configure CI to run lint, tests, build and optional security checks.

## Production & Deployment
- Build: npm run build
- Run: NODE_ENV=production node dist/main.js
- Use process manager (PM2) or Docker for managing processes.
- Provide a Dockerfile and docker-compose with MongoDB for reproducible deployments.

## Maintenance notes
- Inspect DTOs under src/*/dto for required fields.
- Keep controllers thin and move shared logic to services or common providers.
- Use pagination for list endpoints to avoid large responses.
- Add rate-limiting and authentication when exposing public endpoints.

If you want, next steps I can:
- Add a ready-to-use Swagger config and openapi.json
- Generate DTO stubs and example controller/service templates
- Provide a Dockerfile and docker-compose for local dev

