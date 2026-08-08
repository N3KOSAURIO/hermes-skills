# Vite SPA Quick Deploy (sin backend, sin DB)

Use when deploying a pure-frontend Vite SPA (React, Vue, Svelte) a Vercel. No Neon, no PostgreSQL, no backend.

## Trigger phrases
- "desplegar la app en Vercel"
- "subir el frontend a producción"
- "deploy React + Vite a Vercel"

## Prerequisites
- `gh` CLI autenticado (`gh auth status`)
- `vercel` CLI autenticado (`vercel whoami`)
- Repo con `vite.config.js` en la raíz

## Flow completo

```bash
# 1. Init git + commit (si no está ya hecho)
cd /path/to/project
git init
git config user.email "tu@email.com"
git config user.name "TuNombre"
git branch -m main
git add -A
git commit -m "Initial commit"

# 2. Crear repo en GitHub y pushear
gh repo create nombre-del-proyecto --source . --public --push \
  --description "Breve descripción del proyecto"

# 3. Deploy a Vercel (auto-detecta Vite: build command=vite build, output=dist)
vercel --prod --yes
```

## Lo que Vercel auto-detecta

| Framework | Build Command | Output Dir |
|-----------|--------------|------------|
| Vite | `vite build` | `dist` |
| Next.js | `next build` | `.next` |
| Create React App | `react-scripts build` | `build` |

No se necesita `vercel.json` — Vercel lo resuelve solo para Vite.

## Pitfalls

| Pitfall | Fix |
|---------|-----|
| `gh repo create` pide user.email/user.name | Configurar con `git config user.email` / `git config user.name` antes del commit |
| `vercel --prod` crea proyecto con nombre genérico "app" | El nombre del proyecto en Vercel se toma del `name` en `package.json`. Cambiarlo antes del primer deploy para evitar nombres como `app-1xdzl5l7v` |
| GitHub connection falla en Vercel ("Failed to connect repo to project") | No bloquea el deploy. La app se despliega igual. Se puede conectar manualmente desde dashboard de Vercel |
| El dominio queda como `app-xxxxx.vercel.app` | Ir a Vercel Dashboard → Settings → Domains y editar el alias. También se puede renombrar el proyecto entero desde Settings → General |
| Nuevos aliases redirigen a `vercel.com/login` pero el alias original funciona | **SSO / Deployment Protection activo.** Revisar `references/vercel-sso-protection-fix.md` — desactivar vía API con `PATCH /v9/projects/{id}` y `{"ssoProtection":null}`, luego redeploy |

## Verificación

```bash
# 1. Confirmar que el HTML carga
curl -s https://<deploy-url>.vercel.app | head -15

# 2. Verificar assets (JS + CSS)
curl -s -o /dev/null -w "JS: %{http_code} (%{size_download} bytes)\n" \
  https://<deploy-url>.vercel.app/assets/index-*.js
curl -s -o /dev/null -w "CSS: %{http_code} (%{size_download} bytes)\n" \
  https://<deploy-url>.vercel.app/assets/index-*.css
```

## Caso real: Veeduría Ciudadana (2026-08-06)

Vite + React 19 + Tailwind 4. Build en 299ms. 24 módulos. Deploy a Vercel exitoso en 8s.
- URL producción: https://veeduria-ciudadana.vercel.app
- URL corta: https://veeduria-beta.vercel.app
- Repo: https://github.com/N3KOSAURIO/veeduria-ciudadana
- **Nota:** requirió desactivar SSO Protection vía API (PATCH /v9/projects/{id} con ssoProtection:null) porque nuevos aliases redirigían a vercel.com/login.
