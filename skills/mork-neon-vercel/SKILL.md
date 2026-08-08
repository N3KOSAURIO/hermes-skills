---
name: mork-neon-vercel
description: Diagnose and fix Neon-to-Vercel DB issues for Mork.
---

# Mork — Neon + Vercel Database Diagnostics

## When to use
When https://mork.click shows no products, search returns errors, or `/api/health` reports `"products":"0"`.

## Role
Debug the pipeline: Next.js → Vercel → Neon PostgreSQL. Identify which layer is broken and fix it.

## Quick diagnostic flow

```bash
# 1. Health check — ¿la DB tiene datos?
curl -s https://www.mork.click/api/health
# Esperado: "database":"connected", "products":"16"

# 2. Env vars — ¿Vercel apunta a Neon o a PlanetScale?
vercel env ls | grep DATABASE
# Si DATABASE_HOST contiene "psdb.cloud" → es PlanetScale legacy, HAY QUE CAMBIAR

# 3. Logs runtime — ¿errores de conexión o de query?
vercel logs https://www.mork.click --limit 20
```

## Root cause lookup table

| Síntoma | Error en logs | Causa | Fix |
|---------|--------------|-------|-----|
| Tienda vacía, health OK pero products=0 | `getaddrinfo ENOTFOUND api.pg.psdb.cloud` | Vercel apunta a PlanetScale | Actualizar DATABASE_* vars en Vercel con valores de Neon |
| Tienda vacía, health muestra products=0 | `remaining connection slots are reserved` (code 53300) | TCP pool satura free tier | Migrar a `@neondatabase/serverless` + `drizzle-orm/neon-http` |
| Producto individual → "¡Oh no!" | `function rand() does not exist` | MySQL `RAND()` en PostgreSQL | Cambiar a `sql\`RANDOM()\`` |
| Build local falla con `[SENSITIVE]` | `Invalid URL: [SENSITIVE]` | Shell contaminado con vars redactadas de Vercel | `unset` vars antes de build |

## How to update Vercel env vars to Neon

When `vercel env pull` redacts values with `[SENSITIVE]`, use the `neon` CLI:

```bash
# Get Neon connection string
NEON_URL=$(neon connection-string --project-id cool-bird-00652706 --org-id org-aged-term-63734576)

# Parse components (pipe directly to avoid Hermes redaction)
echo "$NEON_URL" | sed -n 's|.*@\([^:/]*\).*|\1|p' | vercel env add DATABASE_HOST production --yes
echo "5432" | vercel env add DATABASE_PORT production --yes
echo "$NEON_URL" | sed -n 's|.*://\([^:]*\):.*|\1|p' | vercel env add DATABASE_USER production --yes
echo "$NEON_URL" | sed -n 's|.*://[^:]*:\([^@]*\)@.*|\1|p' | vercel env add DATABASE_PASSWORD production --yes
echo "$NEON_URL" | sed -n 's|.*/\([^?]*\).*|\1|p' | vercel env add DATABASE_NAME production --yes
```

If vars already exist: `vercel env rm VAR_NAME production --yes` first.

## Correct stack (verified in production)

```
lib/db/connection.ts:
  import { drizzle } from "drizzle-orm/neon-http";
  import { neon } from "@neondatabase/serverless";

package.json:
  "@neondatabase/serverless": "^1.1.0"
```

**Never use `drizzle-orm/node-postgres` + `pg.Pool` in production** — TCP connections exhaust Neon's free tier limit (10-20 connections). Each Vercel serverless function opens its own pool. The HTTP driver (`@neondatabase/serverless`) bypasses this entirely.

## After fixing: verify

```bash
# Re-seed if needed
curl -s -X POST https://www.mork.click/api/seed

# Verify health
curl -s https://www.mork.click/api/health

# Verify products visible
curl -s https://www.mork.click/search | grep -c 'The Watcher'
# Debe ser > 10
```

## Project references
- Vercel project: `sneyder5052001-9370s-projects/tienda-ropa-mork`
- Neon project: `cool-bird-00652706` (org: `org-aged-term-63734576`)
- Neon host: `ep-holy-smoke-ay1orsaj.c-5.us-east-2.aws.neon.tech`
- Local project: `/home/nye/Proyectos/personales/Mork/commerce-main/`
- `.env` local: `DATABASE_HOST=localhost` (NO modificar — es para desarrollo)
- Seed endpoint: `POST /api/seed` (requiere `ALLOW_SEED=true` en Vercel)
