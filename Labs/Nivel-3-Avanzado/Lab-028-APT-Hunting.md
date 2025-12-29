---
created: 2025-01-01
type: lab
level: 3
lab-number: 28
estimated-time: 90min
status: not-started
tags:
  - lab
  - apt
  - hunting
  - avanzado
---

# Lab 028: APT Hunting

## Objetivo

Desarrollar hipotesis y tecnicas de hunting para detectar amenazas persistentes avanzadas.

---

## Prerequisitos

- Acceso a SIEM con datos historicos
- Conocimiento de MITRE ATT&CK
- Experiencia en analisis de logs

---

## Parte 1: Caracteristicas de APT

### Indicadores de APT

```
1. STEALTH
   - Uso de herramientas legitimas (LOLBins)
   - Evasion de deteccion
   - Comunicacion encriptada

2. PERSISTENCE
   - Multiples mecanismos de persistencia
   - Acceso redundante
   - Long-term presence

3. SOPHISTICATION
   - Custom malware
   - Zero-days o exploits recientes
   - Infrastructure dedicada

4. OBJECTIVES
   - Espionaje
   - IP theft
   - Long-term access

5. RESOURCES
   - Operacion 24/7
   - Multiple operadores
   - Infraestructura global
```

---

## Parte 2: Hunting Hypothesis - Living off the Land

### Ejercicio 2.1: LOLBins comunes

```spl
# PowerShell suspicious
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)(downloadstring|downloadfile|invoke-webrequest|iex|invoke-expression|net\.webclient|bitstransfer)"
| table _time, host, User, ParentImage, CommandLine

# Certutil abuse
index=sysmon EventCode=1 Image="*certutil.exe"
| regex CommandLine="(?i)(urlcache|decode|encode|-split)"
| table _time, host, User, CommandLine

# Mshta
index=sysmon EventCode=1 Image="*mshta.exe"
| table _time, host, User, ParentImage, CommandLine

# Regsvr32
index=sysmon EventCode=1 Image="*regsvr32.exe"
| regex CommandLine="(?i)(\/s|\/i:|scrobj|http)"
| table _time, host, User, CommandLine
```

### Ejercicio 2.2: WMI Persistence

```spl
# WMI Event Subscriptions (Sysmon 19,20,21)
index=sysmon (EventCode=19 OR EventCode=20 OR EventCode=21)
| table _time, host, User, EventType, Operation, Consumer, Filter

# WMI via command line
index=sysmon EventCode=1
| regex CommandLine="(?i)(wmic.*process.*call|wmic.*\/node:)"
| table _time, host, User, CommandLine
```

### Tarea

1. Busca uso de certutil para descargas
2. Identifica mshta ejecutando scripts remotos
3. Lista eventos WMI subscription

---

## Parte 3: Hunting - Credential Access

### Ejercicio 3.1: LSASS Access

```spl
# Acceso a LSASS (Sysmon 10)
index=sysmon EventCode=10 TargetImage="*lsass.exe"
| where NOT match(SourceImage, "(?i)(csrss|wininit|MsMpEng|mcshield)")
| table _time, host, SourceImage, GrantedAccess
| sort _time

# GrantedAccess sospechosos
# 0x1010 = PROCESS_VM_READ + PROCESS_QUERY_LIMITED_INFORMATION
# 0x1FFFFF = PROCESS_ALL_ACCESS
```

### Ejercicio 3.2: SAM/SYSTEM Hive Access

```spl
# Acceso a registry hives de credenciales
index=sysmon EventCode=1
| regex CommandLine="(?i)(reg.*save.*\\\\sam|reg.*save.*\\\\system|reg.*save.*\\\\security)"
| table _time, host, User, CommandLine

# Shadow copy para credenciales
index=sysmon EventCode=1
| regex CommandLine="(?i)(vssadmin.*shadows|wmic.*shadowcopy)"
| table _time, host, User, CommandLine
```

### Ejercicio 3.3: DCSync Detection

```spl
# Replicacion de directorio sospechosa
index=security EventCode=4662
| search ObjectType="*domainDNS*" Properties="*1131f6*"
| table _time, host, SubjectUserName, ObjectName
```

### Tarea

1. Busca acceso no autorizado a LSASS
2. Identifica intentos de dump de SAM
3. Detecta posible DCSync

---

## Parte 4: Hunting - Lateral Movement

### Ejercicio 4.1: Pass-the-Hash/Ticket

```spl
# Logon Type 9 (NewCredentials)
index=security EventCode=4624 Logon_Type=9
| where Account_Name != "-"
| table _time, host, Account_Name, Source_Network_Address

# Kerberos ticket request anomalo
index=security EventCode=4768
| stats count by Client_Address, Service_Name
| where count > 100
```

### Ejercicio 4.2: Remote Service Creation

```spl
# Servicio creado remotamente
index=security EventCode=7045
| table _time, host, Service_Name, Service_File_Name, Account_Name

# PsExec pattern
index=sysmon EventCode=1 Image="*PSEXESVC*"
| table _time, host, User, ParentImage
```

### Ejercicio 4.3: WinRM/PSRemoting

```spl
# PowerShell Remoting
index=sysmon EventCode=1 Image="*wsmprovhost.exe"
| table _time, host, User, ParentImage, CommandLine

# Network connections puerto 5985/5986
index=sysmon EventCode=3 DestinationPort IN (5985,5986)
| stats count by SourceHostname, DestinationHostname, DestinationPort
```

### Tarea

1. Busca Logon Type 9 anomalos
2. Identifica servicios remotos creados
3. Detecta uso de PSRemoting

---

## Parte 5: Hunting - C2 Communication

### Ejercicio 5.1: Beaconing Detection

```spl
# Conexiones periodicas
index=firewall action=allowed direction=outbound
| bin _time span=5m
| stats count by src_ip, dest_ip, _time
| eventstats stdev(count) as stdev_count by src_ip, dest_ip
| where stdev_count < 2 AND count > 0
| stats dc(_time) as intervals, avg(count) as avg_count by src_ip, dest_ip
| where intervals > 20
| sort -intervals
```

### Ejercicio 5.2: DNS Anomalies

```spl
# Subdominios excesivos (DGA/C2)
index=dns
| eval subdomain_count = mvcount(split(query, "."))
| where subdomain_count > 4
| stats count by query
| sort -count

# Queries TXT largas
index=dns query_type=TXT
| eval query_len = len(query)
| where query_len > 50
| table _time, src_ip, query
```

### Ejercicio 5.3: Encrypted C2

```spl
# HTTPS a IPs (no dominios)
index=firewall dest_port=443
| regex dest_ip="^\d+\.\d+\.\d+\.\d+$"
| where NOT match(dest_ip, "^(10\.|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.)")
| stats sum(bytes) as total_bytes, count by src_ip, dest_ip
| sort -total_bytes
```

### Tarea

1. Identifica hosts con beaconing
2. Busca DNS tunneling indicators
3. Encuentra HTTPS a IPs directas

---

## Parte 6: Hunting - Data Staging & Exfiltration

### Ejercicio 6.1: Archivos comprimidos

```spl
# Creacion de archivos comprimidos
index=sysmon EventCode=11
| regex TargetFilename="(?i)\.(zip|rar|7z|tar|gz)$"
| table _time, host, Image, TargetFilename

# Uso de herramientas de compresion
index=sysmon EventCode=1
| regex Image="(?i)(7z|rar|winrar|winzip|tar)"
| table _time, host, User, CommandLine
```

### Ejercicio 6.2: Large File Transfers

```spl
# Transferencias grandes salientes
index=firewall direction=outbound
| stats sum(bytes_out) as total_bytes by src_ip, dest_ip
| where total_bytes > 100000000
| eval MB = round(total_bytes/1048576,2)
| sort -total_bytes
```

### Ejercicio 6.3: Exfil via Cloud

```spl
# Uploads a cloud storage
index=proxy
| regex url="(?i)(dropbox|drive\.google|onedrive|mega\.nz|wetransfer)"
| stats sum(bytes_out) as total by src_ip, url
| where total > 10000000
```

### Tarea

1. Busca creacion masiva de archives
2. Identifica transferencias grandes
3. Detecta uploads a servicios cloud

---

## Parte 7: Threat Actor Profiling

### Ejercicio 7.1: Mapear TTPs observados

```
Basado en hallazgos, crear perfil:

INITIAL ACCESS:
- [tecnica observada]

EXECUTION:
- [tecnica observada]

PERSISTENCE:
- [tecnica observada]

PRIVILEGE ESCALATION:
- [tecnica observada]

DEFENSE EVASION:
- [tecnica observada]

CREDENTIAL ACCESS:
- [tecnica observada]

DISCOVERY:
- [tecnica observada]

LATERAL MOVEMENT:
- [tecnica observada]

COLLECTION:
- [tecnica observada]

C2:
- [tecnica observada]

EXFILTRATION:
- [tecnica observada]
```

### Ejercicio 7.2: Comparar con grupos conocidos

```
Usar MITRE ATT&CK Navigator:
1. Crear layer con TTPs observados
2. Comparar con layers de grupos
3. Identificar overlap significativo

Grupos comunes:
- APT28 (Fancy Bear)
- APT29 (Cozy Bear)
- APT41
- Lazarus Group
- FIN7
```

---

## Parte 8: Documentar Hunt

### Template

```markdown
# APT Hunt Report

## Hunt Metadata
- Date: [fecha]
- Duration: [horas]
- Analyst: [nombre]
- Hypothesis: [hipotesis]

## Scope
- Data sources: [lista]
- Time range: [rango]
- Systems: [scope]

## Methodology
### Queries Executed
[lista de queries]

### Tools Used
[herramientas]

## Findings

### Finding 1: [nombre]
- **Severity**: High/Medium/Low
- **Evidence**: [descripcion]
- **Hosts Affected**: [lista]
- **MITRE Mapping**: T####

### Finding 2: [nombre]
...

## IOCs Discovered
| Type | Value | Context |
|------|-------|---------|
| IP | 1.2.3.4 | C2 Server |
| Domain | evil.com | Phishing |
| Hash | abc123 | Malware |

## TTP Summary
| Tactic | Technique | Evidence |
|--------|-----------|----------|
| Execution | T1059.001 | PowerShell encoded |
| Persistence | T1053.005 | Scheduled task |

## Threat Actor Assessment
- **Sophistication**: High/Medium/Low
- **Attribution Confidence**: High/Medium/Low
- **Possible Groups**: [lista]

## Recommendations
1. [recomendacion1]
2. [recomendacion2]

## Detection Gaps Identified
- [gap1]
- [gap2]

## New Detections Created
- [alerta1]
- [alerta2]
```

---

## Ejercicio Final: APT Hunt Campaign

### Scenario

Threat intel indica que un APT esta targeting organizaciones de tu sector con:
- Spearphishing con documentos weaponized
- PowerShell para execution
- Scheduled tasks para persistence
- Custom C2 sobre HTTPS

### Mission

```
Desarrollar y ejecutar hunt:

1. Crear hipotesis especificas
2. Disenar queries
3. Ejecutar hunt
4. Documentar hallazgos
5. Crear nuevas detecciones
6. Reportar resultados
```

---

## Verificacion

Responde:
1. Que diferencia APT de atacante comun?
2. Como detectas Living-off-the-Land?
3. Que es beaconing y como lo identificas?
4. Por que APTs usan multiples persistence?
