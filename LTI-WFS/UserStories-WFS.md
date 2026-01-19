# User Stories y Backlog de Producto - Sistema ATS LTI

**Autor:** JMMR  
**Fecha:** 2025-01-27  
**Versión:** 1.0

---

## Índice

1. [User Stories](#user-stories)
2. [Backlog de Producto](#backlog-de-producto)
3. [Experimentación con Prompts](#experimentación-con-prompts)
4. [Tickets de Trabajo Técnicos](#tickets-de-trabajo-técnicos)
5. [Estimación de Esfuerzo](#estimación-de-esfuerzo)

---

## User Stories

### Plantilla Utilizada

Todas las User Stories siguen la siguiente plantilla estándar:

```
**ID:** US-XXX
**Título:** [Título descriptivo y conciso]
**Como** [tipo de usuario]
**Quiero** [acción/funcionalidad deseada]
**Para** [beneficio/valor que se obtiene]

**Prioridad:** [P0/P1/P2/P3]
**Epic:** [Epic relacionado]
**Sprint:** [Sprint estimado]

**Criterios de Aceptación:**
- [ ] Criterio 1
- [ ] Criterio 2
- [ ] Criterio 3

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración pasando
- [ ] Documentación técnica actualizada
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner

**Dependencias:**
- [Lista de dependencias con otras US]

**Notas Técnicas:**
[Consideraciones técnicas relevantes]

**Métricas de Éxito:**
[Métricas que validan el éxito de la funcionalidad]
```

---

### US-001: Creación y Publicación de Vacantes

**ID:** US-001  
**Título:** Como reclutador, quiero crear y publicar vacantes de trabajo en múltiples canales para atraer candidatos calificados

**Como** Reclutador  
**Quiero** crear vacantes de trabajo con toda la información necesaria y publicarlas automáticamente en múltiples job boards y redes sociales  
**Para** optimizar el tiempo de publicación y maximizar el alcance de las ofertas de trabajo

**Prioridad:** P0 (Crítica)  
**Epic:** Gestión de Vacantes y Publicación  
**Sprint:** Sprint 1

**Criterios de Aceptación:**
- [ ] El reclutador puede acceder al formulario de creación de vacantes desde el dashboard
- [ ] El formulario incluye campos obligatorios: título, descripción, requisitos, salario, ubicación, tipo de empleo
- [ ] El sistema valida que todos los campos obligatorios estén completos antes de permitir guardar
- [ ] El reclutador puede configurar las etapas del proceso de selección personalizadas
- [ ] El reclutador puede seleccionar múltiples canales de publicación (LinkedIn, Indeed, Glassdoor, etc.)
- [ ] El sistema requiere aprobación del Hiring Manager antes de publicar
- [ ] Una vez aprobada, la vacante se publica automáticamente en todos los canales seleccionados
- [ ] El sistema muestra confirmación de publicación exitosa en cada canal
- [ ] La vacante queda activa y lista para recibir aplicaciones
- [ ] El sistema registra el estado de la vacante (borrador, pendiente aprobación, publicada, cerrada)

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado (Job Service, Integration Service)
- [ ] Tests unitarios escritos y pasando (cobertura >80%)
- [ ] Tests de integración pasando (publicación en al menos 2 job boards de prueba)
- [ ] Documentación técnica actualizada (API endpoints, flujos de trabajo)
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner
- [ ] Validación de UX con al menos 3 reclutadores

**Dependencias:**
- US-002: Sistema de aprobaciones de vacantes
- Integración con APIs de job boards externos

**Notas Técnicas:**
- Utilizar Job Service para gestión de vacantes
- Integration Service debe manejar publicación asíncrona mediante Message Queue
- Implementar retry logic para fallos en publicación externa
- Cachear plantillas de vacantes para reutilización
- Considerar rate limiting de APIs externas

**Métricas de Éxito:**
- Tiempo promedio de creación de vacante < 10 minutos
- Tasa de éxito de publicación en job boards > 95%
- Reducción del 60% en tiempo de publicación vs proceso manual

---

### US-002: Sistema de Aprobación de Vacantes

**ID:** US-002  
**Título:** Como Hiring Manager, quiero revisar y aprobar/rechazar vacantes antes de su publicación para asegurar calidad y alineación

**Como** Hiring Manager  
**Quiero** recibir notificaciones de vacantes pendientes de aprobación, revisarlas y aprobarlas o rechazarlas con comentarios  
**Para** mantener control de calidad sobre las ofertas publicadas y asegurar que cumplan con los estándares de la empresa

**Prioridad:** P0 (Crítica)  
**Epic:** Gestión de Vacantes y Publicación  
**Sprint:** Sprint 1

**Criterios de Aceptación:**
- [ ] El Hiring Manager recibe notificación por email cuando hay una vacante pendiente de aprobación
- [ ] El Hiring Manager puede ver todas las vacantes pendientes en su dashboard
- [ ] El sistema muestra la información completa de la vacante en modo de revisión
- [ ] El Hiring Manager puede aprobar la vacante con un clic
- [ ] El Hiring Manager puede rechazar la vacante agregando comentarios obligatorios
- [ ] Al aprobar, la vacante se mueve automáticamente a estado "aprobada" y se dispara la publicación
- [ ] Al rechazar, la vacante vuelve al reclutador con los comentarios y estado "requiere cambios"
- [ ] El sistema registra quién aprobó/rechazó y cuándo
- [ ] El reclutador recibe notificación del resultado de la revisión
- [ ] El sistema permite reenvío de vacante modificada para nueva aprobación

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado (Job Service, Notification Service)
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración pasando (flujo completo de aprobación)
- [ ] Documentación técnica actualizada
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner
- [ ] Validación con al menos 2 Hiring Managers

**Dependencias:**
- US-001: Creación de vacantes (parcial, puede desarrollarse en paralelo)
- Sistema de notificaciones básico

**Notas Técnicas:**
- Implementar workflow de aprobación en Job Service
- Usar Message Queue para notificaciones asíncronas
- Registrar historial de aprobaciones en tabla STATUS_HISTORY
- Implementar permisos basados en roles (Hiring Manager role)

**Métricas de Éxito:**
- Tiempo promedio de aprobación < 24 horas
- Tasa de aprobación en primer intento > 70%
- Reducción del 50% en iteraciones de aprobación vs proceso manual

---

### US-003: Recepción y Parsing Automático de CVs

**ID:** US-003  
**Título:** Como sistema, quiero recibir aplicaciones de candidatos y extraer automáticamente información estructurada de sus CVs para facilitar la evaluación

**Como** Sistema ATS  
**Quiero** recibir aplicaciones con CVs adjuntos, parsear automáticamente la información y almacenarla de forma estructurada  
**Para** reducir el tiempo de procesamiento manual y mejorar la calidad de los datos de candidatos

**Prioridad:** P0 (Crítica)  
**Epic:** Recepción y Almacenamiento de Aplicaciones  
**Sprint:** Sprint 2

**Criterios de Aceptación:**
- [ ] El candidato puede subir su CV en formatos: PDF, DOC, DOCX
- [ ] El sistema valida el formato y tamaño del archivo (máx 10MB)
- [ ] El sistema extrae automáticamente: nombre, email, teléfono, experiencia laboral, educación, habilidades
- [ ] El sistema almacena el CV original en S3
- [ ] El sistema crea/actualiza el perfil del candidato con información extraída
- [ ] El sistema asigna un score de confianza a la extracción (0-100%)
- [ ] El reclutador puede revisar y corregir información extraída incorrectamente
- [ ] El sistema indexa el candidato en Elasticsearch para búsquedas
- [ ] El sistema envía email de confirmación al candidato
- [ ] El sistema registra la fuente de la aplicación (job board, portal directo, etc.)

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado (Application Service, Document Service)
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración pasando (parsing de al menos 50 CVs de prueba)
- [ ] Documentación técnica actualizada
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner
- [ ] Precisión de extracción > 85% validada con dataset de prueba

**Dependencias:**
- US-001: Vacantes publicadas (para recibir aplicaciones)
- Servicio de parsing de documentos (puede ser externo o interno)

**Notas Técnicas:**
- Utilizar Document Service para procesamiento de archivos
- Integrar con servicio de parsing (Apache Tika, AWS Textract, o solución custom)
- Procesar parsing de forma asíncrona mediante Message Queue
- Implementar retry logic para CVs que fallan en parsing
- Cachear resultados de parsing para evitar reprocesamiento

**Métricas de Éxito:**
- Tasa de éxito de parsing > 90%
- Precisión de extracción de datos > 85%
- Tiempo promedio de procesamiento < 30 segundos por CV
- Reducción del 70% en tiempo de entrada manual de datos

---

### US-004: Visualización de Pipeline de Candidatos (Kanban)

**ID:** US-004  
**Título:** Como reclutador, quiero visualizar candidatos en un board tipo Kanban organizado por etapas del proceso para gestionar eficientemente el flujo de selección

**Como** Reclutador  
**Quiero** ver todos los candidatos de una vacante organizados en columnas por etapa del proceso, con capacidad de arrastrar y soltar para moverlos entre etapas  
**Para** tener una vista clara del estado de todas las aplicaciones y gestionar el proceso de forma visual e intuitiva

**Prioridad:** P0 (Crítica)  
**Epic:** Pipeline de Candidatos y Seguimiento  
**Sprint:** Sprint 2

**Criterios de Aceptación:**
- [ ] El reclutador puede seleccionar una vacante y ver su pipeline en vista Kanban
- [ ] Cada columna representa una etapa del proceso de selección
- [ ] Cada tarjeta muestra: foto, nombre, posición aplicada, fecha de aplicación, rating (si existe)
- [ ] El reclutador puede arrastrar y soltar candidatos entre columnas
- [ ] Al mover un candidato, el sistema valida que la transición es permitida
- [ ] El sistema registra automáticamente el cambio de etapa con timestamp y usuario
- [ ] El sistema muestra contador de candidatos por etapa
- [ ] El reclutador puede filtrar candidatos por nombre, etapa, o fecha
- [ ] El reclutador puede hacer clic en una tarjeta para ver detalles completos del candidato
- [ ] El sistema actualiza la vista en tiempo real si hay cambios de otros usuarios
- [ ] El sistema muestra indicadores visuales para candidatos que requieren atención (ej: sin respuesta > 7 días)

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado (Frontend React, Application Service)
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración pasando (drag & drop, validaciones)
- [ ] Tests E2E pasando (flujo completo de visualización y movimiento)
- [ ] Documentación técnica actualizada
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner
- [ ] Validación de UX con al menos 5 reclutadores
- [ ] Performance: carga inicial < 2 segundos para pipelines con < 100 candidatos

**Dependencias:**
- US-003: Candidatos en el sistema
- US-001: Vacantes con etapas definidas

**Notas Técnicas:**
- Utilizar librería de drag & drop (react-beautiful-dnd o dnd-kit)
- Implementar WebSockets para actualizaciones en tiempo real
- Cachear estado del pipeline en Redis para mejor performance
- Implementar paginación virtual para pipelines grandes (> 100 candidatos)
- Validar transiciones de etapa en backend (Stage Transition Engine)

**Métricas de Éxito:**
- Tiempo promedio de carga del pipeline < 2 segundos
- Reducción del 40% en tiempo de gestión de candidatos vs vista de lista
- Tasa de adopción de drag & drop > 80% de reclutadores
- Mejora en visibilidad del estado del proceso (métrica cualitativa)

---

### US-005: Programación de Entrevistas con Sincronización de Calendarios

**ID:** US-005  
**Título:** Como reclutador, quiero programar entrevistas con candidatos sincronizando automáticamente con calendarios externos para evitar conflictos

**Como** Reclutador  
**Quiero** programar entrevistas seleccionando fecha/hora, tipo de entrevista, entrevistadores, y que el sistema sincronice automáticamente con Google Calendar/Outlook  
**Para** evitar conflictos de horarios y automatizar el proceso de invitación

**Prioridad:** P1 (Alta)  
**Epic:** Gestión de Entrevistas  
**Sprint:** Sprint 3

**Criterios de Aceptación:**
- [ ] El reclutador puede programar entrevista desde el perfil del candidato o desde el pipeline
- [ ] El formulario permite seleccionar: fecha, hora, duración, tipo de entrevista, entrevistadores
- [ ] El sistema muestra disponibilidad de entrevistadores basado en sus calendarios sincronizados
- [ ] El sistema valida que no haya conflictos de horario
- [ ] El sistema crea eventos en Google Calendar/Outlook de todos los participantes
- [ ] El sistema genera link de video conferencia (Zoom/Meet/Teams) automáticamente
- [ ] El sistema envía invitación por email al candidato con todos los detalles
- [ ] El candidato puede confirmar/cancelar la entrevista desde el email
- [ ] El sistema actualiza el estado de la entrevista según confirmación
- [ ] El sistema envía recordatorios 24h y 1h antes de la entrevista
- [ ] Si hay cancelación, el sistema notifica a todos los participantes y libera el horario

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado (Interview Service, Integration Service)
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración pasando (sincronización con al menos 1 calendario externo)
- [ ] Documentación técnica actualizada
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner
- [ ] Validación con al menos 3 reclutadores usando sus calendarios reales

**Dependencias:**
- US-004: Pipeline de candidatos (para acceder desde ahí)
- Integración con APIs de calendarios (Google Calendar, Microsoft Graph)
- Integración con APIs de video conferencia

**Notas Técnicas:**
- Utilizar OAuth2 para autenticación con calendarios externos
- Implementar sync bidireccional de eventos (crear, actualizar, cancelar)
- Manejar timezones correctamente
- Implementar retry logic para fallos en sincronización
- Cachear disponibilidad de entrevistadores para mejor UX

**Métricas de Éxito:**
- Tasa de éxito de sincronización con calendarios > 95%
- Reducción del 50% en conflictos de horarios
- Tiempo promedio de programación de entrevista < 3 minutos
- Tasa de confirmación de candidatos > 80%

---

### US-006: Sistema de Evaluaciones y Scorecards

**ID:** US-006  
**Título:** Como entrevistador, quiero completar evaluaciones estructuradas usando scorecards para estandarizar el proceso de evaluación

**Como** Entrevistador  
**Quiero** completar evaluaciones después de entrevistas usando plantillas de scorecards con criterios específicos y puntuaciones  
**Para** tener evaluaciones consistentes y objetivas que faciliten la toma de decisiones

**Prioridad:** P1 (Alta)  
**Epic:** Evaluaciones y Tests Online  
**Sprint:** Sprint 3

**Criterios de Aceptación:**
- [ ] El entrevistador puede acceder al scorecard desde la entrevista completada o desde el perfil del candidato
- [ ] El sistema muestra la plantilla de scorecard configurada para el tipo de entrevista
- [ ] El scorecard incluye criterios evaluables con escala de puntuación (ej: 1-5)
- [ ] El entrevistador puede agregar comentarios por criterio y comentarios generales
- [ ] El sistema calcula automáticamente el score total y promedio
- [ ] El entrevistador puede recomendar: avanzar, rechazar, o entrevista adicional
- [ ] El sistema guarda la evaluación y la asocia a la aplicación del candidato
- [ ] El sistema muestra todas las evaluaciones de un candidato en su perfil
- [ ] Solo el entrevistador asignado y el reclutador pueden ver la evaluación
- [ ] El sistema notifica al reclutador cuando se completa una evaluación
- [ ] El sistema agrega automáticamente el candidato a la siguiente etapa si todas las evaluaciones son positivas

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado (Evaluation Service)
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración pasando
- [ ] Documentación técnica actualizada
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner
- [ ] Validación con al menos 3 entrevistadores

**Dependencias:**
- US-005: Entrevistas programadas
- Sistema de plantillas de scorecards (puede ser básico inicialmente)

**Notas Técnicas:**
- Almacenar scorecards en MongoDB para flexibilidad en estructura
- Implementar versionado de plantillas de scorecards
- Calcular scores agregados en tiempo real
- Implementar permisos granulares para visualización de evaluaciones

**Métricas de Éxito:**
- Tasa de completitud de evaluaciones > 90%
- Tiempo promedio de completar evaluación < 5 minutos
- Consistencia en evaluaciones (medida por variabilidad de scores) mejorada en 30%

---

### US-007: Dashboard de Analytics y Reportes Básicos

**ID:** US-007  
**Título:** Como gerente de RRHH, quiero visualizar métricas clave de reclutamiento en un dashboard para tomar decisiones basadas en datos

**Como** Gerente de RRHH  
**Quiero** acceder a un dashboard con KPIs de reclutamiento (time-to-hire, cost-per-hire, tasa de conversión) y generar reportes  
**Para** identificar cuellos de botella, optimizar procesos y justificar inversiones en reclutamiento

**Prioridad:** P1 (Alta)  
**Epic:** Reportes y Analytics  
**Sprint:** Sprint 4

**Criterios de Aceptación:**
- [ ] El dashboard muestra métricas principales: time-to-hire, cost-per-hire, tasa de conversión por etapa, fuente de candidatos más efectiva
- [ ] Las métricas se pueden filtrar por: rango de fechas, departamento, reclutador, vacante
- [ ] Los gráficos se actualizan en tiempo real (o con refresh manual)
- [ ] El usuario puede exportar reportes en PDF, Excel o CSV
- [ ] El dashboard muestra comparativas con períodos anteriores
- [ ] El sistema permite crear reportes personalizados con métricas seleccionadas
- [ ] Los reportes se pueden programar para envío automático por email
- [ ] El dashboard es responsive y se visualiza correctamente en móvil
- [ ] El sistema muestra alertas para métricas fuera de rangos normales

**Definición de Terminado (DoD):**
- [ ] Código desarrollado y revisado (Analytics Service, Frontend)
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración pasando
- [ ] Documentación técnica actualizada
- [ ] Desplegado en ambiente de staging
- [ ] Aprobado por Product Owner
- [ ] Validación con al menos 2 gerentes de RRHH
- [ ] Performance: carga de dashboard < 3 segundos

**Dependencias:**
- Datos históricos de aplicaciones, entrevistas, evaluaciones
- Sistema de exportación de reportes

**Notas Técnicas:**
- Utilizar Analytics Service para cálculos de métricas
- Cachear resultados de agregaciones en Redis (TTL 15 minutos)
- Implementar paginación y lazy loading para grandes volúmenes de datos
- Usar librerías de visualización (Chart.js, D3.js, o similar)
- Considerar procesamiento asíncrono para reportes complejos

**Métricas de Éxito:**
- Tiempo de carga del dashboard < 3 segundos
- Precisión de métricas calculadas > 99%
- Tasa de uso del dashboard > 60% de gerentes semanalmente
- Reducción del 40% en tiempo de generación de reportes vs proceso manual

---

## Backlog de Producto

### Metodología de Priorización

Se utilizó la metodología **MoSCoW** (Must have, Should have, Could have, Won't have) combinada con **Value vs Effort** para priorizar las User Stories. Además, se consideró la dependencia entre historias y el orden lógico de implementación.

### Matriz de Priorización

| US ID | Título | Prioridad MoSCoW | Valor de Negocio | Esfuerzo | Prioridad Final | Sprint |
|-------|--------|-------------------|------------------|----------|-----------------|--------|
| US-001 | Creación y Publicación de Vacantes | MUST | Alto | Alto | P0 | Sprint 1 |
| US-002 | Sistema de Aprobación de Vacantes | MUST | Alto | Medio | P0 | Sprint 1 |
| US-003 | Recepción y Parsing de CVs | MUST | Alto | Alto | P0 | Sprint 2 |
| US-004 | Pipeline Kanban de Candidatos | MUST | Alto | Medio | P0 | Sprint 2 |
| US-005 | Programación de Entrevistas | SHOULD | Alto | Alto | P1 | Sprint 3 |
| US-006 | Sistema de Evaluaciones | SHOULD | Alto | Medio | P1 | Sprint 3 |
| US-007 | Dashboard de Analytics | SHOULD | Medio | Alto | P1 | Sprint 4 |

### Justificación de Priorización

**Sprint 1 (P0 - Must Have):**
- **US-001 y US-002**: Son la base del sistema. Sin vacantes publicadas, no hay candidatos. Sin aprobaciones, no hay control de calidad. Estas dos historias deben ir juntas y son críticas para el MVP.

**Sprint 2 (P0 - Must Have):**
- **US-003**: Necesaria para recibir y procesar aplicaciones. Sin esto, no hay datos de candidatos.
- **US-004**: Crítica para la gestión diaria de reclutadores. El pipeline Kanban es la funcionalidad core del ATS.

**Sprint 3 (P1 - Should Have):**
- **US-005 y US-006**: Mejoran significativamente la experiencia pero no bloquean el MVP. Pueden desarrollarse en paralelo parcialmente.

**Sprint 4 (P1 - Should Have):**
- **US-007**: Importante para gestión estratégica pero no crítica para operación diaria. Puede desarrollarse después del MVP.

### Roadmap Visual

```
Sprint 1: Fundación
├── US-001: Creación de Vacantes
└── US-002: Aprobación de Vacantes

Sprint 2: Procesamiento
├── US-003: Parsing de CVs
└── US-004: Pipeline Kanban

Sprint 3: Evaluación
├── US-005: Programación Entrevistas
└── US-006: Evaluaciones

Sprint 4: Analytics
└── US-007: Dashboard
```

---

## Experimentación con Prompts

### Prompt 1: Prompt Básico y Directo

**Prompt utilizado:**
```
Basándote en la documentación del sistema ATS de LTI (LTI-WFS.md), genera un backlog de producto priorizado con las siguientes User Stories:

[Se listan las 7 User Stories]

Prioriza las historias usando metodología MoSCoW y considera las dependencias entre ellas. Organiza el backlog por sprints considerando que cada sprint tiene capacidad para 2-3 historias de tamaño medio.
```

**Resultado:**
- El prompt generó un backlog básico pero sin justificación detallada
- No consideró suficientemente las dependencias técnicas
- La priorización fue superficial

**Efectividad:** ⭐⭐ (2/5)

---

### Prompt 2: Prompt Estructurado con Contexto Técnico

**Prompt utilizado:**
```
Eres un Product Manager experto en sistemas ATS. Basándote en la documentación técnica completa del sistema ATS de LTI (incluyendo arquitectura de microservicios, modelo de datos, y casos de uso), genera un backlog de producto priorizado.

Contexto del sistema:
- Arquitectura: Microservicios (Job Service, Application Service, Interview Service, etc.)
- Base de datos: PostgreSQL, MongoDB, Redis, Elasticsearch
- Frontend: React
- Backend: Node.js/Express, Python/FastAPI

User Stories a priorizar:
[Se listan las 7 User Stories con sus detalles completos]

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

**Resultado:**
- Generó un backlog mucho más completo y justificado
- Consideró dependencias técnicas correctamente
- Incluyó análisis de valor vs esfuerzo
- Identificó riesgos y consideraciones
- Roadmap visual claro

**Efectividad:** ⭐⭐⭐⭐⭐ (5/5)

---

### Prompt 3: Prompt con Enfoque en MVP

**Prompt utilizado:**
```
Como Product Manager, necesito definir el MVP (Minimum Viable Product) del sistema ATS de LTI.

De las siguientes User Stories:
[Se listan las 7 User Stories]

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

**Resultado:**
- Enfoque claro en MVP
- Separación clara entre fases
- Buen análisis de valor por fase
- Pero menos detalle técnico que el Prompt 2

**Efectividad:** ⭐⭐⭐⭐ (4/5)

---

### Prompt 4: Prompt con Análisis de Riesgos

**Prompt utilizado:**
```
Genera un backlog priorizado para el sistema ATS de LTI considerando:

User Stories:
[Se listan las 7 User Stories]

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

**Resultado:**
- Buen análisis de riesgos
- Priorización más conservadora
- Pero menos detalle en justificación de sprints

**Efectividad:** ⭐⭐⭐ (3/5)

---

### Conclusión: Prompt Ganador

**El Prompt 2 (Prompt Estructurado con Contexto Técnico) fue el más efectivo** por las siguientes razones:

1. **Contexto Completo**: Al incluir detalles de arquitectura, el modelo mental del asistente fue más preciso
2. **Instrucciones Estructuradas**: Las 8 instrucciones específicas guiaron al asistente a generar un output completo
3. **Consideración de Dependencias**: El énfasis en dependencias técnicas resultó en un backlog más realista
4. **Justificación Detallada**: El requerimiento de justificar cada decisión generó un backlog más robusto
5. **Output Accionable**: La estructura solicitada (tabla, roadmap, justificaciones) fue directamente utilizable

**Lecciones Aprendidas:**
- Proporcionar contexto técnico mejora significativamente la calidad del output
- Instrucciones numeradas y específicas > instrucciones generales
- Solicitar justificaciones fuerza al asistente a pensar más profundamente
- Combinar múltiples metodologías (MoSCoW + Value vs Effort) da mejores resultados

---

## Tickets de Trabajo Técnicos

Se seleccionó **US-004: Visualización de Pipeline de Candidatos (Kanban)** para desglosar en tickets técnicos detallados, ya que es una funcionalidad compleja que requiere trabajo en múltiples capas del sistema.

### User Story Seleccionada: US-004

**Título:** Como reclutador, quiero visualizar candidatos en un board tipo Kanban organizado por etapas del proceso para gestionar eficientemente el flujo de selección

---

### Ticket TEC-004-001: API Endpoint para Obtener Pipeline de Candidatos

**ID:** TEC-004-001  
**Tipo:** Backend - API  
**Componente:** Application Service  
**Prioridad:** Alta  
**Estimación:** 5 puntos (Fibonacci)

**Descripción:**
Crear endpoint REST en Application Service que retorne los candidatos de una vacante organizados por etapas del pipeline para alimentar el frontend Kanban.

**Criterios de Aceptación:**
- [ ] Endpoint: `GET /api/v1/jobs/:jobId/pipeline`
- [ ] Retorna estructura: `{ stages: [{ id, name, order, applications: [...] }] }`
- [ ] Cada aplicación incluye: id, candidate (nombre, foto, email), appliedAt, currentStage, rating, lastActivityAt
- [ ] Soporta filtros query params: `?status=active&search=nombre`
- [ ] Implementa paginación para pipelines grandes (> 100 aplicaciones)
- [ ] Cachea respuesta en Redis (TTL 5 minutos)
- [ ] Validación de permisos: solo usuarios con acceso a la vacante
- [ ] Manejo de errores: 404 si vacante no existe, 403 si sin permisos

**Tareas Técnicas:**
1. Crear ruta en `routes/pipeline.js`
2. Implementar controller `PipelineController.getPipelineByJobId()`
3. Crear service method `PipelineService.getPipelineWithApplications()`
4. Implementar query optimizada en `PipelineRepository` con JOINs
5. Agregar cache layer con Redis
6. Implementar validación de permisos
7. Escribir tests unitarios (cobertura >80%)
8. Escribir tests de integración
9. Documentar endpoint en Swagger/OpenAPI

**Dependencias:**
- Base de datos con tablas APPLICATION, PIPELINE_STAGE, CANDIDATE
- Redis configurado
- Sistema de autenticación/autorización funcionando

**Archivos a Modificar/Crear:**
- `services/application-service/routes/pipeline.js` (nuevo)
- `services/application-service/controllers/PipelineController.js` (nuevo)
- `services/application-service/services/PipelineService.js` (modificar)
- `services/application-service/repositories/PipelineRepository.js` (modificar)
- `services/application-service/middleware/auth.js` (usar existente)
- `services/application-service/utils/cache.js` (modificar)

**Notas Técnicas:**
- Usar JOINs optimizados para evitar N+1 queries
- Considerar usar GraphQL en el futuro para queries más flexibles
- Cache invalidation cuando cambie estado de aplicación

---

### Ticket TEC-004-002: API Endpoint para Mover Candidato entre Etapas

**ID:** TEC-004-002  
**Tipo:** Backend - API  
**Componente:** Application Service  
**Prioridad:** Alta  
**Estimación:** 8 puntos (Fibonacci)

**Descripción:**
Crear endpoint REST que permita mover una aplicación de candidato entre etapas del pipeline, validando transiciones permitidas y registrando el historial.

**Criterios de Aceptación:**
- [ ] Endpoint: `PATCH /api/v1/applications/:applicationId/stage`
- [ ] Body: `{ newStageId: number, reason?: string }`
- [ ] Valida que la transición de etapa es permitida (Stage Transition Engine)
- [ ] Actualiza APPLICATION.current_stage_id
- [ ] Crea registro en STATUS_HISTORY
- [ ] Publica evento en Message Queue: `application.stage.changed`
- [ ] Invalida cache del pipeline
- [ ] Envía notificación al candidato si cambia a etapa final (aceptado/rechazado)
- [ ] Retorna aplicación actualizada con nueva etapa
- [ ] Manejo de errores: 400 si transición no permitida, 404 si aplicación no existe

**Tareas Técnicas:**
1. Crear ruta en `routes/applications.js`
2. Implementar controller `ApplicationController.moveToStage()`
3. Crear `StageTransitionEngine` con lógica de validación
4. Implementar `StageTransitionService.transitionApplication()`
5. Crear método en `StatusHistoryRepository` para registrar cambios
6. Integrar con Event Publisher para Message Queue
7. Integrar con Notification Service para notificaciones
8. Implementar cache invalidation
9. Escribir tests unitarios (incluyendo casos edge de transiciones)
10. Escribir tests de integración (flujo completo)
11. Documentar endpoint

**Dependencias:**
- TEC-004-001: Endpoint de pipeline (para invalidar cache)
- Message Queue configurado (RabbitMQ)
- Notification Service básico

**Archivos a Modificar/Crear:**
- `services/application-service/routes/applications.js` (modificar)
- `services/application-service/controllers/ApplicationController.js` (modificar)
- `services/application-service/services/StageTransitionService.js` (nuevo)
- `services/application-service/engines/StageTransitionEngine.js` (nuevo)
- `services/application-service/repositories/StatusHistoryRepository.js` (nuevo)
- `services/application-service/utils/eventPublisher.js` (modificar)

**Notas Técnicas:**
- Stage Transition Engine debe ser extensible para reglas de negocio futuras
- Considerar transiciones automáticas basadas en reglas (workflows)
- Evento en Message Queue permite que otros servicios reaccionen (ej: analytics)

---

### Ticket TEC-004-003: Componente React Kanban Board

**ID:** TEC-004-003  
**Tipo:** Frontend - Componente  
**Componente:** Web Application (React)  
**Prioridad:** Alta  
**Estimación:** 8 puntos (Fibonacci)

**Descripción:**
Crear componente React reutilizable de Kanban Board que muestre candidatos organizados por etapas con funcionalidad de drag & drop.

**Criterios de Aceptación:**
- [ ] Componente `PipelineKanbanBoard` recibe prop `pipelineData` con estructura de etapas y aplicaciones
- [ ] Renderiza columnas (etapas) con tarjetas (aplicaciones) usando drag & drop
- [ ] Cada tarjeta muestra: foto, nombre, posición, fecha aplicación, rating (si existe)
- [ ] Indicador visual para candidatos que requieren atención (ej: badge rojo si > 7 días sin actividad)
- [ ] Al arrastrar tarjeta, muestra preview durante el drag
- [ ] Al soltar en nueva columna, llama API para mover candidato
- [ ] Muestra loading state durante la transición
- [ ] Muestra error si la transición falla y revierte visualmente
- [ ] Soporta filtrado por nombre (búsqueda en tiempo real)
- [ ] Responsive: en móvil muestra lista en lugar de columnas
- [ ] Accesibilidad: soporta navegación por teclado

**Tareas Técnicas:**
1. Instalar dependencia `@dnd-kit/core` y `@dnd-kit/sortable` (o `react-beautiful-dnd`)
2. Crear componente `PipelineKanbanBoard.jsx`
3. Crear subcomponente `PipelineColumn.jsx` para cada etapa
4. Crear subcomponente `CandidateCard.jsx` para cada candidato
5. Implementar lógica de drag & drop
6. Integrar con API service para mover candidatos
7. Implementar manejo de estados (loading, error, success)
8. Agregar filtro de búsqueda
9. Implementar responsive design (breakpoint móvil)
10. Agregar tests unitarios con React Testing Library
11. Agregar tests E2E con Cypress (opcional pero recomendado)
12. Documentar props y uso del componente

**Dependencias:**
- TEC-004-001: API endpoint de pipeline
- TEC-004-002: API endpoint para mover candidatos
- Design system con componentes base (Button, Card, etc.)

**Archivos a Modificar/Crear:**
- `web-app/src/components/pipeline/PipelineKanbanBoard.jsx` (nuevo)
- `web-app/src/components/pipeline/PipelineColumn.jsx` (nuevo)
- `web-app/src/components/pipeline/CandidateCard.jsx` (nuevo)
- `web-app/src/services/api/pipelineService.js` (nuevo)
- `web-app/src/hooks/usePipeline.js` (nuevo - custom hook)
- `web-app/src/components/pipeline/PipelineKanbanBoard.test.jsx` (nuevo)

**Notas Técnicas:**
- Considerar usar `@dnd-kit` en lugar de `react-beautiful-dnd` (más moderno y mantenido)
- Implementar optimización con `React.memo` para CandidateCard si hay muchos candidatos
- Considerar virtualización si hay > 50 candidatos por etapa
- Usar Context API o Redux para estado global del pipeline si se necesita en múltiples vistas

---

### Ticket TEC-004-004: Página de Pipeline con Integración Completa

**ID:** TEC-004-004  
**Tipo:** Frontend - Página  
**Componente:** Web Application (React)  
**Prioridad:** Alta  
**Estimación:** 5 puntos (Fibonacci)

**Descripción:**
Crear página completa de Pipeline que integre el Kanban Board con filtros, búsqueda, y navegación al detalle de candidatos.

**Criterios de Aceptación:**
- [ ] Ruta: `/jobs/:jobId/pipeline`
- [ ] Muestra selector de vacante si usuario tiene acceso a múltiples
- [ ] Integra componente PipelineKanbanBoard
- [ ] Barra de filtros: búsqueda por nombre, filtro por etapa, filtro por fecha
- [ ] Botón "Ver Detalles" en cada tarjeta que navega a perfil del candidato
- [ ] Contador de candidatos por etapa visible
- [ ] Botón de refresh manual
- [ ] Loading skeleton mientras carga datos
- [ ] Manejo de errores con mensaje amigable
- [ ] Breadcrumbs: Home > Vacantes > [Nombre Vacante] > Pipeline
- [ ] Botón "Exportar Pipeline" (futuro, puede ser placeholder)

**Tareas Técnicas:**
1. Crear página `PipelinePage.jsx`
2. Configurar ruta en React Router
3. Crear componente `PipelineFilters.jsx` para barra de filtros
4. Integrar PipelineKanbanBoard
5. Implementar lógica de filtrado (client-side inicialmente)
6. Integrar con React Router para navegación
7. Implementar loading states
8. Implementar error boundaries
9. Agregar breadcrumbs component
10. Escribir tests de integración de la página completa
11. Validar UX con usuarios reales

**Dependencias:**
- TEC-004-003: Componente Kanban Board
- Sistema de routing configurado
- Página de detalle de candidato (puede ser básica inicialmente)

**Archivos a Modificar/Crear:**
- `web-app/src/pages/PipelinePage.jsx` (nuevo)
- `web-app/src/components/pipeline/PipelineFilters.jsx` (nuevo)
- `web-app/src/routes/index.js` (modificar)
- `web-app/src/components/common/Breadcrumbs.jsx` (nuevo o usar existente)

**Notas Técnicas:**
- Considerar mover lógica de filtrado a backend si hay muchos candidatos (> 100)
- Implementar debounce en búsqueda para mejor performance
- Considerar guardar estado de filtros en URL query params para compartir

---

### Ticket TEC-004-005: Actualizaciones en Tiempo Real con WebSockets

**ID:** TEC-004-005  
**Tipo:** Backend + Frontend - Real-time  
**Componente:** Application Service + Web Application  
**Prioridad:** Media  
**Estimación:** 8 puntos (Fibonacci)

**Descripción:**
Implementar actualizaciones en tiempo real del pipeline cuando múltiples usuarios están viendo la misma vacante, usando WebSockets.

**Criterios de Aceptación:**
- [ ] Backend: Servidor WebSocket que escucha eventos de cambio de etapa
- [ ] Backend: Emite evento `pipeline.updated` cuando cambia etapa de aplicación
- [ ] Frontend: Se conecta a WebSocket al cargar página de pipeline
- [ ] Frontend: Recibe actualizaciones y actualiza UI sin refresh
- [ ] Frontend: Muestra indicador visual cuando hay actualización (ej: badge "Actualizado")
- [ ] Maneja reconexión automática si se pierde conexión
- [ ] No duplica actualizaciones si el cambio fue hecho por el mismo usuario
- [ ] Performance: maneja hasta 50 usuarios simultáneos viendo mismo pipeline

**Tareas Técnicas:**
1. Configurar servidor WebSocket en Application Service (usar Socket.io o ws)
2. Crear WebSocket handler para eventos de pipeline
3. Emitir evento cuando StageTransitionService completa transición
4. Frontend: Instalar y configurar cliente WebSocket
5. Frontend: Crear hook `usePipelineWebSocket` para manejar conexión
6. Frontend: Integrar hook en PipelinePage
7. Frontend: Implementar lógica de actualización optimista
8. Implementar reconexión automática con exponential backoff
9. Agregar tests de integración WebSocket
10. Documentar protocolo de mensajes WebSocket

**Dependencias:**
- TEC-004-002: Movimiento de candidatos (para emitir eventos)
- TEC-004-004: Página de pipeline

**Archivos a Modificar/Crear:**
- `services/application-service/websocket/pipelineHandler.js` (nuevo)
- `services/application-service/services/StageTransitionService.js` (modificar - emitir evento)
- `web-app/src/hooks/usePipelineWebSocket.js` (nuevo)
- `web-app/src/pages/PipelinePage.jsx` (modificar - integrar WebSocket)

**Notas Técnicas:**
- Considerar usar Redis Pub/Sub para escalar WebSockets en múltiples servidores
- Implementar rate limiting en WebSocket para prevenir abuso
- Considerar usar Server-Sent Events (SSE) como alternativa más simple si no se necesita bidireccionalidad

---

### Ticket TEC-004-006: Optimización de Performance para Pipelines Grandes

**ID:** TEC-004-006  
**Tipo:** Backend + Frontend - Performance  
**Componente:** Application Service + Web Application  
**Prioridad:** Media  
**Estimación:** 5 puntos (Fibonacci)

**Descripción:**
Optimizar el rendimiento del pipeline para manejar vacantes con más de 100 candidatos sin degradación de UX.

**Criterios de Aceptación:**
- [ ] Backend: Implementa paginación virtual (carga solo candidatos visibles + buffer)
- [ ] Backend: Query optimizada con índices en base de datos
- [ ] Frontend: Virtualización de columnas y tarjetas (solo renderiza visibles)
- [ ] Frontend: Lazy loading de imágenes de candidatos
- [ ] Tiempo de carga inicial < 2 segundos para pipeline con 200 candidatos
- [ ] Scroll fluido sin lag
- [ ] Memory usage estable (< 100MB adicionales)

**Tareas Técnicas:**
1. Backend: Agregar índices en tablas APPLICATION, PIPELINE_STAGE
2. Backend: Implementar paginación en endpoint de pipeline
3. Backend: Optimizar query con EXPLAIN ANALYZE
4. Frontend: Instalar `react-window` o `react-virtualized`
5. Frontend: Implementar virtualización en PipelineKanbanBoard
6. Frontend: Implementar lazy loading de imágenes
7. Frontend: Implementar infinite scroll o paginación
8. Medir performance con Chrome DevTools
9. Optimizar re-renders con React.memo y useMemo
10. Agregar tests de performance (Lighthouse CI)

**Dependencias:**
- TEC-004-001: Endpoint de pipeline
- TEC-004-003: Componente Kanban Board

**Archivos a Modificar/Crear:**
- `services/application-service/repositories/PipelineRepository.js` (modificar - paginación)
- `services/application-service/migrations/add_pipeline_indexes.sql` (nuevo)
- `web-app/src/components/pipeline/PipelineKanbanBoard.jsx` (modificar - virtualización)
- `web-app/src/utils/performance.js` (nuevo - utilidades de performance)

**Notas Técnicas:**
- Considerar usar GraphQL con paginación cursor-based para mejor performance
- Implementar debounce en scroll events
- Considerar usar Web Workers para procesamiento pesado si es necesario

---

## Estimación de Esfuerzo

### Metodología Utilizada

Se utilizó **Planning Poker con Escala Fibonacci** para estimar el esfuerzo de los tickets técnicos. La estimación se realizó considerando:

- **Complejidad técnica**
- **Riesgo e incertidumbre**
- **Dependencias externas**
- **Esfuerzo de testing**
- **Esfuerzo de documentación**

### Escala de Puntos de Historia (Fibonacci)

- **1 punto**: Tarea muy simple, < 4 horas
- **2 puntos**: Tarea simple, 4-8 horas
- **3 puntos**: Tarea moderada, 1-2 días
- **5 puntos**: Tarea compleja, 2-3 días
- **8 puntos**: Tarea muy compleja, 3-5 días
- **13 puntos**: Tarea extremadamente compleja, > 1 semana (debe dividirse)

### Conversión a Horas (Referencia)

Para facilitar la planificación, se estableció la siguiente conversión aproximada:
- **1 punto** ≈ 4 horas
- **2 puntos** ≈ 8 horas (1 día)
- **3 puntos** ≈ 16 horas (2 días)
- **5 puntos** ≈ 24 horas (3 días)
- **8 puntos** ≈ 40 horas (1 semana)

*Nota: Estas conversiones son aproximadas y pueden variar según la velocidad del equipo.*

---

### Estimación Detallada por Ticket

| Ticket ID | Título | Puntos Fibonacci | Horas Estimadas | Días Estimados | Complejidad |
|-----------|--------|------------------|-----------------|----------------|-------------|
| TEC-004-001 | API Endpoint para Obtener Pipeline | 5 | 24h | 3 días | Media-Alta |
| TEC-004-002 | API Endpoint para Mover Candidato | 8 | 40h | 1 semana | Alta |
| TEC-004-003 | Componente React Kanban Board | 8 | 40h | 1 semana | Alta |
| TEC-004-004 | Página de Pipeline Completa | 5 | 24h | 3 días | Media |
| TEC-004-005 | Actualizaciones en Tiempo Real | 8 | 40h | 1 semana | Alta |
| TEC-004-006 | Optimización de Performance | 5 | 24h | 3 días | Media-Alta |
| **TOTAL** | **6 tickets** | **39 puntos** | **192 horas** | **~5 semanas** | - |

### Desglose por Tipo de Trabajo

**Backend (API + Lógica de Negocio):**
- TEC-004-001: 5 puntos
- TEC-004-002: 8 puntos
- TEC-004-005 (Backend): 4 puntos (50% del ticket)
- **Subtotal Backend: 17 puntos (~85 horas)**

**Frontend (UI + Integración):**
- TEC-004-003: 8 puntos
- TEC-004-004: 5 puntos
- TEC-004-005 (Frontend): 4 puntos (50% del ticket)
- TEC-004-006 (Frontend): 3 puntos (60% del ticket)
- **Subtotal Frontend: 20 puntos (~100 horas)**

**Performance + Optimización:**
- TEC-004-006 (Backend): 2 puntos (40% del ticket)
- **Subtotal Performance: 2 puntos (~10 horas)**

### Estimación por Sprint (Asumiendo 2 semanas por sprint)

**Sprint 1 (Semana 1-2):**
- TEC-004-001: API Obtener Pipeline (5 puntos)
- TEC-004-002: API Mover Candidato (8 puntos)
- **Total Sprint 1: 13 puntos (~65 horas)**

**Sprint 2 (Semana 3-4):**
- TEC-004-003: Componente Kanban Board (8 puntos)
- TEC-004-004: Página Pipeline Completa (5 puntos)
- **Total Sprint 2: 13 puntos (~65 horas)**

**Sprint 3 (Semana 5-6):**
- TEC-004-005: WebSockets Tiempo Real (8 puntos)
- TEC-004-006: Optimización Performance (5 puntos)
- **Total Sprint 3: 13 puntos (~65 horas)**

### Consideraciones Adicionales

**Buffer de Contingencia:**
- Se recomienda agregar un 20% de buffer para imprevistos
- **Buffer: 8 puntos adicionales (~40 horas)**
- **Total con buffer: 47 puntos (~235 horas / ~6 semanas)**

**Factores de Riesgo:**
1. **Integración con servicios externos** (TEC-004-005): Riesgo medio - puede requerir más tiempo si hay problemas de conectividad
2. **Performance con grandes volúmenes** (TEC-004-006): Riesgo medio - puede requerir iteraciones adicionales de optimización
3. **Drag & Drop cross-browser** (TEC-004-003): Riesgo bajo - librerías modernas manejan bien la compatibilidad

**Recomendaciones:**
- Iniciar con TEC-004-001 y TEC-004-002 en paralelo (backend y frontend pueden trabajar simultáneamente después de definir API contract)
- TEC-004-005 puede posponerse si no es crítico para MVP
- TEC-004-006 puede ser iterativo: versión básica primero, optimizaciones después

---

## Resumen Ejecutivo

Este documento presenta la documentación completa para iniciar la implementación del sistema ATS de LTI, incluyendo:

✅ **7 User Stories** detalladas con plantilla estándar  
✅ **Backlog priorizado** usando metodología MoSCoW  
✅ **Experimentación con 4 prompts** diferentes y análisis de efectividad  
✅ **6 Tickets técnicos** desglosados de US-004 (Pipeline Kanban)  
✅ **Estimación de esfuerzo** usando Planning Poker (Fibonacci)  

**Total estimado para US-004: 39 puntos de historia (~192 horas / ~5 semanas)**

El backlog está organizado en 4 sprints iniciales, priorizando funcionalidades críticas (P0) que forman el MVP del sistema, seguidas de mejoras importantes (P1) que elevan la experiencia de usuario.

---

**Próximos Pasos:**
1. Revisar y aprobar User Stories con stakeholders
2. Refinar estimaciones en sesión de Planning Poker con el equipo
3. Asignar tickets a desarrolladores según especialización (backend/frontend)
4. Iniciar Sprint 1 con US-001 y US-002

---

*Documento generado el 2025-01-27*  
*Versión 1.0*
