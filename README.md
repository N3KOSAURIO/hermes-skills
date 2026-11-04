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

## ECC (adoptadas 2026-11-05)

10 skills del repo [affaan-m/ECC](https://github.com/affaan-m/ECC) (MIT), elegidas por curaduría
sobre las 314 que trae. Detalle, descartes y riesgos: [`ECC-NOTA.md`](ECC-NOTA.md).

| Skill | Uso |
|---|---|
| `agent-architecture-audit` | Auditar un stack de agentes por capas |
| `agent-runtime-gateway-smoke-test` | Verificar API local + túnel + callback |
| `cost-aware-llm-pipeline` | Routing por complejidad, presupuesto, retry |
| `hermes-imports` | Sanitizar workflows antes de publicarlos |
| `iterative-retrieval` | Contexto de subagentes por pasadas |
| `operator-approval-loop` | Aprobación humana de outbound con ledger |
| `parallel-execution-optimizer` | Lanes paralelas con grafo de dependencias |
| `prompt-caching-strategy` | Cache hit rate y costo de tokens |
| `search-first` | Buscar antes de escribir |
| `skill-host-compat` | Lint de skills al portarlas entre harnesses |

## Ecosystem

These skills are part of the N3KOSAURIO ecosystem:

- **Vault**: clon canónico en la VM kumo (`/home/kumo/vault-onsidian`) · espejo https://github.com/N3KOSAURIO/obsidian-marketinghub (`vault.mork.click` se retiró el 2026-10-21)
- **GitHub**: https://github.com/N3KOSAURIO
- **Hermes Agent**: https://github.com/NousResearch/hermes-agent
