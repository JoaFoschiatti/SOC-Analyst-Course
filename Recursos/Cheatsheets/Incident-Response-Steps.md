---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - incident-response
  - proceso
---

# Incident Response Steps Cheatsheet

## NIST IR Framework

```
1. Preparation
2. Detection & Analysis
3. Containment, Eradication, Recovery
4. Post-Incident Activity
```

## Fase 1: Preparation

```markdown
□ IR Plan documentado
□ Contactos de emergencia
□ Herramientas preparadas
□ Playbooks actualizados
□ Equipo entrenado
□ Backups verificados
□ Logs centralizados
```

## Fase 2: Detection & Analysis

### Triage Inicial (5 min)

```markdown
□ Validar que alerta es real
□ Determinar tipo de incidente
□ Evaluar severidad inicial
□ Identificar sistemas afectados
□ Documentar timestamp inicial
```

### Clasificacion de Severidad

| Nivel | Descripcion | Response Time |
|-------|-------------|---------------|
| Critical | Data breach, ransomware activo | Inmediato |
| High | Compromiso confirmado | < 1 hora |
| Medium | Actividad sospechosa | < 4 horas |
| Low | Potencial amenaza | < 24 horas |

### Investigacion

```markdown
□ Recolectar evidencia inicial
□ Identificar timeline
□ Determinar scope
□ Identificar entry point
□ Buscar IOCs
□ Determinar lateral movement
```

## Fase 3: Containment

### Short-term Containment

```markdown
□ Aislar sistema(s) afectado(s)
  - Network isolation (EDR)
  - VLAN de cuarentena
  - Desconexion fisica
□ Bloquear IOCs en perimetro
□ Deshabilitar cuentas comprometidas
□ Preservar evidencia
```

### Long-term Containment

```markdown
□ Parchear vulnerabilidades
□ Cambiar credenciales
□ Fortalecer controles
□ Mantener monitoreo aumentado
```

## Fase 4: Eradication

```markdown
□ Remover malware
□ Eliminar persistence
□ Reimagear sistemas (si necesario)
□ Verificar limpieza
□ Actualizar firmas AV/EDR
□ Bloquear permanentemente IOCs
```

## Fase 5: Recovery

```markdown
□ Restaurar desde backup limpio
□ Verificar integridad de datos
□ Reconectar sistemas gradualmente
□ Verificar funcionamiento
□ Monitorear por reinfeccion
□ Confirmar con usuario/negocio
```

## Fase 6: Post-Incident

```markdown
□ Documentar timeline completo
□ Crear reporte final
□ Conducir lessons learned
□ Actualizar playbooks
□ Implementar mejoras
□ Compartir IOCs
□ Entrenar en gaps identificados
```

## Evidencia a Preservar

```markdown
SIEMPRE preservar ANTES de remediar:

□ Memory dump
□ Disk image (si posible)
□ Event logs
□ Network captures
□ Malware samples
□ Email headers
□ Screenshots
```

## Comandos de Preservacion

### Windows

```powershell
# Procesos
Get-Process | Export-Csv processes.csv

# Conexiones
Get-NetTCPConnection | Export-Csv connections.csv

# Services
Get-Service | Export-Csv services.csv

# Scheduled Tasks
Get-ScheduledTask | Export-Csv tasks.csv

# Event Logs
wevtutil epl Security security.evtx
```

### Linux

```bash
# Procesos
ps auxf > processes.txt

# Conexiones
ss -tulnp > connections.txt
netstat -tulnp >> connections.txt

# Services
systemctl list-units > services.txt

# Logs
tar -czvf logs.tar.gz /var/log/
```

## Escalation Matrix

| Condicion | Escalar a |
|-----------|-----------|
| VIP afectado | SOC Manager + CISO |
| Data breach | Legal + CISO |
| Ransomware | IR Team + Exec |
| Multiple systems | SOC Manager |
| Incertidumbre | Senior Analyst |

## Comunicacion

```markdown
INTERNO:
□ Notificar SOC Manager
□ Actualizar ticket/case
□ Bridge call si severity alta
□ Status updates cada hora

EXTERNO (si aplica):
□ Notificar reguladores
□ Notificar clientes
□ Comunicado de prensa
```

## Metricas a Capturar

```markdown
□ Time to Detect (TTD)
□ Time to Contain (TTC)
□ Time to Eradicate (TTE)
□ Time to Recover (TTR)
□ Total incident duration
□ Systems affected
□ Data at risk
```

## Documentacion Template

```markdown
# Incident Report: INC-YYYY-XXX

## Summary
- Date/Time:
- Type:
- Severity:
- Status:

## Timeline
| Time | Event |
|------|-------|
| | |

## Affected Systems
-

## Root Cause
-

## Actions Taken
-

## IOCs
-

## Recommendations
-
```
