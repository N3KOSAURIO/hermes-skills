# Localhost vs Production DB Mismatch — Debugging Recipe

## Symptom
Site deploys successfully, builds pass, no errors in Vercel logs — but the live site shows no products, empty grids, or "0 results" on search pages. Server components that fetch data silently return `null` when their queries return empty.

## Root Cause Pattern
The local `.env` file points to `DATABASE_HOST=localhost` (or a different DB) while Vercel environment variables point to the production Neon database — or vice versa. Seed data was applied to one database but not the other.

## Detection

### Step 1: Compare local env vs Vercel env
```bash
grep DATABASE_HOST .env
vercel env ls
```
If the values differ, you have TWO databases and data may only exist in one.

### Step 2: Verify which DB has the data
```bash
# Test local DB
DATABASE_HOST=$(grep DATABASE_HOST .env | cut -d= -f2) \
DATABASE_USER=$(grep DATABASE_USER .env | cut -d= -f2) \
DATABASE_PASSWORD=$(grep DATABASE_PASSWORD .env | cut -d= -f2) \
DATABASE_NAME=$(grep DATABASE_NAME .env | cut -d= -f2) \
npx tsx -e "const{Pool}=require('pg');const p=new Pool({host:process.env.DATABASE_HOST,user:process.env.DATABASE_USER,password:process.env.DATABASE_PASSWORD,database:process.env.DATABASE_NAME,ssl:process.env.DATABASE_HOST!=='localhost'?{rejectUnauthorized:false}:false});p.query('SELECT count(*) FROM products').then(r=>{console.log(r.rows[0].count,'products');p.end()}).catch(e=>{console.error(e.message);p.end()})"
```

### Step 3: Check server components that return null
Look for patterns like:
```tsx
export async function ProductGrid() {
  const products = await getCollectionProducts({ collection: "featured" });
  if (!products?.length) return null;  // ← SILENT FAILURE — no error, no warning
  // ...
}
```
These components produce ZERO visible output when data is missing. No error in logs, no 500, just empty space on the page.

## Fix
```bash
# Push schema + seed to production DB
DATABASE_HOST=<neon-host> DATABASE_USER=<neon-user> \
DATABASE_PASSWORD=<neon-pass> DATABASE_NAME=neondb \
npx drizzle-kit push && npx tsx lib/db/seed.ts
```

## Prevention Checklist
After any DB migration, seed, or schema change:
- [ ] Run seed against production DB, not just local
- [ ] `curl -s https://mork.click | grep -o 'product' | wc -l` (or equivalent) to verify products in HTML
- [ ] Navigate to `/search` on the live site and confirm products render
- [ ] Check browser console for API errors (even silent server components can leave traces in client-side requests)
