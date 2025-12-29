---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 14
status: not-started
difficulty: intermediate
tags:
  - concepto
  - logs
  - correlacion
  - analisis
  - siem
---

# Correlacion de Eventos

## Resumen

> [!abstract] En una frase
> La correlacion de eventos es la tecnica de relacionar multiples logs de diferentes fuentes para detectar patrones de ataque, reducir falsos positivos y entender el alcance completo de un incidente.

---

## Por Que Correlacionar

```
Un solo evento rara vez cuenta la historia completa.

Ejemplo - Ataque de phishing exitoso:
1. Email log: Usuario recibio email con link malicioso
2. Proxy log: Usuario visito dominio malicioso
3. Endpoint: Descarga de ejecutable
4. Sysmon: Proceso sospechoso ejecutado
5. Firewall: Conexion saliente a C2
6. AD log: Mismo usuario con login anomalo

Cada log individual = posible falso positivo
Todos correlacionados = incidente confirmado
```

---

## Tipos de Correlacion

### Temporal

```
Eventos que ocurren en un rango de tiempo:

"Si evento A ocurre, seguido de evento B en menos de 5 minutos"

Ejemplo:
- 10:30:00 - Failed login (Event 4625)
- 10:30:05 - Failed login (Event 4625)
- 10:30:10 - Successful login (Event 4624)
= Posible brute force exitoso
```

### Por Entidad

```
Eventos relacionados con la misma entidad:

Entidades comunes:
- Usuario (username)
- IP (source/dest)
- Host (hostname)
- Proceso (process name/PID)
- Archivo (filename/hash)

Ejemplo:
Todos los eventos donde src_ip = 192.168.1.100
en los ultimos 30 minutos
```

### Por Patron de Ataque

```
Secuencia de eventos que indica tecnica especifica:

Pass-the-Hash:
1. Event 4624 Logon Type 9 (NewCredentials)
2. Logon desde workstation a workstation
3. Usuario admin/privilegiado

Lateral Movement:
1. RDP/SMB connection a nuevo host
2. Proceso sospechoso en host destino
3. Nuevas conexiones desde ese host
```

### Cross-Source

```
Relacionar logs de diferentes fuentes:

Network + Endpoint:
- Firewall: Conexion a IP maliciosa
- Sysmon: Que proceso inicio la conexion?

Email + Proxy + Endpoint:
- Email: Phishing recibido
- Proxy: Click en link malicioso
- Endpoint: Malware ejecutado
```

---

## Elementos para Correlacionar

### Identificadores Comunes

```
Campo          Ejemplo              Usado para
─────────────────────────────────────────────────
Username       CORP\jsmith          Actividad de usuario
Source IP      192.168.1.100        Origen de conexion
Dest IP        10.0.0.50            Objetivo de ataque
Hostname       WS-JSMITH            Endpoint afectado
Process ID     1234                 Ejecucion especifica
Session ID     0x3E7                Sesion de login
Hash           SHA256:abc123...     Identificar malware
Timestamp      2025-01-15 10:30:45  Linea temporal
```

### Normalizacion de Campos

```
Diferentes fuentes usan diferentes nombres:

Windows:  SubjectUserName, TargetUserName
Linux:    user, uid
Firewall: src_user
SIEM:     user (normalizado)

Mapeo necesario:
src_ip = SourceAddress = clientip = source.ip
```

---

## Reglas de Correlacion

### Estructura Basica

```
WHEN:
  - Evento A ocurre
  - Seguido de Evento B en X tiempo
  - Con campo comun (IP, usuario, etc)
THEN:
  - Generar alerta
  - Asignar severidad
  - Ejecutar accion
```

### Ejemplo: Brute Force

```
RULE: Brute Force Detection
─────────────────────────────
WHEN:
  count(Event 4625) > 5
  within 5 minutes
  grouped by TargetUserName

THEN:
  alert severity=medium
  title="Possible Brute Force on {TargetUserName}"
```

### Ejemplo: Lateral Movement

```
RULE: Lateral Movement Detection
─────────────────────────────────
WHEN:
  Event 4624 (Logon Type 10 OR Type 3)
  AND source is Workstation (not Server)
  AND dest is Workstation (not Server)
  AND user is Admin

THEN:
  alert severity=high
  title="Admin Lateral Movement: {src_host} -> {dst_host}"
```

### Ejemplo: Phishing Kill Chain

```
RULE: Successful Phishing
─────────────────────────────
WHEN:
  (proxy_log: category=phishing OR url matches known_bad)
  AND (endpoint_log: file_created OR process_created)
  within 10 minutes
  same user

THEN:
  alert severity=critical
  title="Phishing Click with Payload Execution"
```

---

## Correlacion Manual

### Proceso

```
1. Identificar evento inicial (trigger)
2. Extraer pivotes (IP, user, host, time)
3. Buscar eventos relacionados
4. Expandir timeline
5. Construir narrativa
```

### Ejemplo Practico

```bash
# 1. Alerta inicial: C2 detectado
# Evento: Conexion a IP 45.33.32.156 (conocida maliciosa)
# Host: WS-JSMITH
# Time: 2025-01-15 10:30:00

# 2. Buscar que proceso inicio conexion (Sysmon)
grep "45.33.32.156" sysmon.log
# Resultado: beacon.exe PID 1234

# 3. Buscar como llego beacon.exe (Sysmon Event 1)
grep "beacon.exe" sysmon.log | grep "EventID=1"
# Resultado: Parent=excel.exe, User=jsmith

# 4. Buscar actividad de usuario (proxy)
grep "jsmith" proxy.log | grep "10:2[0-9]"
# Resultado: 10:25 - acceso a malicious-site.com

# 5. Verificar email (mail logs)
grep "jsmith" mail.log | grep "10:2[0-9]"
# Resultado: 10:22 - email de "invoice@suspicious.com"

# Timeline completa:
# 10:22 - Email phishing recibido
# 10:25 - Click en link malicioso
# 10:27 - Descarga de documento
# 10:28 - Excel ejecuta macro
# 10:28 - beacon.exe ejecutado
# 10:30 - Conexion C2 establecida
```

---

## Correlacion en SIEM

### Splunk

```spl
# Correlacion: Failed logins seguidos de exito
index=windows EventCode=4625 OR EventCode=4624
| stats
    count(eval(EventCode=4625)) as failed,
    count(eval(EventCode=4624)) as success,
    earliest(_time) as first_attempt,
    latest(_time) as last_attempt
    by TargetUserName, IpAddress
| where failed > 3 AND success > 0
| eval duration=last_attempt-first_attempt
| where duration < 300

# Correlacion: Proceso -> Network -> DNS
index=sysmon
| eval key=coalesce(ProcessGuid, ProcessId)
| stats values(EventCode) as events,
        values(Image) as process,
        values(DestinationIp) as dest_ip,
        values(QueryName) as dns_query
    by key
| where mvcount(events) > 1
```

### Elastic/KQL

```json
// Correlacion por session
GET /logs-*/_search
{
  "query": {
    "bool": {
      "must": [
        {"range": {"@timestamp": {"gte": "now-1h"}}},
        {"term": {"user.name": "jsmith"}}
      ]
    }
  },
  "aggs": {
    "by_event_type": {
      "terms": {"field": "event.code"},
      "aggs": {
        "sample": {
          "top_hits": {"size": 3}
        }
      }
    }
  }
}
```

---

## Casos de Uso Comunes

### 1. Compromiso de Credenciales

```
Correlacionar:
- Failed logins (multiples)
- Successful login (mismo usuario)
- Login desde nueva ubicacion/IP
- Acceso a recursos sensitivos
- Cambios de password

Alerta si:
- >5 failed + 1 success en <10 min
- Login desde IP no vista en 30 dias
- Acceso a shares sensibles post-login
```

### 2. Malware Execution

```
Correlacionar:
- Email con attachment
- Descarga de archivo
- Creacion de proceso hijo sospechoso
- Modificacion de persistencia
- Conexion de red saliente

Alerta si:
- Office -> cmd/powershell -> network
- Nuevo proceso -> conexion a IP externa
- Proceso -> modificacion de registry Run keys
```

### 3. Data Exfiltration

```
Correlacionar:
- Acceso a archivos sensitivos
- Copia masiva de archivos
- Trafico saliente inusual
- Conexion a cloud storage
- USB mounted

Alerta si:
- >100 archivos accedidos en <1 hora
- Upload >50MB a dominio nuevo
- Acceso fuera de horario + transfer
```

### 4. Insider Threat

```
Correlacionar:
- Horario de actividad anomalo
- Acceso a recursos fuera de rol
- Busquedas de keywords sensibles
- Cambios en permisos propios
- Actividad en sistemas no usuales

Alerta si:
- Actividad 2AM-5AM (no usual)
- Acceso a dept diferente
- Elevacion de privilegios
```

---

## Mejores Practicas

### Reducir Falsos Positivos

```
1. Baseline de comportamiento normal
   - Que es normal para este usuario/sistema?

2. Whitelist conocido
   - Excluir actividad legitima documentada

3. Multiples condiciones
   - No alertar en un solo evento
   - Requerir correlacion

4. Scoring
   - Asignar puntos por indicador
   - Alertar cuando score > threshold
```

### Mantener Contexto

```
1. Enriquecer eventos
   - GeoIP
   - Asset inventory
   - User department
   - Threat intel

2. Preservar relaciones
   - Parent-child processes
   - Network flows
   - Session continuity

3. Documentar decisiones
   - Por que esta regla?
   - Que debe hacer el analista?
```

---

## Herramientas de Correlacion

```
SIEM:
- Splunk (correlation searches)
- Elastic SIEM (detection rules)
- QRadar (offense rules)
- Wazuh (rules)

Standalone:
- Sigma (reglas universales)
- YARA (pattern matching)
- Suricata (IDS rules)

Manual:
- grep + awk + timeline
- Excel/Sheets pivot tables
- Python scripts
```

---

## Preguntas de Repaso

1. **Que tipos de correlacion existen y cuando usar cada uno?**
2. **Como construyes una regla para detectar brute force exitoso?**
3. **Que campos son esenciales para correlacionar eventos cross-source?**

