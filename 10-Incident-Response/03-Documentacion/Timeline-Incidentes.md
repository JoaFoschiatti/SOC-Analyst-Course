---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 12
status: not-started
difficulty: intermediate
tags:
  - concepto
  - timeline
  - forense
  - incident-response
---

# Timeline de Incidentes

## Resumen

> [!abstract] En una frase
> Un timeline de incidente es una reconstruccion cronologica de todos los eventos relevantes que permite entender la secuencia del ataque y sus impactos.

---

## Por Que Crear Timeline

```
Investigacion:
- Entender secuencia de eventos
- Identificar causa raiz
- Determinar alcance
- Encontrar gaps en la investigacion

Legal/Forense:
- Evidencia para litigio
- Cumplimiento regulatorio
- Reconstruccion verificable

Mejora:
- Identificar donde fallaron controles
- Medir tiempos de respuesta
- Input para lessons learned
```

---

## Elementos del Timeline

```
Cada entrada debe incluir:

┌─────────────────────────────────────────────────────────────┐
│ TIMESTAMP     │ Fecha y hora exacta (UTC preferido)         │
├───────────────┼─────────────────────────────────────────────┤
│ FUENTE        │ De donde viene la informacion               │
│               │ (log, alerta, usuario, analista)            │
├───────────────┼─────────────────────────────────────────────┤
│ SISTEMA       │ Que sistema/host esta involucrado           │
├───────────────┼─────────────────────────────────────────────┤
│ ACTOR         │ Quien realizo la accion                     │
│               │ (atacante, usuario, sistema, analista)      │
├───────────────┼─────────────────────────────────────────────┤
│ ACCION        │ Que ocurrio                                 │
├───────────────┼─────────────────────────────────────────────┤
│ DETALLES      │ Informacion adicional relevante             │
├───────────────┼─────────────────────────────────────────────┤
│ EVIDENCIA     │ Referencia a evidencia que lo soporta       │
└───────────────┴─────────────────────────────────────────────┘
```

---

## Formato de Timeline

### Tabla Simple

```
| Timestamp (UTC) | Fuente | Sistema | Actor | Evento | Detalles |
|-----------------|--------|---------|-------|--------|----------|
| 2024-01-15 09:14:23 | Email Log | Exchange | External | Email recibido | From: attacker@evil.com |
| 2024-01-15 09:17:45 | Proxy | WS-JOHN | jsmith | Click URL | http://evil.com/doc |
| 2024-01-15 09:18:01 | EDR | WS-JOHN | jsmith | File download | doc.exe SHA:abc123 |
| 2024-01-15 09:18:15 | Sysmon | WS-JOHN | doc.exe | Process created | Spawned cmd.exe |
| 2024-01-15 09:19:30 | Sysmon | WS-JOHN | cmd.exe | PowerShell executed | -enc Base64... |
| 2024-01-15 09:20:00 | Firewall | WS-JOHN | - | C2 connection | 45.33.32.156:443 |
```

### Timeline Visual

```
09:14:23 ─┬─ Email recibido (phishing)
          │
09:17:45 ─┼─ Usuario clickea link
          │
09:18:01 ─┼─ Descarga doc.exe
          │
09:18:15 ─┼─ doc.exe ejecuta cmd.exe
          │
09:19:30 ─┼─ PowerShell encoded command
          │
09:20:00 ─┼─ Conexion C2 establecida
          │
09:25:00 ─┼─ Reconnaissance commands
          │
09:35:00 ─┼─ Credential dump (LSASS)
          │
09:45:00 ─┼─ Lateral movement a SRV-DC01
          │
10:15:00 ─┼─ Data exfiltration begins
          │
10:45:00 ─┼─ SIEM alert triggered ← DETECCION
          │
10:50:00 ─┼─ SOC analyst assigned
          │
11:05:00 ─┼─ Endpoint isolated ← CONTENCION
          │
          ▼
```

---

## Fuentes de Datos para Timeline

### Windows

```
Security Log:
- 4624: Logon
- 4625: Failed logon
- 4688: Process creation
- 4720: Account created

Sysmon:
- Event 1: Process creation
- Event 3: Network connection
- Event 10: Process access
- Event 11: File creation

PowerShell:
- 4104: Script block logging
- 4103: Module logging

Application/System logs
```

### Linux

```
- /var/log/auth.log (authentication)
- /var/log/syslog (general)
- /var/log/secure (auth on RHEL)
- ~/.bash_history (commands)
- /var/log/apache2/access.log
- auditd logs
```

### Network

```
- Firewall logs
- Proxy logs
- DNS query logs
- NetFlow/IPFIX
- IDS/IPS alerts
- PCAP captures
```

### Aplicaciones

```
- Email gateway logs
- Web application logs
- Database audit logs
- Cloud service logs (O365, AWS CloudTrail)
- EDR telemetry
- SIEM events
```

---

## Proceso de Construccion

### 1. Recolectar Logs

```
□ Identificar sistemas involucrados
□ Recolectar logs de cada fuente
□ Verificar cobertura temporal
□ Identificar gaps en logs
```

### 2. Normalizar Timestamps

```
⚠️ CRITICO: Todos los timestamps al mismo timezone

- Convertir todo a UTC
- Verificar sincronizacion NTP
- Documentar offsets si hay

Ejemplo problema:
Server: 2024-01-15 09:00:00 (UTC)
Workstation: 2024-01-15 04:00:00 (EST)
→ Ambos son el mismo momento, pero confunde
```

### 3. Correlacionar Eventos

```
Buscar relaciones:
- Mismo timestamp
- Mismo usuario
- Mismo sistema
- Causa-efecto

Ejemplo:
Email recibido → Click → Download → Execute
(correlacion por usuario y tiempo)
```

### 4. Llenar Gaps

```
Si hay gaps:
- Buscar fuentes adicionales
- Interpolar basado en evidencia
- Marcar como "aproximado" si no es exacto
- Documentar que no hay logs
```

### 5. Validar

```
□ Timeline es logicamente coherente?
□ Tiempos son posibles? (no viajes en el tiempo)
□ Hay evidencia para cada entrada?
□ Gaps explicados o documentados?
```

---

## Herramientas

### Manuales

```
- Excel/Google Sheets
- Timeline templates
- Whiteboard/diagrams
```

### Automatizadas

```
Log2Timeline/Plaso:
- Extrae timeline de multiple fuentes
- Output en formato analizable

Timesketch:
- Visualizacion web
- Colaborativo
- Annotations

SIEM Timeline views:
- Splunk timeline visualization
- Elastic timeline
```

### Ejemplo Plaso

```bash
# Crear supertimeline desde imagen
log2timeline.py timeline.plaso disk_image.E01

# Filtrar y exportar
psort.py -o l2tcsv timeline.plaso \
  "date > '2024-01-15 00:00:00'" > filtered.csv
```

---

## Tipos de Timelines

### Micro Timeline

```
Enfoque: Evento especifico
Duracion: Minutos a horas
Detalle: Muy alto

Ejemplo: Ejecucion de malware
- Cada proceso creado
- Cada conexion de red
- Cada archivo modificado
```

### Macro Timeline

```
Enfoque: Incidente completo
Duracion: Dias a semanas
Detalle: Alto nivel

Ejemplo: APT campaign
- Compromise inicial
- Persistence
- Reconnaissance
- Lateral movement
- Data staging
- Exfiltration
- Detection
```

### Response Timeline

```
Enfoque: Acciones del equipo
Duracion: Horas a dias
Detalle: Acciones tomadas

- Alerta recibida
- Analista asignado
- Investigation started
- Containment actions
- Eradication
- Recovery
- Closure
```

---

## Metricas del Timeline

```
Dwell Time:
- Tiempo desde compromise hasta deteccion
- Industria promedio: ~200 dias
- Objetivo: Reducir

Time to Detect (TTD):
- Primera actividad maliciosa → Deteccion

Time to Contain (TTC):
- Deteccion → Contencion completada

Time to Eradicate (TTE):
- Contencion → Erradicacion completada

Total Incident Duration:
- Compromise → Cierre de incidente
```

---

## Template de Timeline

```markdown
# Timeline: Incidente INC-2024-0042

## Resumen
- Primera actividad maliciosa: 2024-01-15 09:14 UTC
- Deteccion: 2024-01-15 10:45 UTC
- Contencion: 2024-01-15 11:05 UTC
- Dwell time: 91 minutos

## Timeline Detallado

### Fase: Initial Compromise
| Timestamp | Fuente | Sistema | Evento |
|-----------|--------|---------|--------|
| 09:14:23 | Email | Exchange | Phishing recibido |
| 09:17:45 | Proxy | WS-JOHN | Click malicious URL |
| 09:18:15 | EDR | WS-JOHN | Malware executed |

### Fase: Establish Foothold
| Timestamp | Fuente | Sistema | Evento |
|-----------|--------|---------|--------|
| 09:19:30 | Sysmon | WS-JOHN | C2 callback |
| 09:22:00 | Sysmon | WS-JOHN | Persistence created |

### Fase: Lateral Movement
...

### Fase: Detection & Response
| Timestamp | Fuente | Sistema | Evento |
|-----------|--------|---------|--------|
| 10:45:00 | SIEM | - | Alert triggered |
| 10:50:00 | Analyst | - | Investigation started |
| 11:05:00 | EDR | WS-JOHN | Endpoint isolated |

## Gaps Identificados
- No hay logs de proxy entre 09:18-09:19 (1 min gap)
- PowerShell logging no habilitado en SRV-DC01
```

---

## Preguntas de Repaso

1. **Por que es critico normalizar timestamps a un timezone?**
2. **Que es el dwell time y por que es importante?**
3. **Que fuentes de logs usarias para un timeline de Windows?**
