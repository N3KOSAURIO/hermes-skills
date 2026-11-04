# ECC — skills adoptadas (2026-11-05)

Origen: https://github.com/affaan-m/ECC · MIT · v2.2.3 · commit `b38be6a` (2026-10-29)
Instaladas con el instalador oficial del repo:

    node scripts/install-apply.js --target hermes --skills <10 ids>

y luego movidas a `~/.hermes/skills/ecc/` en la PC y en kumo (rollback en una máquina:
`rm -rf ~/.hermes/skills/ecc`).

## Las 10

| Skill | Líneas | Uso |
|---|---|---|
| `agent-architecture-audit` | 257 | Auditar el stack de 12 capas cuando un agente falla y no se sabe en qué capa |
| `agent-runtime-gateway-smoke-test` | 83 | API local + túnel + callback (Paperclip ↔ API server de Hermes) |
| `cost-aware-llm-pipeline` | 188 | Routing por complejidad, tracking de presupuesto, retry |
| `hermes-imports` | 89 | Sanitizar un workflow antes de publicarlo como skill |
| `iterative-retrieval` | 212 | Refinar contexto en subagentes sin reventar la ventana |
| `operator-approval-loop` | 238 + SQL | Contrato de aprobación humana para outbound (ledger, drafts hasheados) |
| `parallel-execution-optimizer` | 173 | Grafo de dependencias + lanes paralelas |
| `prompt-caching-strategy` | 187 | Cache hit rate (DeepSeek cobra distinto hit y miss) |
| `search-first` | 183 | Buscar en npm/PyPI/GitHub/MCP antes de escribir |
| `skill-host-compat` | 102 | Lint de frontmatter y sintaxis Claude-only al portar skills |

## Adaptación local

`cost-aware-llm-pipeline` lleva una nota al inicio que remapea los tiers de modelo a
`deepseek-v4-flash` → `gemini-3.6-flash` → OpenRouter y aclara que el cache de DeepSeek es
automático por prefijo (no se marca con `cache_control`). El resto se dejó tal cual.

## Lo que NO se adoptó (y por qué)

- 39 de los 314 skills son de stacks que no usamos: rails, laravel, php, kotlin, swift, c#,
  go, java, quarkus, spring, flutter, angular, vue, nuxt, perl, fsharp.
- Los 98 `commands/`: Hermes no tiene slash commands, son prompts disfrazados.
- Hooks Claude-bound (`gateguard`, `delivery-gate`, `continuous-learning-v2`, `context-budget`,
  `strategic-compact`, `cost-tracking`): dependen del runtime de hooks de Claude Code y de sus
  transcripts/medidores.
- `unified-memory`: memoria compartida entre harnesses; choca con «el vault es la única fuente
  de verdad».
- `lead-intelligence` y `deep-research`: exigen Exa MCP / firecrawl, que no tenemos.
- `social-publisher` (SaaS externo), `repo-scan` (instala otro skill).
- `--profile minimal` completo: 540 archivos, 189 de ellos (agents/commands/rules) que Hermes
  no lee, y 111 skills que habrían subido el índice +68 % en cada turno.

## Riesgos anotados

- Proyecto de 10 meses con reescritura 2.0 en curso: los nombres de skills pueden mudarse.
- El instalador imprime publicidad de su sponsor de GPU (Itô) y hay un bridge opt-in que manda
  un RFQ real: marketing con una puerta que no hay que abrir.
- 6 skills del repo usan sintaxis de tools de Claude (`Bash(...)`, `Write(...)`); ninguna de las
  10 adoptadas la usa en su cuerpo.

Fuente única de detalle: vault `Knowledge/DevOps/ECC-Skills-Adoptadas.md`.
