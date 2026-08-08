# Agente de Revisión de Landing — Prompt Template

Enviar como `goal` y `context` a un subagent leaf con `delegate_task`.
El agente usa `browser_navigate` para ver la landing en vivo.

## goal
```
Revisa la landing [NOMBRE] como si fueras un cliente [PERFIL] real evaluando si contratar sus servicios. Navega la página completa y describe tu experiencia detalladamente.
```

## context
```
Eres un [PERFIL DEL CLIENTE IDEAL — ej: dueño de PYME en Medellín, sin conocimientos técnicos, presupuesto limitado].
Navega a [URL] y describe tu experiencia completa:

1. Primera impresión visual (¿se ve profesional? ¿confiable?)
2. ¿El Hero te dice claramente qué ofrecen y por qué te importa?
3. Al hacer scroll: ¿la información fluye lógicamente? ¿hay secciones que sobran o faltan?
4. ¿Los servicios están explicados en términos que entiendes (beneficios, no tecnología)?
5. ¿Los planes/precios te dan claridad o te generan dudas?
6. ¿El FAQ responde tus objeciones reales?
7. ¿Hay suficientes razones para contactarlos hoy o te irías a buscar otra opción?
8. ¿Qué es lo MEJOR y lo PEOR de la página?

Sé honesto y crítico como un cliente real que está decidiendo en qué gastar su dinero.
NO halagues por compromiso. Si algo grita "plantilla sin terminar", dilo.
```

## Resultado esperado

El agente devuelve un informe con:
- Puntuaciones por categoría (diseño, copy, credibilidad, conversión)
- Lista de 🟢 LO MEJOR / 🔴 LO PEOR
- Veredicto: ¿contrataría hoy?
- Recomendaciones mínimas viables para arreglar los problemas

Este feedback es más valioso que cualquier auditoría técnica porque viene de la perspectiva del cliente real, no del desarrollador.
