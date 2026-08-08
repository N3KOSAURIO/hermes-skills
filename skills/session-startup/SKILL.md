---
name: session-startup
description: Usa Hermes_Context, no skills pesados al iniciar sesión.
platforms: [linux]
---

# Session Startup — Entrada mínima al ecosistema

## Cuándo usar

Al INICIO de cualquier sesión nueva — pero DESPUÉS de que SOUL.md ya forzó la lectura del vault README.
SOUL.md (~/.hermes/SOUL.md) ejecuta un `ssh cat README.md` antes de cualquier acción del agente, así que Hermes_Context ya está en contexto cuando este skill se evalúa. Este skill NO reemplaza esa ruta; la complementa definiendo qué hacer (y qué NO cargar) después del arranque automático.

Este skill reemplaza el viejo patrón de cargar `proyecto-infraestructura` + `knowledge-os-workflow` (8K+ tokens) como primer paso obligatorio.

## Regla de oro

**Hermes_Context.md es suficiente para el 90% de los tasks.** No cargues skills pesados "por si acaso".

## Workflow (SOUL.md ya leyó el vault — no repitas)

0. **SOUL.md ya ejecutó**: `ssh cat README.md` → Hermes_Context está en contexto. No lo vuelvas a leer.
1. **Verificá que Hermes_Context cargó** → ¿Tenés servicios web, proyectos, reglas de oro, infraestructura GCP? Si no (sesión sin SSH o fallo de red), cargalo manualmente.
2. **Evaluar el task del usuario** → ¿es lectura o escritura en vault? ¿toca código? ¿necesita git?
3. **Cargar solo lo necesario:**
   - Escritura en vault → `AI_Rules` completo (59 reglas, ~550 líneas)
   - Mapeo disco↔vault↔git → `proyecto-infraestructura`
   - Operación multi-archivo en vault → `knowledge-os-workflow`
   - Proyecto específico → skill del proyecto (mork, etc.)
   - Read-only / análisis → NADA más, solo Hermes_Context

## No cargar por defecto

- `proyecto-infraestructura` → 200+ líneas, solo si necesitás mapear rutas
- `knowledge-os-workflow` → 300+ líneas, solo si hay reestructuración del vault
- `AI_Rules` completo → 552 líneas, solo si hay ESCRITURA en vault

## Pitfalls

- **NUNCA cargues `hermes-agent` junto con este skill**: `hermes-agent` solo pesa ~4,000 tokens. Si se carga al mismo tiempo que `session-startup`, son 5K+ tokens quemados antes de procesar el primer mensaje del usuario. `hermes-agent` solo se carga cuando el usuario pide configurar/modificar Hermes mismo. El 99% de las sesiones no lo necesitan.
- **Memoria ≠ estado real**: un proyecto que en memoria dice "tentativo" puede estar deployado en Vercel. Verificá SIEMPRE con `Hermes_Context.md` + filesystem local. El vault es la fuente canónica, la memoria es auxiliar.
- **No asumir inactividad**: si un proyecto no aparece en `Hermes_Context.md`, no asumas que no existe — buscá en disco y en GitHub. Puede ser un proyecto nuevo no registrado aún.
- **README del vault ya lo dice**: "¿No tienes tiempo? Ve directo a [[Knowledge/Hermes_Context|Hermes_Context]]" — este skill simplemente codifica ese camino como regla.
- **Vault README y MOC_Vault contradicen este skill**: Ambos dicen "carga AI_Rules + MOC_Vault primero" como paso 1. Esto es un lastre heredado que causa que agentes nuevos ignoren session-startup y carguen 8K+ tokens al arrancar. La ruta canónica ES Hermes_Context. Si ves a un agente cargando `proyecto-infraestructura` + `knowledge-os-workflow` al inicio, es porque siguió el README en vez de este skill. Corregilo.
- **AI_Rules creció a 554 líneas (59 reglas, ~4K tokens)**: Cargarlo sin necesidad de escritura quema contexto que debería usarse para el task real. Solo si vas a CREAR o MODIFICAR archivos en el vault. Para lectura/análisis, Hermes_Context basta.
- **Memoria al 80%+ es señal de alerta**: Ofrecé compactar (mergear duplicados, eliminar reglas que ya están en AI_Rules). Cada entrada de memoria heredada por un nuevo chat es peso muerto si ya está en el vault.
- **AI_Rules es territorio del usuario**: No reescribir, no podar, no "optimizar" AI_Rules sin permiso explícito. nye lo considera personal y prefiere revisarlo él mismo. Si detectás duplicación o inflación en las reglas, señalalo pero no actúes — dejá que el usuario decida. La excepción es cuando el usuario explícitamente pide "creá una nueva versión de las reglas" o "ayudame a comprimir AI_Rules".

## Cierre de sesión — resumen obligatorio, ruido cero

Al FINALIZAR un chat con 3+ tool calls o decisiones relevantes, ANTES de despedirte:

1. **Crear resumen** en `Archive/chat-logs/<Proyecto>/chat-YYYY-MM-DD-resumen.md` (máx 30 líneas):
   - Objetivo (1 línea)
   - Hecho (acciones concretas)
   - Archivos modificados (vault + disco)
   - Decisiones tomadas
   - Pendientes para próxima sesión
2. Si el chat fue extenso (>20 acciones), generar además `chat-YYYY-MM-DD-log-completo.md` en la misma carpeta y enlazarlo desde el resumen.
3. **Actualizar** el `TODO.md` del proyecto con los nuevos pendientes.
4. **NO dejar** logs de auditoría, análisis >100 líneas, ni reportes extensos en la raíz del vault — van a `Archive/chat-logs/`.
5. **Ofrecer compactar memoria** si está >80%.

El próximo chat solo lee el resumen, no el historial completo. Estructura de `Archive/chat-logs/`: subcarpetas por proyecto (Mork, Axion, Veeduria, LlaveInmo, Sistema, General).

## Verificación

Después de cargar Hermes_Context, confirmá que tenés:
- [ ] Lista de servicios web (vault, n8n, GitHub, Vercel)
- [ ] Proyectos activos con rutas locales
- [ ] Reglas de oro (secrets, TODO inmutable, assets en Drive)
- [ ] Infraestructura GCP

## Referencias

- `references/context-bloat-diagnosis.md` — Diagnóstico completo de inflación de contexto (2026-08-07): causas raíz, métricas del vault, contradicciones detectadas.

## Arquitectura SOUL.md (2026-08-07)

SOUL.md (`~/.hermes/SOUL.md`) ahora contiene una directiva de arranque obligatoria que ejecuta `ssh cat README.md` contra `vault.mork.click` antes de cualquier acción del agente. Esto garantiza que el vault README (y por tanto Hermes_Context) se lee SIEMPRE, en TODAS las sesiones, sin depender de que el agente decida cargar este skill. El vault en vault.mork.click es la fuente canónica única; SOUL.md es solo el puntero (~300 tokens). Los datos reales viven en Obsidian, accesibles desde cualquier cliente IA (Hermes CLI, web, otras IAs).
