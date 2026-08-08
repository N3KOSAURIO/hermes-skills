# Diagnóstico de Inflación de Contexto — 2026-08-07

## Síntomas detectados

- Chats nuevos consumiendo ~5% en contexto inicial
- Agentes "perezosos" que cargan skills pesados al arrancar sin necesidad
- Memoria al 83% con reglas duplicadas del vault

## Causas raíz encontradas

### 1. Contradicción en punto de entrada
- `README.md` del vault decía: "1. Leer AI_Rules, 2. MOC_Vault"
- `session-startup` skill decía: "Solo Hermes_Context, AI_Rules solo si escritura"
- Resultado: agentes que seguían el README cargaban 8K+ tokens al inicio

### 2. AI_Rules inflado
- Creció de 246 → 554 líneas en sucesivas sesiones
- Se agregó Regla #59 + sección "Ver también" con 4 wikilinks extra
- 59 reglas = ~4K tokens. Cargarlo "por si acaso" cuesta caro

### 3. Skills no archivados
- 125 skills en catálogo, varios inactivos (apple, smart-home, hardening)
- Cada skill suma ~20 tokens al system prompt solo por existir en el índice

### 4. Memoria con duplicados
- 14 entradas, 83% de capacidad
- Varias reglas ya estaban en AI_Rules o en skills

### 5. Sin resumen de cierre
- Los logs de auditoría y análisis extensos quedan en el vault sin compactar
- Cada nueva sesión hereda ruido acumulado
- No hay mecanismo que al cierre deje un resumen ligero y archive el detalle

## Datos del vault (2026-08-07)

| Métrica | Valor |
|---------|-------|
| Total .md files | 408 |
| Tamaño total | 36MB |
| Archive | 83 archivos |
| Inbox | 3 archivos (16KB) |
| Templates | 140KB |
| Projects | 856KB |
| Knowledge | 452KB |
| AI_Rules | 554 líneas, v3.5 |

## Soluciones aplicadas

| Problema | Solución | Impacto |
|----------|----------|---------|
| README contradictorio | Alineado: "1. Hermes_Context, 2. AI_Rules solo si escribes" | Evita carga innecesaria |
| MOC_Vault desactualizado | Corregido conteo 58→59 reglas, prioridad ajustada | Consistencia |
| Skills inactivos | Archivados 6 categorías en `~/.hermes/skills-archive/` | -225 tokens |
| Memoria inflada | Compactada: 14→5 entradas, 83%→34% | -1,100 chars |
| Sin resumen de cierre | Creado `Archive/chat-logs/` con subcarpetas por proyecto | Próximo chat solo lee resumen |
| Dashboard desincronizado | Pixell: 🟢→🔴 Inactivo en Dashboard_Estados | Consistencia |

## Lecciones para el futuro

1. **Nunca cargar AI_Rules sin necesidad de escritura**: ~4K tokens para leer 60 líneas de Hermes_Context es un desperdicio.
2. **El vault README puede estar desactualizado**: session-startup es la fuente de verdad para el flujo de entrada.
3. **Compactar memoria proactivamente**: si pasa del 80%, ofrecer merge.
4. **Cada chat debe dejar resumen**: el próximo agente no debería tener que leer 200 mensajes para saber qué pasó.
5. **AI_Rules es territorio del usuario**: no tocar sin permiso explícito.
