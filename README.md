# Hermes Skills — N3KOSAURIO

Custom skills for Hermes Agent. Install with:

```bash
hermes skills install N3KOSAURIO/hermes-skills
```

Or clone and link:

```bash
git clone https://github.com/N3KOSAURIO/hermes-skills
ln -s $(pwd)/hermes-skills/skills/* ~/.hermes/skills/
```

## Skills

| Skill | Description |
|---|---|
| `session-startup` | Minimal startup: reads Hermes_Context from vault, avoids loading heavy skills |
| `mork-01-auditor` | Find bugs and inconsistencies in Mork codebase |
| `mork-02-security` | Audit Mork security: OWASP, headers, secrets, auth |
| `mork-03-architecture` | Reorganize Mork project structure and naming |
| `mork-04-refactor` | Clean dead code and dependencies in Mork |
| `mork-05-frontend` | Modify Mork UI, styles, and visual components |
| `mork-06-backend` | Modify Mork APIs, server actions, and business logic |
| `mork-07-database` | Modify Mork DB schema, migrations, and seeds |
| `mork-08-devops` | Mork Git, Vercel, Neon, and deployment tasks |
| `mork-09-qa` | Verify Mork builds and test for regressions |
| `mork-10-documentation` | Update Mork docs, TODO.md, and handoff files |
| `mork-neon-vercel` | Diagnose and fix Neon-to-Vercel DB issues |
| `vercel-neon-deploy` | Set up Neon PostgreSQL and deploy to Vercel |
| `web-landing-adaptation` | Adapt HTML templates into branded landings |

## Ecosystem

These skills are part of the N3KOSAURIO ecosystem:

- **Vault**: https://vault.mork.click — canonical source of truth (Obsidian)
- **GitHub**: https://github.com/N3KOSAURIO
- **Hermes Agent**: https://github.com/NousResearch/hermes-agent
