# Vercel SSO / Deployment Protection Fix

## Symptom

After deploying or creating new aliases, some or all URLs redirect to `vercel.com/login` instead of serving the app. The original production alias from first deploy may still work while all others (new aliases, deploy URLs) are blocked.

```
$ curl -sL https://my-project.vercel.app | grep '<title>'
<title>Login – Vercel</title>
```

The redirect chain: `302 → vercel.com/sso-api → 307 → /login`

## Root Cause

Vercel Deployment Protection (SSO) is enabled at the project level with `deploymentType: "all_except_custom_domains"`. This allows only the original auto-generated production alias through and blocks every other URL — including new custom aliases and deploy URLs.

## Detection

Check the project's SSO protection setting:

```bash
# Get Vercel token
TOKEN=$(python3 -c "import json; print(json.load(open('$HOME/.local/share/com.vercel.cli/auth.json'))['token'])")

# Get project ID (from vercel project inspect or dashboard URL)
PROJECT_ID=prj_xxxxxxxxxxxx

# Check SSO setting
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://api.vercel.com/v9/projects/$PROJECT_ID" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(json.dumps(d.get('ssoProtection'), indent=2))"
```

If output is `{"deploymentType": "all_except_custom_domains"}` or `{"deploymentType": "all"}`, SSO protection is active.

## Fix

```bash
# Disable SSO protection entirely
curl -s -X PATCH \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ssoProtection": null}' \
  "https://api.vercel.com/v9/projects/$PROJECT_ID"

# Redeploy to apply
vercel --prod --yes
```

After redeploy, all URLs (deploy URL, custom aliases, project alias) should serve the app directly without SSO redirect.

## Alternative: Enable only for preview deployments

If you want to keep some protection:

```bash
curl -s -X PATCH \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ssoProtection": {"deploymentType": "preview"}}' \
  "https://api.vercel.com/v9/projects/$PROJECT_ID"
```

This blocks only preview (non-production) deployments while keeping production aliases open.

## Notes

- The CLI has no `--deployment-protection` flag as of Vercel CLI 58.x; the API is the only way to toggle this.
- The Vercel token is NOT the same as a GitHub token. It's stored at `~/.local/share/com.vercel.cli/auth.json`.
- Renaming a Vercel project does NOT automatically update production aliases — old aliases persist and new ones inherit the SSO setting.
