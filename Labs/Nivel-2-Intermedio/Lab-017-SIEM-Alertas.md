---
created: 2025-01-01
type: lab
level: 2
lab-number: 17
estimated-time: 60min
status: not-started
tags:
  - lab
  - siem
  - splunk
  - alertas
---

# Lab 017: Creacion de Alertas en SIEM

## Objetivo

Crear alertas de seguridad efectivas en Splunk para detectar amenazas automaticamente.

---

## Prerequisitos

- Acceso a Splunk (free/trial)
- Datos de logs ingested
- Conocimiento basico de SPL

---

## Parte 1: Anatomia de una Alerta

### Componentes

```
1. Search Query: Que buscar
2. Trigger Condition: Cuando alertar
3. Throttling: Evitar spam de alertas
4. Actions: Que hacer cuando se dispara
5. Priority/Severity: Importancia
```

### Tipos de alertas

```
- Scheduled: Se ejecuta en intervalos
- Real-time: Monitoreo continuo
- Rolling Window: Periodo deslizante
```

---

## Parte 2: Alerta de Brute Force

### Ejercicio 2.1: Query base

```spl
index=security EventCode=4625
| stats count by Account_Name, Source_Network_Address
| where count > 10
```

### Ejercicio 2.2: Crear alerta

```
1. Ejecutar query
2. Save As → Alert
3. Configurar:
   - Title: "Brute Force Detected"
   - Permissions: Private/Shared
   - Alert Type: Scheduled
   - Schedule: Every 15 minutes
   - Trigger: If number of results > 0
   - Throttle: 1 hour per Account_Name
```

### Ejercicio 2.3: Query mejorada

```spl
index=security EventCode=4625 earliest=-15m
| stats count as failed_attempts,
        dc(Account_Name) as accounts_targeted,
        values(Account_Name) as accounts
        by Source_Network_Address
| where failed_attempts > 10
| eval severity=case(
    failed_attempts > 100, "Critical",
    failed_attempts > 50, "High",
    failed_attempts > 20, "Medium",
    true(), "Low"
)
| table Source_Network_Address, failed_attempts, accounts_targeted, accounts, severity
```

### Tarea

1. Crea query de brute force
2. Configura como alerta scheduled
3. Prueba con datos historicos

---

## Parte 3: Alerta de Logon Sospechoso

### Ejercicio 3.1: Logon fuera de horario

```spl
index=security EventCode=4624 Logon_Type=2
| eval hour=strftime(_time,"%H")
| where hour < 6 OR hour > 22
| table _time, Account_Name, Source_Network_Address, host
```

### Ejercicio 3.2: Logon desde nueva ubicacion

```spl
index=security EventCode=4624 Logon_Type=10 earliest=-1h
| stats count by Account_Name, Source_Network_Address
| lookup known_locations.csv Account_Name OUTPUT normal_ips
| where NOT match(Source_Network_Address, normal_ips)
```

### Ejercicio 3.3: Primer logon de cuenta

```spl
index=security EventCode=4624 earliest=-7d
| stats earliest(_time) as first_seen by Account_Name
| where first_seen > relative_time(now(), "-1h")
| eval first_seen=strftime(first_seen, "%Y-%m-%d %H:%M:%S")
| table Account_Name, first_seen
```

### Tarea

1. Crea alerta para logons fuera de horario
2. Define que es "horario normal" para tu org
3. Considera timezone

---

## Parte 4: Alerta de Malware/Execution

### Ejercicio 4.1: PowerShell sospechoso

```spl
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)(-enc|-nop|-w\s*h|hidden|bypass|downloadstring|iex)"
| table _time, host, User, ParentImage, CommandLine
```

### Ejercicio 4.2: Proceso desde ubicacion inusual

```spl
index=sysmon EventCode=1
| where match(Image, "(?i)(\\\\temp\\\\|\\\\appdata\\\\|\\\\users\\\\[^\\\\]+\\\\downloads)")
| where NOT match(Image, "(?i)(chrome|firefox|update)")
| table _time, host, User, Image, CommandLine
```

### Ejercicio 4.3: Parent-child anomalo

```spl
index=sysmon EventCode=1
| eval suspicious=case(
    match(ParentImage, "(?i)\\\\(excel|word|powerpoint|outlook)\\.exe") AND match(Image, "(?i)(cmd|powershell|wscript|cscript)\\.exe"), 1,
    match(ParentImage, "(?i)\\\\services\\.exe") AND NOT match(Image, "(?i)\\\\svchost\\.exe"), 1,
    true(), 0
)
| where suspicious=1
| table _time, host, User, ParentImage, Image, CommandLine
```

### Tarea

1. Implementa alerta de PowerShell encoded
2. Crea alerta de Office spawning cmd
3. Prueba con comandos de ejemplo

---

## Parte 5: Alerta de Exfiltracion

### Ejercicio 5.1: Volumen de datos anomalo

```spl
index=firewall action=allowed direction=outbound
| timechart span=1h sum(bytes_out) as total_bytes by src_ip
| eventstats avg(total_bytes) as avg_bytes, stdev(total_bytes) as stdev_bytes by src_ip
| where total_bytes > (avg_bytes + (3 * stdev_bytes))
| table _time, src_ip, total_bytes, avg_bytes
```

### Ejercicio 5.2: Conexiones a cloud storage

```spl
index=proxy
| where match(url, "(?i)(dropbox|drive\\.google|onedrive|wetransfer|mega\\.nz)")
| stats count, sum(bytes) as total_bytes by src_ip, url
| where total_bytes > 100000000
```

### Tarea

1. Define threshold de datos normal
2. Crea alerta de exfiltracion
3. Considera falsos positivos (backups legitimos)

---

## Parte 6: Alerta de Persistence

### Ejercicio 6.1: Nuevo servicio instalado

```spl
index=security EventCode=7045
| table _time, host, Service_Name, Service_File_Name, Service_Type, Service_Start_Type, Service_Account
| where Service_Start_Type="auto start"
```

### Ejercicio 6.2: Scheduled task creada

```spl
index=security EventCode=4698
| table _time, host, SubjectUserName, TaskName, TaskContent
```

### Ejercicio 6.3: Registry Run key modificada

```spl
index=sysmon EventCode=13
| where match(TargetObject, "(?i)(currentversion\\\\run|currentversion\\\\runonce)")
| table _time, host, User, TargetObject, Details
```

### Tarea

1. Crea alerta de servicios nuevos
2. Filtra servicios legitimos conocidos
3. Agrega contexto (quien creo, desde donde)

---

## Parte 7: Tuning de Alertas

### Ejercicio 7.1: Reducir falsos positivos

```spl
# Agregar exclusiones
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)-enc"
| search NOT [| inputlookup whitelist_commands.csv | fields CommandLine]
| search NOT User IN ("SYSTEM", "NT AUTHORITY\\SYSTEM")
| table _time, host, User, CommandLine
```

### Ejercicio 7.2: Agregar contexto

```spl
index=security EventCode=4625
| stats count, values(Account_Name) as accounts by Source_Network_Address
| where count > 10
| lookup geoip_lookup.csv Source_Network_Address OUTPUT country, city
| lookup asset_inventory.csv Source_Network_Address OUTPUT asset_type, owner
| table Source_Network_Address, count, accounts, country, city, asset_type, owner
```

### Ejercicio 7.3: Correlacion

```spl
# Brute force seguido de exito
index=security (EventCode=4625 OR EventCode=4624)
| transaction Source_Network_Address maxspan=30m
| where eventcount > 10 AND match(_raw, "4624.*Logon_Type=10")
| table _time, Source_Network_Address, Account_Name
```

### Tarea

1. Agrega whitelist a una alerta
2. Enriquece con datos de lookup
3. Documenta exclusiones

---

## Parte 8: Documentar Alertas

### Template

```markdown
# Alert: [Nombre]

## Overview
- **ID**: ALERT-001
- **Severity**: High
- **Category**: Credential Access

## Description
[Que detecta esta alerta]

## MITRE ATT&CK
- **Tactic**: T1110 - Brute Force
- **Sub-technique**: T1110.001 - Password Guessing

## Detection Logic
```spl
[query]
```

## Threshold
- Count > 10 in 15 minutes

## False Positives
- IT password testing
- Automated scans

## Response Actions
1. Verify if legitimate
2. Check for successful logon after
3. Block source IP if malicious

## References
- [Links a documentacion]
```

---

## Ejercicio Final: Crear Suite de Alertas

### Requerimiento

Crea las siguientes alertas:

```
1. Brute Force SSH/RDP (>20 fails/15min)
2. Successful logon after failures
3. PowerShell encoded command
4. New service with suspicious path
5. Large data transfer (>1GB outbound)
```

### Entregables

Para cada alerta:
1. Query SPL funcional
2. Configuracion de schedule
3. Threshold justificado
4. Lista de exclusiones
5. Runbook de respuesta

---

## Verificacion

Responde:
1. Que es throttling en alertas?
2. Como reduces falsos positivos?
3. Que informacion debe incluir una alerta?
4. Como pruebas una alerta antes de activarla?
