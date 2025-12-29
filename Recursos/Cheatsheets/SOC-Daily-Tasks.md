---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - soc
  - operaciones
  - daily
---

# SOC Daily Tasks Cheatsheet

## Checklist Inicio de Turno

```markdown
□ Revisar handoff del turno anterior
□ Verificar estado de herramientas (SIEM, EDR, etc.)
□ Revisar tickets/casos abiertos
□ Verificar alertas pendientes
□ Revisar threat intel del dia
□ Confirmar comunicaciones importantes
```

## Triage de Alertas

### Proceso de Triage

```
1. IDENTIFICAR
   - Leer alerta completa
   - Entender que disparo la alerta
   - Identificar host/user afectado

2. VALIDAR
   - Es falso positivo conocido?
   - Existe contexto que lo explique?
   - Verificar en threat intel

3. ENRIQUECER
   - Buscar IOCs en herramientas
   - Agregar contexto de asset/user
   - Correlacionar con otros eventos

4. DECIDIR
   - Cerrar como FP con documentacion
   - Escalar para investigacion
   - Tomar accion inmediata si critico

5. DOCUMENTAR
   - Registrar decision y razon
   - Actualizar ticket
   - Notificar si necesario
```

### Clasificacion de Severidad

| Severidad | Criterio | Response Time |
|-----------|----------|---------------|
| Critical | Data breach, ransomware, ejecutivo afectado | Inmediato |
| High | Compromiso confirmado, malware activo | < 1 hora |
| Medium | Actividad sospechosa, investigacion requerida | < 4 horas |
| Low | Anomalia menor, review cuando posible | < 24 horas |
| Info | Eventos normales de documentar | Batch |

## Investigacion Basica

### Pasos de Investigacion

```markdown
1. TIMELINE
   □ Cuando empezo?
   □ Que paso primero?
   □ Secuencia de eventos

2. SCOPE
   □ Cuantos hosts afectados?
   □ Cuantos usuarios?
   □ Que datos en riesgo?

3. ENTRY POINT
   □ Como entro la amenaza?
   □ Email, web, USB, RDP?

4. INDICATORS
   □ IPs maliciosas
   □ Dominios sospechosos
   □ Hashes de archivos
   □ Command lines

5. IMPACT
   □ Datos comprometidos?
   □ Persistence establecida?
   □ Lateral movement?
```

## Documentacion

### Campos de Ticket

```markdown
## Ticket: [ID]

### Summary
[1-2 oraciones describiendo el incidente]

### Initial Alert
- Alert Name:
- Time:
- Source:
- Severity:

### Affected Assets
- Host(s):
- User(s):
- IP(s):

### Investigation
- Steps taken:
- Findings:
- IOCs:

### Actions Taken
- [lista de acciones]

### Status
- Open/Investigating/Resolved

### Next Steps
- [si aplica]
```

## Comunicacion

### Cuando Escalar

```
ESCALAR INMEDIATO SI:
□ VIP/Ejecutivo afectado
□ Data breach confirmado
□ Ransomware activo
□ Multiple sistemas comprometidos
□ Amenaza persistente
□ Incertidumbre sobre severidad
```

### Plantilla de Escalacion

```
To: [Manager/IR Lead]
Subject: [URGENTE/HIGH] Incident - [Brief Description]

Summary:
- What: [tipo de incidente]
- When: [timestamp]
- Where: [host/user]
- Impact: [assessment]

Current Status:
- [acciones tomadas]

Request:
- [que necesitas]
```

## Metricas a Trackear

```markdown
POR TURNO:
□ Alertas procesadas
□ Tickets creados
□ Tickets cerrados
□ Tiempo promedio de triage
□ Escalaciones

POR INCIDENTE:
□ Time to Detect (TTD)
□ Time to Triage (TTT)
□ Time to Contain (TTC)
□ Time to Resolve (TTR)
```

## Fin de Turno

### Handoff Checklist

```markdown
## Handoff Report - [Fecha] [Turno]

### Incidents Open
1. [INC-001] - Status: Investigating
   - Brief: [description]
   - Next: [what needs to happen]

2. [INC-002] - Status: Waiting
   - Brief: [description]
   - Waiting for: [what]

### Notable Events
- [evento 1]
- [evento 2]

### System Status
- SIEM: OK/Issue
- EDR: OK/Issue
- Firewall: OK/Issue

### Pending Tasks
- [tarea 1]
- [tarea 2]

### Notes for Next Shift
- [notas importantes]
```

## Quick Reference

### Prioridades

```
1. Contener amenazas activas
2. Investigar alertas criticas
3. Responder tickets SLA
4. Investigar alertas high
5. Documentar y cerrar casos
6. Revisar alertas medium/low
7. Proactive hunting (si tiempo)
```

### Recursos Rapidos

```
THREAT INTEL:
- VirusTotal
- AbuseIPDB
- URLScan.io

DOCUMENTATION:
- Wiki interno
- Playbooks
- Runbooks

CONTACTS:
- SOC Manager: [ext]
- IR Lead: [ext]
- IT Support: [ext]
```

## Tips Diarios

```markdown
□ Tomar breaks regulares
□ Documentar todo
□ Preguntar si hay dudas
□ Comunicar proactivamente
□ Mantener tickets actualizados
□ Aprender algo nuevo cada dia
```
