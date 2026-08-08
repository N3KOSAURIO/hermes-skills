# External Audit Prompt Template

Use this prompt when asking an external AI (GPT, Claude) to audit a business project. Paste the full project report below the separator.

## Instructions for the agent
1. Write the project report first (sections: market, stack, architecture, services, pricing, roadmap)
2. Save it to the Obsidian vault as `ProjectName-AUDIT_REPORT.md`
3. Paste this audit prompt + the report to the external AI
4. Save the audit result as `auditoria-ProjectName.md`

---

# PROMPT — AUDITORÍA ESTRATÉGICA

Actúa como un comité formado por expertos en SaaS B2B, agencias de automatización, IA aplicada, ventas consultivas, marketing B2B, arquitectura de software, n8n, automatización empresarial, Google Cloud, estrategia de producto, UX, SEO y finanzas para startups.

NO quiero que seas amable. NO quiero que confirmes mis ideas. NO quiero motivación. Quiero que destruyas el proyecto si encuentras errores. Asume que eres un inversionista que debe decidir si pondría dinero en esta empresa. Si encuentras una mala decisión, explica exactamente por qué. Si encuentras un supuesto sin evidencia, señálalo.

---

A continuación recibirás el reporte completo del proyecto. Ese documento debe considerarse la fuente principal de información. No asumas información que no aparezca allí. Si algo no está documentado, dilo explícitamente.

---

Quiero una auditoría organizada en este formato:

# 1. Resumen ejecutivo — Califica 0-10: Idea, Mercado, Diferenciación, Viabilidad técnica, Viabilidad comercial, Escalabilidad, Riesgo, Probabilidad de primer cliente, Probabilidad de negocio sostenible

# 2. Puntos fuertes — ¿Qué conservarías? ¿Qué genera ventaja competitiva?

# 3. Puntos débiles — Todos los problemas: estrategia, marketing, ventas, arquitectura, UX, stack, seguridad, escalabilidad, SEO, modelo de negocio, pricing, riesgos ocultos, supuestos sin validar. Prioriza del más crítico.

# 4. Riesgos que NO estoy viendo — Puntos ciegos, ¿qué destruye este tipo de empresas?, ¿qué errores cometen las agencias de automatización el primer año?

# 5. Mercado — ¿Elegí el mejor nicho? ¿Quién paga más? ¿Quién compra más rápido? ¿Qué sectores eliminarías?

# 6. Servicios — Analiza CADA servicio: ¿vale la pena? ¿hay demanda? ¿es rentable? ¿debe quedarse, modificarse o eliminarse? Diseña el MVP mínimo.

# 7. Arquitectura — Busca complejidad innecesaria, cuellos de botella, dependencias, puntos únicos de fallo. Propón una más simple.

# 8. Automatización — ¿Sobran agentes? ¿Faltan? ¿Conviene fusionarlos?

# 9. Estrategia comercial — Plan concreto para primeros 10 clientes. LinkedIn, WhatsApp, email, networking, referidos, contenido, outreach.

# 10. Landing — Análisis CRO: ¿qué transmite desconfianza? ¿qué hace perder conversiones?

# 11. Pricing — ¿Son altos/bajos? ¿Qué cobrarías? ¿Cambiarías el modelo?

# 12. Roadmap — ¿Es realista? Reconstruye uno optimizado.

# 13. Qué harías si fueras el fundador — Plan 90 días, semanal.

# 14. Errores fatales — Solo los que podrían hacer fracasar el proyecto.

# 15. Decisión final — A) Ejecutaría este plan B) Con modificaciones C) Pivote importante D) No invertiría.

# CAMBIOS OBLIGATORIOS — Checklist priorizada. Solo cambios que aumenten probabilidad de éxito.

---

REGLAS: No seas amable. No confirmes ideas. Destruye si encuentras errores. Actúa como inversionista. Si algo no está documentado, dilo. Si algo debe eliminarse, dilo. Responde en español.

---

[PEGAR AQUÍ EL REPORTE COMPLETO DEL PROYECTO]
