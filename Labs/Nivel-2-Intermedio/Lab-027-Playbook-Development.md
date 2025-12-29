---
created: 2025-01-01
type: lab
level: 2
lab-number: 27
estimated-time: 60min
status: not-started
tags:
  - lab
  - playbook
  - incident-response
  - proceso
---

# Lab 027: Desarrollo de Playbooks

## Objetivo

Aprender a crear playbooks de respuesta a incidentes estructurados y efectivos.

---

## Prerequisitos

- Conocimiento de procesos IR
- Acceso a herramientas del SOC
- Escenarios de incidentes

---

## Parte 1: Estructura de Playbook

### Componentes esenciales

```markdown
1. METADATA
   - Nombre, ID, version
   - Autor, fecha
   - Severity, categoria

2. SCOPE
   - Que cubre este playbook
   - Cuando usarlo
   - Cuando NO usarlo

3. TRIGGERS
   - Que alertas activan este playbook
   - Condiciones de inicio

4. STEPS
   - Pasos de investigacion
   - Pasos de contencion
   - Pasos de erradicacion
   - Pasos de recuperacion

5. ESCALATION
   - Cuando escalar
   - A quien escalar

6. DOCUMENTATION
   - Que documentar
   - Donde documentar

7. REFERENCES
   - Links utiles
   - Contactos
```

---

## Parte 2: Playbook Template

### Ejercicio 2.1: Template base

```markdown
# Playbook: [NOMBRE]

## Metadata
| Campo | Valor |
|-------|-------|
| ID | PB-XXX |
| Version | 1.0 |
| Autor | [nombre] |
| Fecha | YYYY-MM-DD |
| Categoria | [categoria] |
| Severity | Low/Medium/High/Critical |

## Objetivo
[Que incidente responde este playbook]

## Scope
### In Scope
- [Que cubre]

### Out of Scope
- [Que NO cubre]

## Triggers
| Alerta/Condicion | Fuente |
|------------------|--------|
| [alerta1] | [SIEM/EDR/etc] |

## Prerequisites
- [ ] Acceso a [herramienta]
- [ ] Permisos de [nivel]

---

## Workflow

### Fase 1: Triage (X min)
#### Step 1.1: [Nombre del paso]
**Objetivo**: [que lograr]

**Acciones**:
1. [accion1]
2. [accion2]

**Herramientas**: [lista]

**Output esperado**: [que debes obtener]

#### Decision Point
```
IF [condicion]:
    → Continuar a Fase 2
ELSE:
    → Cerrar como falso positivo
```

### Fase 2: Investigation (X min)
...

### Fase 3: Containment (X min)
...

### Fase 4: Eradication (X min)
...

### Fase 5: Recovery (X min)
...

---

## Escalation Matrix
| Condicion | Escalar a | Metodo |
|-----------|-----------|--------|
| [condicion] | [rol/persona] | [telefono/email/slack] |

## Documentation Requirements
- [ ] Timeline de eventos
- [ ] IOCs identificados
- [ ] Acciones tomadas
- [ ] Evidencia preservada

## References
- [Links]

## Appendix
### A. Queries Utiles
```spl
[query]
```

### B. Contactos
| Rol | Nombre | Contacto |
|-----|--------|----------|
| SOC Manager | [nombre] | [contacto] |
```

---

## Parte 3: Playbook - Brute Force

### Ejercicio 3.1: Crear playbook completo

```markdown
# Playbook: Brute Force Attack Response

## Metadata
| Campo | Valor |
|-------|-------|
| ID | PB-001 |
| Version | 1.0 |
| Autor | SOC Team |
| Categoria | Credential Access |
| Severity | Medium-High |

## Triggers
| Alerta | Threshold | Fuente |
|--------|-----------|--------|
| Multiple Failed Logins | >10 in 5min | SIEM |
| Account Lockout | Any | AD |
| Brute Force Detected | Any | EDR |

---

## Workflow

### Fase 1: Triage (5 min)

#### Step 1.1: Validar alerta
**Objetivo**: Confirmar que no es falso positivo

**Acciones**:
1. Abrir alerta en SIEM
2. Verificar source IP
3. Verificar target account
4. Revisar si hay cuenta bloqueada

**Query**:
```spl
index=security EventCode=4625 src_ip=[IP]
| stats count by Account_Name
| sort -count
```

#### Step 1.2: Contexto del usuario
**Acciones**:
1. Verificar si usuario es VIP
2. Verificar horario normal del usuario
3. Check si usuario esta de vacaciones

#### Decision Point
```
IF source IP es interno AND usuario legitimo:
    → Probable password olvidado → Contactar usuario
IF source IP es externo OR multiples cuentas:
    → Continuar investigacion
```

### Fase 2: Investigation (15 min)

#### Step 2.1: Analizar source IP
**Acciones**:
1. GeoIP lookup
2. Reputation check (VT, AbuseIPDB)
3. Historico de la IP en logs

**Query**:
```spl
index=* src_ip=[IP] earliest=-7d
| stats count by sourcetype
```

#### Step 2.2: Verificar exito
**Objetivo**: Determinar si atacante logro acceso

**Query**:
```spl
index=security (EventCode=4624 OR EventCode=4625) src_ip=[IP]
| table _time, EventCode, Account_Name, Logon_Type
| sort _time
```

#### Step 2.3: Scope assessment
**Acciones**:
1. Cuantas cuentas fueron atacadas?
2. Hay otras IPs atacando?
3. Hay exito desde la IP?

### Fase 3: Containment (10 min)

#### Step 3.1: Bloquear IP (si externo)
**Acciones**:
1. Agregar IP a blocklist de firewall
2. Verificar bloqueo

**Comando**:
```
# Palo Alto CLI
set address [IP] ip-netmask [IP]/32
set security policy from untrust to trust source [IP] action deny
```

#### Step 3.2: Account actions
**Si hubo acceso exitoso**:
1. Disable account temporalmente
2. Force password reset
3. Revoke active sessions

**Comando AD**:
```powershell
Disable-ADAccount -Identity [username]
```

### Fase 4: Eradication

#### Step 4.1: Verificar no hay persistencia
**Si hubo acceso exitoso, verificar**:
- Scheduled tasks nuevas
- Services nuevos
- Registry Run keys
- Mailbox rules (si es email)

### Fase 5: Recovery

#### Step 5.1: Restaurar acceso
**Acciones**:
1. Reset password
2. Enable account
3. Comunicar a usuario
4. Monitorear actividad

---

## Escalation
| Condicion | Escalar a |
|-----------|-----------|
| VIP account targeted | SOC Manager |
| Successful compromise | IR Lead |
| >100 accounts targeted | CISO |
| Nation-state indicators | Threat Intel |

## Documentation
```markdown
# Incident: Brute Force [fecha]

## Summary
- Source IP: [IP]
- Target accounts: [lista]
- Successful access: Yes/No
- Actions taken: [lista]

## IOCs
- IP: [IP]

## Timeline
| Time | Event |
|------|-------|
| [time] | First failed login |
| [time] | Alert triggered |
| [time] | Investigation started |
| [time] | IP blocked |
```

## Appendix

### A. Queries
```spl
# Failed logins by IP
index=security EventCode=4625
| stats count by Source_Network_Address
| where count > 10

# Timeline of activity
index=security (EventCode=4624 OR EventCode=4625) src_ip=[IP]
| timechart span=1m count by EventCode
```

### B. Related Playbooks
- PB-002: Compromised Account
- PB-010: Password Spray Attack
```

---

## Parte 4: Playbook - Malware Detected

### Ejercicio 4.1: Crear playbook de malware

```markdown
# Playbook: Malware Detection Response

## Metadata
| Campo | Valor |
|-------|-------|
| ID | PB-002 |
| Categoria | Execution |
| Severity | High |

## Triggers
| Alerta | Fuente |
|--------|--------|
| Malware detected | EDR/AV |
| Suspicious executable | SIEM |

---

## Workflow

### Fase 1: Triage (5 min)

#### Step 1.1: Obtener detalles de alerta
- Hostname
- File path
- File hash
- Detection name
- User context

#### Step 1.2: Verificar en VT
1. Buscar hash en VirusTotal
2. Anotar detection ratio
3. Identificar malware family

#### Decision Point
```
IF AV/EDR ya remedio:
    → Verificar remediacion exitosa
    → Buscar IOCs adicionales
IF malware activo:
    → Continuar a containment urgente
```

### Fase 2: Containment (10 min)

#### Step 2.1: Aislar host
**CRITICO si malware activo**:
1. Network isolation via EDR
2. O desconectar de red fisicamente

#### Step 2.2: Preserve evidence
**Antes de remediar**:
1. Capture memory (si posible)
2. Screenshot de procesos
3. Export event logs

### Fase 3: Investigation (20 min)

#### Step 3.1: Determinar entry vector
- Email con attachment?
- Drive-by download?
- USB?
- Lateral movement?

#### Step 3.2: Scope check
- Otros hosts con mismo hash?
- Conexiones de red del host?
- Archivos creados por malware?

### Fase 4: Eradication

#### Step 4.1: Remover malware
- Via EDR quarantine
- O reimage si es ransomware

#### Step 4.2: Block IOCs
- Hashes en EDR
- IPs/Domains en firewall

### Fase 5: Recovery

- Restore from backup si necesario
- Verify clean state
- Return to production
```

---

## Parte 5: Metricas de Playbook

### Ejercicio 5.1: Definir metricas

```markdown
## Playbook Metrics

### Tiempo
- Time to Triage: [target]
- Time to Contain: [target]
- Time to Eradicate: [target]
- Total Time: [target]

### Calidad
- Steps completados: X/Y
- Documentacion completa: Yes/No
- IOCs extraidos: [count]

### Outcome
- True Positive: Yes/No
- Incident prevented/contained: Yes/No
- Data loss: Yes/No
```

### Ejercicio 5.2: Review template

```markdown
## Post-Playbook Review

### Execution
- Playbook ID: [ID]
- Incident ID: [ID]
- Analyst: [name]
- Date: [date]

### Metrics
| Metric | Target | Actual |
|--------|--------|--------|
| Triage time | 10 min | [actual] |
| Contain time | 30 min | [actual] |

### Issues Found
- [ ] Step X was unclear
- [ ] Missing query for Y
- [ ] Tool Z not available

### Improvements Suggested
1. [suggestion1]
2. [suggestion2]

### Approved by: [manager]
```

---

## Ejercicio Final: Crear Playbook Custom

### Requerimiento

Crear playbook completo para: **"Suspicious Outbound Connection"**

```
Triggers:
- EDR alert: Process connecting to known C2
- SIEM: High volume outbound to single IP
- Firewall: Connection to threat intel IP

Debe incluir:
1. Triage steps
2. Network analysis
3. Process analysis
4. Containment options
5. Investigation steps
6. Eradication
7. Recovery
8. Documentation template
```

### Entregables

1. Playbook completo en markdown
2. Queries para cada fase
3. Decision points claros
4. Escalation matrix
5. Metricas definidas

---

## Verificacion

Responde:
1. Que debe tener un playbook minimo?
2. Por que son importantes los decision points?
3. Como mides efectividad de un playbook?
4. Cuando debes actualizar un playbook?

---

## Best Practices

```
1. CLARITY
   - Pasos especificos y accionables
   - Sin ambiguedad

2. TOOLING
   - Queries listas para copiar
   - Comandos exactos

3. DECISION POINTS
   - Cuando escalar
   - Cuando parar
   - Cuando cambiar curso

4. DOCUMENTATION
   - Que capturar
   - Donde guardar

5. TESTING
   - Probar playbooks regularmente
   - Actualizar basado en feedback

6. VERSION CONTROL
   - Trackear cambios
   - Aprobar actualizaciones
```
