# Prompts Utilizados para Generación de Backlog

**Autor:** WFS  
**Fecha:** 2025-01-27  
**Contexto:** Generación de backlog de producto para sistema ATS LTI

---

## Prompt 1: Prompt Básico y Directo

### Prompt
```
Basándote en la documentación del sistema ATS de LTI (LTI-WFS.md), genera un backlog de producto priorizado con las siguientes User Stories:

1. US-001: Creación y Publicación de Vacantes
2. US-002: Sistema de Aprobación de Vacantes
3. US-003: Recepción y Parsing Automático de CVs
4. US-004: Visualización de Pipeline de Candidatos (Kanban)
5. US-005: Programación de Entrevistas con Sincronización de Calendarios
6. US-006: Sistema de Evaluaciones y Scorecards
7. US-007: Dashboard de Analytics y Reportes Básicos

Prioriza las historias usando metodología MoSCoW y considera las dependencias entre ellas. Organiza el backlog por sprints considerando que cada sprint tiene capacidad para 2-3 historias de tamaño medio.
```

### Resultado
- Backlog básico generado
- Priorización superficial
- Falta de justificación detallada
- No consideró suficientemente dependencias técnicas

### Efectividad
⭐⭐ (2/5) - Funcional pero incompleto

---

## Prompt 2: Prompt Estructurado con Contexto Técnico ⭐ GANADOR

### Prompt
```
Eres un Product Manager experto en sistemas ATS. Basándote en la documentación técnica completa del sistema ATS de LTI (incluyendo arquitectura de microservicios, modelo de datos, y casos de uso), genera un backlog de producto priorizado.

Contexto del sistema:
- Arquitectura: Microservicios (Job Service, Application Service, Interview Service, etc.)
- Base de datos: PostgreSQL, MongoDB, Redis, Elasticsearch
- Frontend: React
- Backend: Node.js/Express, Python/FastAPI

User Stories a priorizar:
1. US-001: Creación y Publicación de Vacantes
   - Como reclutador, quiero crear vacantes y publicarlas en múltiples job boards
   - Prioridad de negocio: Crítica (P0)
   - Dependencias: Ninguna (es la base)

2. US-002: Sistema de Aprobación de Vacantes
   - Como Hiring Manager, quiero aprobar/rechazar vacantes antes de publicación
   - Prioridad de negocio: Crítica (P0)
   - Dependencias: US-001 (parcial)

3. US-003: Recepción y Parsing Automático de CVs
   - Como sistema, quiero parsear CVs automáticamente para extraer información
   - Prioridad de negocio: Crítica (P0)
   - Dependencias: US-001 (vacantes publicadas)

4. US-004: Visualización de Pipeline de Candidatos (Kanban)
   - Como reclutador, quiero ver candidatos en board Kanban por etapas
   - Prioridad de negocio: Crítica (P0)
   - Dependencias: US-003 (candidatos en sistema)

5. US-005: Programación de Entrevistas con Sincronización de Calendarios
   - Como reclutador, quiero programar entrevistas sincronizando con calendarios
   - Prioridad de negocio: Alta (P1)
   - Dependencias: US-004 (acceso a candidatos)

6. US-006: Sistema de Evaluaciones y Scorecards
   - Como entrevistador, quiero completar evaluaciones estructuradas
   - Prioridad de negocio: Alta (P1)
   - Dependencias: US-005 (entrevistas programadas)

7. US-007: Dashboard de Analytics y Reportes Básicos
   - Como gerente de RRHH, quiero ver métricas de reclutamiento
   - Prioridad de negocio: Alta (P1)
   - Dependencias: Datos históricos de todas las anteriores

Instrucciones:
1. Analiza las dependencias técnicas y de negocio entre las historias
2. Considera el orden lógico de implementación (no puedes tener candidatos sin vacantes)
3. Usa metodología MoSCoW para clasificar
4. Estima esfuerzo relativo (Alto/Medio/Bajo)
5. Organiza en sprints de 2 semanas
6. Justifica cada decisión de priorización
7. Crea una matriz de priorización con valor vs esfuerzo
8. Genera un roadmap visual

Entrega el backlog con:
- Tabla de priorización
- Justificación de cada sprint
- Dependencias identificadas
- Riesgos y consideraciones
```

### Resultado
- Backlog completo y bien justificado
- Consideración correcta de dependencias técnicas
- Análisis de valor vs esfuerzo incluido
- Identificación de riesgos
- Roadmap visual claro
- Output directamente utilizable

### Efectividad
⭐⭐⭐⭐⭐ (5/5) - Excelente, el más efectivo

### Por qué fue efectivo
1. **Contexto técnico completo**: Al incluir detalles de arquitectura, el modelo mental del asistente fue más preciso
2. **Instrucciones estructuradas**: Las 8 instrucciones específicas guiaron al asistente a generar un output completo
3. **Dependencias explícitas**: El énfasis en dependencias técnicas resultó en un backlog más realista
4. **Requerimiento de justificación**: Forzar justificaciones generó un backlog más robusto
5. **Output estructurado**: La estructura solicitada fue directamente utilizable

---

## Prompt 3: Prompt con Enfoque en MVP

### Prompt
```
Como Product Manager, necesito definir el MVP (Minimum Viable Product) del sistema ATS de LTI.

De las siguientes User Stories:

1. US-001: Creación y Publicación de Vacantes
2. US-002: Sistema de Aprobación de Vacantes
3. US-003: Recepción y Parsing Automático de CVs
4. US-004: Visualización de Pipeline de Candidatos (Kanban)
5. US-005: Programación de Entrevistas con Sincronización de Calendarios
6. US-006: Sistema de Evaluaciones y Scorecards
7. US-007: Dashboard de Analytics y Reportes Básicos

1. Identifica cuáles son MUST HAVE para el MVP (las que bloquean el lanzamiento)
2. Identifica cuáles son SHOULD HAVE (mejoran significativamente pero no bloquean)
3. Prioriza considerando:
   - Valor de negocio inmediato
   - Dependencias técnicas
   - Esfuerzo de implementación
   - Riesgo técnico
4. Organiza en fases:
   - Fase 1: MVP Core (Sprint 1-2)
   - Fase 2: MVP Mejorado (Sprint 3-4)
   - Fase 3: Post-MVP (futuro)
5. Para cada fase, explica qué valor entrega al usuario final

Genera un backlog priorizado con esta estructura.
```

### Resultado
- Enfoque claro en MVP
- Separación clara entre fases
- Buen análisis de valor por fase
- Menos detalle técnico que el Prompt 2
- Útil para comunicación con stakeholders de negocio

### Efectividad
⭐⭐⭐⭐ (4/5) - Muy bueno para enfoque MVP

---

## Prompt 4: Prompt con Análisis de Riesgos

### Prompt
```
Genera un backlog priorizado para el sistema ATS de LTI considerando:

User Stories:
1. US-001: Creación y Publicación de Vacantes
2. US-002: Sistema de Aprobación de Vacantes
3. US-003: Recepción y Parsing Automático de CVs
4. US-004: Visualización de Pipeline de Candidatos (Kanban)
5. US-005: Programación de Entrevistas con Sincronización de Calendarios
6. US-006: Sistema de Evaluaciones y Scorecards
7. US-007: Dashboard de Analytics y Reportes Básicos

Para cada historia, analiza:
1. Riesgo técnico (Alto/Medio/Bajo)
2. Riesgo de negocio si no se implementa (Alto/Medio/Bajo)
3. Complejidad de integración con servicios externos
4. Dependencias críticas

Prioriza usando:
- Metodología MoSCoW
- Análisis de riesgo vs valor
- Consideración de dependencias

Organiza en sprints y justifica considerando mitigación de riesgos.
```

### Resultado
- Buen análisis de riesgos
- Priorización más conservadora
- Menos detalle en justificación de sprints
- Útil para identificar riesgos temprano

### Efectividad
⭐⭐⭐ (3/5) - Bueno para análisis de riesgos, pero menos completo

---

## Conclusiones y Lecciones Aprendidas

### Prompt Más Efectivo: Prompt 2

El **Prompt 2 (Prompt Estructurado con Contexto Técnico)** fue el más efectivo porque:

1. **Proporciona contexto completo**: Incluir detalles de arquitectura mejora significativamente la calidad del output
2. **Instrucciones numeradas y específicas**: Guían al asistente de forma clara
3. **Solicita justificaciones**: Fuerza al asistente a pensar más profundamente
4. **Combina metodologías**: MoSCoW + Value vs Effort da mejores resultados
5. **Output estructurado**: La estructura solicitada es directamente utilizable

### Recomendaciones para Futuros Prompts

1. **Siempre incluir contexto técnico** cuando sea relevante
2. **Usar instrucciones numeradas** en lugar de párrafos largos
3. **Solicitar justificaciones** para decisiones importantes
4. **Especificar formato de salida** deseado
5. **Combinar múltiples metodologías** para análisis más completo
6. **Iterar sobre el prompt** basándose en resultados anteriores

### Uso de Prompts según Objetivo

- **Prompt 2**: Para generación completa de backlog técnico detallado
- **Prompt 3**: Para comunicación con stakeholders de negocio (enfoque MVP)
- **Prompt 4**: Para identificación temprana de riesgos
- **Prompt 1**: No recomendado (muy básico)

---

*Documento generado el 2025-01-27*  
*Versión 1.0*
