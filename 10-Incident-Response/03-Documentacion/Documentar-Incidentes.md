---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 11
status: not-started
difficulty: beginner
tags:
  - concepto
  - documentacion
  - tickets
  - incident-response
---

# Documentar Incidentes

## Resumen

> [!abstract] En una frase
> La documentacion adecuada de incidentes preserva el conocimiento, soporta acciones legales, mejora procesos futuros y es requerimiento de cumplimiento.

---

## Por Que Documentar

```
Legal/Compliance:
- Evidencia para litigio
- Requerimiento regulatorio
- Auditorias
- Cyber insurance claims

Operacional:
- Continuidad si analista cambia
- Referencia para incidentes similares
- Metricas y trending
- Lessons learned

Conocimiento:
- Training de nuevos analistas
- Mejora de playbooks
- Deteccion de patrones
```

---

## Que Documentar

### Durante el Incidente

```
□ Fecha/hora de cada evento
□ Quien hizo que accion
□ Decisiones tomadas y por que
□ Hallazgos tecnicos
□ IOCs descubiertos
□ Sistemas afectados
□ Comunicaciones con stakeholders
□ Cambios realizados
□ Evidencia recolectada
```

### Al Cerrar

```
□ Resumen ejecutivo
□ Timeline completo
□ Causa raiz
□ Impacto total
□ Acciones de remediacion
□ Lecciones aprendidas
□ Recomendaciones
□ IOCs finales
```

---

## Principios de Documentacion

```
1. INMEDIATA
   - Documentar mientras ocurre
   - No confiar en memoria
   - Timestamps exactos

2. FACTUAL
   - Hechos, no opiniones
   - "Se observo X" no "Creo que fue Y"
   - Evidencia que soporte afirmaciones

3. COMPLETA
   - Incluir todo relevante
   - Mejor de mas que de menos
   - Screenshots, logs, outputs

4. CLARA
   - Lenguaje simple
   - Estructura consistente
   - Legible por otros

5. PRESERVADA
   - Backup de documentacion
   - Version control si posible
   - Acceso restringido apropiado
```

---

## Estructura del Ticket

```markdown
# Ticket: INC-2024-0042

## Informacion General
- Fecha creacion: 2024-01-15 09:30 UTC
- Reportado por: SIEM Alert / Usuario / Threat Intel
- Asignado a: Analyst Name
- Severidad: P2 - Alta
- Estado: En Investigacion

## Descripcion Inicial
[Que disparo el incidente, alerta inicial, reporte]

## Sistemas Afectados
| Hostname | IP | Rol | Estado |
|----------|-----|-----|--------|
| WS-JOHN-01 | 10.0.1.50 | Workstation | Aislado |

## Timeline
| Fecha/Hora | Evento | Actor | Detalles |
|------------|--------|-------|----------|
| 2024-01-15 09:14 | Email recibido | External | Phishing |
| 2024-01-15 09:17 | Click en link | User | URL maliciosa |

## Investigacion
[Hallazgos del analisis]

## IOCs
- Hash: abc123...
- IP: 45.33.32.156
- Domain: evil.com

## Acciones Tomadas
1. [Accion] - [Quien] - [Cuando]

## Evidencia
- Screenshot_alert.png
- Memory_dump.raw
- Network_capture.pcap

## Notas
[Notas adicionales, comunicaciones]
```

---

## Buenas Practicas

### Timestamps

```
SIEMPRE usar:
- Formato consistente: YYYY-MM-DD HH:MM:SS
- Timezone explicito: UTC preferido
- Precision: Al segundo cuando posible

Ejemplo:
2024-01-15 14:32:45 UTC
No: "esta manana" o "hace rato"
```

### Screenshots

```
Incluir screenshots de:
- Alertas originales
- Outputs de comandos
- Evidencia encontrada
- Configuraciones cambiadas
- Mensajes de error

Tips:
- Nombrar descriptivamente
- No pixelear informacion que necesitas
- Incluir timestamp en screenshot
```

### Comandos y Outputs

```
Documentar:
- Comando exacto ejecutado
- Output completo (o resumen si muy largo)
- Hora de ejecucion
- Sistema donde se ejecuto

Formato:
┌──────────────────────────────────────────────┐
│ [2024-01-15 14:35 UTC] WS-JOHN-01            │
│ PS> Get-Process | Where Name -eq "malware"   │
│                                              │
│ Handles  NPM    PM     WS    CPU    Name     │
│ -------  ---    --     --    ---    ----     │
│     425   35  4532   3210   0.52   malware   │
└──────────────────────────────────────────────┘
```

---

## Chain of Custody

```
Para evidencia que puede usarse legalmente:

Documentar:
□ Que es la evidencia
□ Quien la recolecto
□ Cuando fue recolectada
□ Como fue recolectada
□ Donde se almacena
□ Quien ha accedido
□ Hash para integridad

Formulario ejemplo:
───────────────────────────────────────────────
Evidence ID: EV-2024-001
Type: Memory Dump
Source: WS-JOHN-01 (10.0.1.50)
Collected by: John Smith (jsmith@company.com)
Date/Time: 2024-01-15 15:00 UTC
Method: DumpIt.exe via EDR console
File: memory_WS-JOHN-01_20240115.raw
SHA256: a1b2c3d4...
Storage: \\forensics\cases\INC-2024-0042\
───────────────────────────────────────────────
```

---

## Herramientas de Documentacion

```
Ticketing Systems:
- ServiceNow
- Jira
- TheHive
- RTIR

Wikis/Docs:
- Confluence
- SharePoint
- Notion
- Obsidian

Forensics:
- Case management tools
- Evidence trackers
- Timeline tools
```

---

## Errores Comunes

```
1. "Documento despues"
   → Documentar EN TIEMPO REAL

2. Demasiado vago
   → Ser especifico con detalles

3. Sin timestamps
   → SIEMPRE incluir fecha/hora

4. Solo texto, sin evidencia
   → Screenshots, logs, outputs

5. Lenguaje ambiguo
   → Hechos claros y verificables

6. No actualizar
   → Mantener ticket actualizado

7. Perder evidencia
   → Guardar todo, nombrar bien
```

---

## Template Rapido

```markdown
## [Hora] - [Accion/Evento]

**Que:** [Descripcion breve]

**Hallazgo:**
[Resultado o descubrimiento]

**Evidencia:**
[Screenshot, comando, output]

**Siguiente paso:**
[Que sigue]

---
```

---

## Preguntas de Repaso

1. **Por que es importante documentar durante el incidente, no despues?**
2. **Que elementos debe tener un chain of custody?**
3. **Que formato de timestamp se recomienda usar?**
