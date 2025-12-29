---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 5
status: not-started
difficulty: beginner
tags:
  - concepto
  - post-incidente
  - lessons-learned
  - incident-response
---

# Actividad Post-Incidente

## Resumen

> [!abstract] En una frase
> La fase post-incidente documenta lecciones aprendidas, mejora procesos y detecciones, y cierra formalmente el incidente.

---

## Por Que Post-Incidente

```
Sin esta fase:
- Mismos errores se repiten
- No hay mejora continua
- Conocimiento se pierde
- Detecciones no mejoran

Con esta fase:
- Aprendemos de cada incidente
- Mejoramos defensas
- Documentamos para futuro
- Cerramos gaps
```

---

## Lessons Learned Meeting

### Cuando

```
- 1-2 semanas post-incidente
- Cuando detalles estan frescos
- Despues de recuperacion completa
```

### Participantes

```
- Equipo IR completo
- IT/Sysadmin involucrados
- Management (para criticos)
- Opcional: Legal, HR, PR
```

### Preguntas a Responder

```
1. Que paso exactamente?
   - Timeline completo
   - Causa raiz

2. Que hicimos bien?
   - Que funciono
   - Que podemos replicar

3. Que pudimos hacer mejor?
   - Gaps identificados
   - Delays y problemas

4. Que cambios necesitamos?
   - Personas
   - Procesos
   - Tecnologia
```

---

## Documentacion Final

### Reporte de Incidente

```markdown
# Incident Report: INC-2024-001

## Executive Summary
Breve resumen para management (1 parrafo)

## Timeline
| Fecha/Hora | Evento |
|------------|--------|
| ... | ... |

## Impacto
- Sistemas afectados
- Datos comprometidos
- Downtime
- Costo estimado

## Causa Raiz
Como inicio el incidente

## Acciones Tomadas
Lista de acciones de respuesta

## Recomendaciones
Mejoras propuestas

## IOCs
Hashes, IPs, dominios

## Lecciones Aprendidas
Puntos clave del lessons learned
```

---

## Mejoras a Implementar

### Detecciones

```
Crear nuevas reglas:
- Sigma rules para tecnicas usadas
- SIEM alerts especificas
- EDR custom rules

Ejemplo:
Incidente: PowerShell encoded usado
→ Nueva regla: Detectar -enc en command line
```

### Procesos

```
Actualizar:
□ Playbooks con nuevos pasos
□ Escalation matrix
□ Contact lists
□ Communication templates
```

### Tecnologia

```
Implementar:
□ Nuevos controles
□ Mejor logging
□ Herramientas faltantes
□ Patches pendientes
```

---

## Metricas del Incidente

```
Tiempo:
- Time to Detect (TTD)
- Time to Contain (TTC)
- Time to Eradicate (TTE)
- Time to Recover (TTR)
- Total Duration

Impacto:
- Sistemas afectados
- Usuarios impactados
- Datos comprometidos
- Costo financiero

Respuesta:
- Acciones tomadas
- Recursos utilizados
- Escalaciones
```

---

## Compartir Conocimiento

### Interno

```
- Compartir IOCs con otros equipos
- Actualizar threat intel interno
- Training basado en incidente
- Awareness para usuarios
```

### Externo (si apropiado)

```
- ISACs (Information Sharing)
- Threat intel communities
- Reportar a autoridades
- Contribuir a bases de datos
```

---

## Cierre Formal

### Checklist de Cierre

```
Respuesta:
□ Amenaza completamente eliminada
□ Sistemas restaurados y validados
□ Monitoreo post-incidente completado

Documentacion:
□ Timeline final documentado
□ Reporte de incidente completo
□ IOCs documentados y compartidos

Mejoras:
□ Lessons learned realizado
□ Recomendaciones documentadas
□ Tickets creados para mejoras

Administrativo:
□ Stakeholders notificados de cierre
□ Ticket/caso cerrado
□ Archivado en knowledge base
```

---

## Errores Comunes

```
1. Saltar esta fase por "falta de tiempo"
   → SIEMPRE hacer lessons learned

2. No documentar formalmente
   → Crear reporte completo

3. No implementar mejoras
   → Crear tickets, asignar owners

4. Olvidar compartir IOCs
   → Beneficia a toda la comunidad

5. No actualizar playbooks
   → Incorporar aprendizajes
```

---

## Template Lessons Learned

```markdown
# Lessons Learned: [Incident ID]

## Fecha: [fecha reunion]
## Participantes: [lista]

## Resumen del Incidente
[1-2 parrafos]

## Que Funciono Bien
-
-

## Que Necesita Mejorar
-
-

## Causa Raiz
[Descripcion]

## Recomendaciones
| Recomendacion | Prioridad | Owner | Deadline |
|---------------|-----------|-------|----------|
|               |           |       |          |

## Action Items
- [ ] Item 1
- [ ] Item 2

## Notas Adicionales
```

---

## Preguntas de Repaso

1. **Por que es critica la fase post-incidente?**
2. **Que preguntas se responden en lessons learned?**
3. **Que debe incluir el reporte final de incidente?**
