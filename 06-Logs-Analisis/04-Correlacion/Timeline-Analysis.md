---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 15
status: not-started
difficulty: intermediate
tags:
  - concepto
  - logs
  - timeline
  - forense
  - analisis
---

# Timeline Analysis

## Resumen

> [!abstract] En una frase
> El analisis de timeline es la tecnica de ordenar cronologicamente todos los eventos relevantes de un incidente para entender la secuencia del ataque, determinar el impacto y establecer el alcance del compromiso.

---

## Por Que Timeline

```
Una timeline responde:
✓ Cuando inicio el ataque?
✓ Cual fue la secuencia de eventos?
✓ Que sistemas fueron afectados?
✓ Cuanto duro el compromiso?
✓ Que acciones tomo el atacante?
✓ Que datos fueron accedidos/exfiltrados?

Sin timeline:
- Fragmentos de informacion dispersa
- Dificil entender causa-efecto
- Facil pasar por alto eventos criticos
```

---

## Componentes de Timeline

### Estructura Basica

```
Cada entrada debe tener:

1. Timestamp (estandarizado)
   - ISO 8601: 2025-01-15T10:30:45Z
   - Timezone consistente (UTC preferido)

2. Fuente
   - De que log proviene
   - Sistema/host origen

3. Evento
   - Descripcion de lo ocurrido
   - Detalle relevante

4. Actores
   - Usuario involucrado
   - Proceso/aplicacion
   - IP origen/destino

5. Relevancia
   - Por que es importante
   - Relacion con otros eventos
```

### Formato Ejemplo

```
| Timestamp (UTC)     | Source       | Event                      | Actor          | Notes              |
|---------------------|--------------|----------------------------|----------------|--------------------|
| 2025-01-15 10:22:00 | Mail Server  | Email recibido             | jsmith         | Phishing           |
| 2025-01-15 10:25:30 | Proxy        | Click en link malicioso    | jsmith         | malware-site.com   |
| 2025-01-15 10:26:15 | Endpoint     | File download              | jsmith         | invoice.xlsm       |
| 2025-01-15 10:27:00 | Sysmon       | Excel spawns cmd.exe       | jsmith         | Macro execution    |
| 2025-01-15 10:27:05 | Sysmon       | cmd spawns powershell      | SYSTEM         | Priv escalation    |
| 2025-01-15 10:28:00 | Sysmon       | beacon.exe created         | SYSTEM         | C2 implant         |
| 2025-01-15 10:30:00 | Firewall     | Outbound to C2 IP          | WS-JSMITH      | 45.33.32.156:443   |
```

---

## Recoleccion de Datos

### Fuentes Principales

```
Endpoint:
- Windows Event Logs (Security, Sysmon, PowerShell)
- Linux logs (auth, syslog, audit)
- AV/EDR logs
- Browser history
- File system metadata (MAC times)

Network:
- Firewall logs
- Proxy logs
- DNS logs
- NetFlow/PCAP
- IDS/IPS alerts

Applications:
- Email server logs
- Database logs
- Application logs
- Cloud service logs (O365, AWS, etc)

Seguridad:
- SIEM alerts
- IDS alerts
- Threat intel matches
```

### Extraccion de Timestamps

```bash
# Windows Security Log
wevtutil qe Security /f:text | grep -E "Date:|Event ID:|Account Name:"

# Sysmon
wevtutil qe Microsoft-Windows-Sysmon/Operational /f:text

# Linux auth.log
grep -E "^[A-Z][a-z]{2}\s+[0-9]+" /var/log/auth.log

# Apache access log
awk '{print $4}' access.log | tr -d '['

# Convertir epoch a legible
date -d @1673789400
```

---

## Construccion de Timeline

### Proceso Manual

```
1. IDENTIFICAR el periodo de interes
   - Desde alerta inicial
   - Hasta contencion

2. RECOLECTAR logs relevantes
   - Endpoint afectado
   - Logs de red del segmento
   - Logs de autenticacion

3. NORMALIZAR timestamps
   - Convertir todo a UTC
   - Mismo formato

4. ORDENAR cronologicamente
   - Merge de todas las fuentes
   - Sort por timestamp

5. FILTRAR ruido
   - Eliminar eventos irrelevantes
   - Focus en eventos de seguridad

6. ANOTAR eventos clave
   - Marcar IOCs
   - Destacar tecnicas ATT&CK
```

### Script Basico de Timeline

```bash
#!/bin/bash
# timeline_builder.sh

OUTPUT="timeline.csv"
echo "timestamp,source,event,details" > $OUTPUT

# Windows Security (convertir timestamp)
grep "4624\|4625\|4648" security.log | while read line; do
    timestamp=$(echo $line | grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]+')
    echo "$timestamp,WinSecurity,Logon Event,$line" >> $OUTPUT
done

# Sysmon Event 1
grep "EventID=1" sysmon.log | while read line; do
    timestamp=$(echo $line | grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]+')
    process=$(echo $line | grep -oP 'Image: \K[^,]+')
    echo "$timestamp,Sysmon,Process Create,$process" >> $OUTPUT
done

# Proxy logs (epoch to ISO)
while read line; do
    epoch=$(echo $line | awk '{print $1}')
    iso=$(date -d @$epoch -u +%Y-%m-%dT%H:%M:%SZ)
    url=$(echo $line | awk '{print $7}')
    echo "$iso,Proxy,Web Request,$url" >> $OUTPUT
done < proxy.log

# Ordenar
sort -t',' -k1 $OUTPUT > timeline_sorted.csv
```

---

## Herramientas de Timeline

### log2timeline/Plaso

```bash
# Herramienta forense para crear super-timelines

# Crear timeline de imagen de disco
log2timeline.py timeline.plaso disk_image.E01

# Filtrar y exportar
psort.py -o l2tcsv timeline.plaso -w timeline.csv

# Filtrar por fecha
psort.py timeline.plaso "date > '2025-01-15' AND date < '2025-01-16'"
```

### SIEM Timeline View

```
Splunk:
index=* host=WS-JSMITH earliest="2025-01-15T10:00:00" latest="2025-01-15T12:00:00"
| table _time, sourcetype, EventCode, Message
| sort _time

Elastic:
GET /logs-*/_search
{
  "query": {
    "bool": {
      "must": [
        {"term": {"host.name": "WS-JSMITH"}},
        {"range": {"@timestamp": {"gte": "2025-01-15T10:00:00Z", "lte": "2025-01-15T12:00:00Z"}}}
      ]
    }
  },
  "sort": [{"@timestamp": "asc"}]
}
```

### Excel/Sheets

```
Para timelines manuales:
1. Columnas: Timestamp, Source, Event, User, IP, Notes
2. Formato de timestamp: YYYY-MM-DD HH:MM:SS
3. Sort por timestamp
4. Color coding por severidad/tipo
5. Filtros por columna
```

---

## Normalizacion de Tiempo

### Problemas Comunes

```
1. Diferentes timezones
   - Servidor en UTC
   - Workstation en hora local
   - Firewall en otra zona

2. Diferentes formatos
   - Epoch: 1673789400
   - ISO: 2025-01-15T10:30:00Z
   - Custom: Jan 15 10:30:00

3. Clock skew
   - Sistemas no sincronizados
   - Segundos/minutos de diferencia

4. Precision variable
   - Algunos logs: segundos
   - Otros: milisegundos
   - Algunos: solo minutos
```

### Solucion

```bash
# Convertir todo a UTC ISO 8601

# Epoch a ISO
date -u -d @1673789400 +%Y-%m-%dT%H:%M:%SZ

# Windows timestamp a UTC
# 132544000000000000 (100-nanosecond intervals since 1601)
python3 -c "from datetime import datetime, timedelta; print(datetime(1601,1,1) + timedelta(microseconds=132544000000000000//10))"

# Syslog a ISO (asumiendo año actual)
date -u -d "Jan 15 10:30:00" +%Y-%m-%dT%H:%M:%SZ

# Apache timestamp
date -u -d "15/Jan/2025:10:30:00 +0000" +%Y-%m-%dT%H:%M:%SZ
```

---

## Analisis de Timeline

### Identificar Patrones

```
Buscar:
1. Primer evento sospechoso (Patient Zero)
2. Velocidad de progresion
3. Intervalos entre acciones
4. Patrones de persistencia
5. Horas de actividad del atacante
```

### Ejemplo de Analisis

```
TIMELINE ANALIZADA:
─────────────────────────────────────────────────────────────

10:22:00 - Email de phishing recibido
          [INITIAL ACCESS - T1566.001]

10:25:30 - Usuario clickea link
          [USER EXECUTION - T1204.001]
          → 3.5 min desde email

10:26:15 - Documento malicioso descargado
          [INGRESS TOOL TRANSFER - T1105]

10:27:00 - Excel ejecuta macro
          [EXECUTION - T1059.005]

10:27:05 - Escalacion a SYSTEM
          [PRIVILEGE ESCALATION]
          → Solo 5 segundos (automatizado)

10:28:00 - Beacon instalado
          [PERSISTENCE - T1547.001]

10:30:00 - Primera conexion C2
          [C2 - T1071.001]
          → 8 minutos desde click a C2

10:35:00 - Reconnaissance interno
          [DISCOVERY - T1087]

11:00:00 - Lateral movement a DC
          [LATERAL MOVEMENT - T1021.002]
          → 30 min para llegar a DC

CONCLUSION:
- Ataque altamente automatizado (fases rapidas)
- Tiempo total a DC: 38 minutos
- Kill chain completo: Initial Access → C2 → Lateral Movement
```

---

## Puntos Criticos en Timeline

### Que Buscar

```
1. INITIAL ACCESS
   - Primer email/conexion maliciosa
   - Primer exploit
   - Primera ejecucion de malware

2. ESCALACION
   - Cambio de usuario a admin
   - Cambio de contexto de proceso
   - Acceso a nuevos recursos

3. LATERAL MOVEMENT
   - Conexiones a nuevos hosts
   - Autenticaciones remotas
   - Ejecucion remota

4. PERSISTENCE
   - Scheduled tasks creadas
   - Services instalados
   - Registry modifications
   - Files dropped

5. DATA ACCESS
   - Archivos abiertos/copiados
   - Database queries
   - Email access

6. EXFILTRATION
   - Large uploads
   - Conexiones a cloud storage
   - DNS tunneling
```

---

## Documentacion de Timeline

### Template de Reporte

```markdown
# Incident Timeline Report

## Executive Summary
- Date Range: 2025-01-15 10:00 - 2025-01-15 14:00 UTC
- Affected Systems: WS-JSMITH, DC01, FILESRV
- Attack Type: Phishing → Malware → Lateral Movement
- Dwell Time: 4 hours

## Key Events

| Time (UTC) | Event | MITRE ATT&CK | Impact |
|------------|-------|--------------|--------|
| 10:22:00 | Phishing email received | T1566.001 | Initial Access |
| 10:27:05 | Privilege escalation | T1068 | SYSTEM access |
| 11:00:00 | DC compromise | T1021.002 | Domain Admin |

## Detailed Timeline
[Ver timeline completa adjunta]

## IOCs Identified
- C2 IP: 45.33.32.156
- Malware hash: SHA256:abc123...
- Domain: malware-site.com

## Recommendations
1. Reset credentials for jsmith
2. Reimage WS-JSMITH
3. Block C2 indicators
4. Review DC01 for backdoors
```

---

## Mejores Practicas

```
1. TIMESTAMP PRIMERO
   - Siempre normalizar a UTC
   - Verificar NTP sync de sistemas

2. MULTIPLES FUENTES
   - No confiar en una sola fuente
   - Cross-reference eventos

3. GRANULARIDAD APROPIADA
   - Demasiado detalle = ruido
   - Muy poco = gaps criticos

4. CONTEXTO
   - Por que es relevante cada evento?
   - Como se relaciona con el ataque?

5. PRESERVAR EVIDENCIA
   - Mantener logs originales
   - Documentar fuentes

6. HERRAMIENTAS
   - Automatizar donde sea posible
   - SIEM para busquedas rapidas
   - Scripts para normalizacion
```

---

## Preguntas de Repaso

1. **Que elementos debe contener cada entrada de timeline?**
2. **Como normalizas timestamps de diferentes fuentes?**
3. **Que eventos clave buscas al analizar una timeline de incidente?**

