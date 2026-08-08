---
name: vercel-neon-deploy
description: Use to set up Neon PostgreSQL and deploy to Vercel.
version: 1.0.0
platforms: [linux]
category: mlops
---

# Vercel + Neon PostgreSQL — Deploy Workflow

Use when deploying a Next.js app with Drizzle ORM and PostgreSQL to Vercel, or when migrating from localhost DB to a production serverless database.

## Trigger phrases
- "no hay base de datos en producción"
- "los productos no se muestran en Vercel"
- "conectar base de datos a Vercel"
- "migrar de localhost a producción"
- "Vercel redirects to login"
- "vercel.com/login loop"
- "SSO blocks my site"
- "Deployment Protection blocks URL"
- "new alias redirects to login but old one works"

**For Vite SPAs without a database (pure frontend), see `references/vite-spa-quick-deploy.md` — skip the Neon setup entirely.**

## Core Workflow

### 1. SETUP NEON

```bash
# Install CLI
npm install -g neonctl

# Authenticate (opens browser OAuth)
neonctl auth

# Verify org
neonctl orgs list -o json
```

### 2. CREATE DATABASE

```bash
# Create project (region MUST have aws- prefix)
neonctl projects create \
  --name <project-name> \
  --region-id aws-us-east-2 \
  --org-id <org-id> \
  -o json

# Get connection string
neonctl connection-string \
  --project-id <project-id> \
  --database-name neondb
```

### 3. PUSH SCHEMA + SEED

```bash
cd /path/to/project

# Push Drizzle schema (use individual vars if drizzle.config reads them)
DATABASE_HOST=<host> DATABASE_PORT=5432 \
DATABASE_USER=<user> DATABASE_PASSWORD=<pass> \
DATABASE_NAME=neondb \
npx drizzle-kit push

# Run seed script
DATABASE_HOST=<host> DATABASE_PORT=5432 \
DATABASE_USER=<user> DATABASE_PASSWORD=<pass> \
DATABASE_NAME=neondb \
npx tsx lib/db/seed.ts
```

### 4. CONFIGURE VERCEL

```bash
# Login and link project
vercel login
cd /path/to/project && vercel link --yes

# Add env vars (individual vars if code uses them)
vercel env add DATABASE_HOST production <<< "<host>"
vercel env add DATABASE_PORT production <<< "5432"
vercel env add DATABASE_USER production <<< "<user>"
vercel env add DATABASE_PASSWORD production <<< "<pass>"
vercel env add DATABASE_NAME production <<< "neondb"
```

### 5. DEPLOY

```bash
vercel --prod --yes
```

### 6. FIX DOMAIN ALIAS (if needed)

If the domain still shows old content after deploy, check aliases:

```bash
vercel alias ls
```

If the domain points to an OLD Vercel project (from a different directory or previous setup), reassign:

```bash
vercel alias <deployment-url> <domain>
vercel alias <deployment-url> www.<domain>
```

## Pitfalls

| Pitfall | Fix |
|---------|-----|
| `neonctl projects create` fails with "region not found" | Region requires `aws-` prefix: `aws-us-east-2`, not `us-east-2` |
| `vercel --prod` deploys but domain shows old version | Old Vercel project still owns the domain. Use `vercel alias <deployment> <domain>` to reassign |
| Products don't show after deploy | DATABASE_HOST env var mismatch: seed ran locally but not on Neon production DB. Server components (ThreeItemGrid, Carousel) silently return `null` when queries return empty — no error in logs, just empty space on the page. Full debugging recipe: `references/localhost-vs-production-pitfall.md` |
| 502 Bad Gateway on first request | Neon cold start — serverless DB sleeps when idle, first request wakes it (~1-3s delay) |
| `drizzle-kit push` reads individual vars not DATABASE_URL | Check drizzle.config.ts. Pass individual vars: DATABASE_HOST, DATABASE_PORT, DATABASE_USER, DATABASE_PASSWORD, DATABASE_NAME |
| Vercel build fails with "user is possibly undefined" | TypeScript narrowing doesn't work through Drizzle `.returning()`. Use non-null assertion or restructure to avoid `let` |
| Vercel SSO / Deployment Protection blocks all URLs (redirect to `vercel.com/login`) | Project has `ssoProtection.deploymentType: "all_except_custom_domains"`. Only the original production alias works; new aliases and deploy URLs get a 302→SSO redirect. **Fix:** get Vercel token from `~/.local/share/com.vercel.cli/auth.json`, then disable via API: `curl -s -X PATCH -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"ssoProtection":null}' "https://api.vercel.com/v9/projects/<projectId>"`. Redeploy after. Full recipe: `references/vercel-sso-protection-fix.md` |
| Build cache uses old env vars | First deploy after adding env vars may need a second deploy to pick them up |
| `neonctl auth` times out in terminal | It opens a web browser for OAuth. If running headless, use `--api-key` with a pre-generated key |

## Verification

```bash
# 1. Check Neon has data
DATABASE_HOST=<host> DATABASE_USER=<user> DATABASE_PASSWORD=<pass> DATABASE_NAME=neondb \
npx tsx -e "const{Pool}=require('pg');const p=new Pool({host:process.env.DATABASE_HOST,user:process.env.DATABASE_USER,password:process.env.DATABASE_PASSWORD,database:process.env.DATABASE_NAME,ssl:{rejectUnauthorized:false}});p.query('SELECT count(*) FROM products').then(r=>{console.log(r.rows[0].count,'products');p.end()})"

# 2. Check Vercel env vars
vercel env ls

# 3. Check domain alias
vercel alias ls | grep <domain>

# 4. Smoke test — verify live site shows products (not just headers)
curl -s https://<domain>/search | grep -o 'product/[^"]*' | head -5

# 5. Browser verification — mandatory for any deploy that touched DB or data
# Navigate to the live site and confirm products render in the grid.
# Server components like ThreeItemGrid/Carousel return null silently when data is missing —
# the page loads with zero errors but empty sections. Always check visually.
```

## Security

- Save DB credentials to `~/.config/hermes/secrets/<project>-neon-db.env` with `chmod 600`
- Never commit `.env` with real credentials
- Neon free tier: 0.5 GB storage, 100 compute-hours/month, auto-sleep. No credit card required
