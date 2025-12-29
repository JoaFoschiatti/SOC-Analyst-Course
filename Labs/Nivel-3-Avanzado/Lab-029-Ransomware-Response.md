---
created: 2025-01-01
type: lab
level: 3
lab-number: 29
estimated-time: 90min
status: not-started
tags:
  - lab
  - ransomware
  - incident-response
  - avanzado
---

# Lab 029: Respuesta a Ransomware

## Objetivo

Practicar respuesta completa a un incidente de ransomware desde deteccion hasta recuperacion.

---

## Prerequisitos

- Conocimiento de IR
- Acceso a herramientas SOC
- Entendimiento de backup/recovery

---

## Parte 1: Indicadores de Ransomware

### Senales de alerta temprana

```
PRE-ENCRYPTION:
- Reconnaissance interno (AD enumeration)
- Credential dumping (Mimikatz indicators)
- Lateral movement rapido
- Deshabilitacion de backups/shadow copies
- Deshabilitacion de AV/EDR

DURANTE ENCRYPTION:
- Alto CPU usage
- Alto I/O de disco
- Archivos con extensiones nuevas
- Archivos de notas de rescate
- Procesos desconocidos

POST-ENCRYPTION:
- Wallpaper cambiado
- Archivos ilegibles
- Notas de rescate en directorios
- Sistemas inaccesibles
```

---

## Parte 2: Deteccion Temprana

### Ejercicio 2.1: Shadow Copy Deletion

```spl
# vssadmin delete shadows
index=sysmon EventCode=1
| regex CommandLine="(?i)vssadmin.*delete"
| table _time, host, User, ParentImage, CommandLine

# wmic shadowcopy delete
index=sysmon EventCode=1
| regex CommandLine="(?i)wmic.*shadowcopy.*delete"
| table _time, host, User, CommandLine

# PowerShell shadow deletion
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)get-wmiobject.*shadowcopy.*delete"
| table _time, host, User, CommandLine
```

### Ejercicio 2.2: Backup Tampering

```spl
# Detener servicios de backup
index=sysmon EventCode=1
| regex CommandLine="(?i)(net stop|sc stop).*(vss|backup|sql)"
| table _time, host, User, CommandLine

# BCDEdit disable recovery
index=sysmon EventCode=1
| regex CommandLine="(?i)bcdedit.*(recoveryenabled.*no|bootstatuspolicy.*ignoreallfailures)"
| table _time, host, User, CommandLine
```

### Ejercicio 2.3: Mass File Operations

```spl
# Alta cantidad de file modifications
index=sysmon EventCode=11
| bucket _time span=1m
| stats count dc(TargetFilename) as unique_files by host, Image, _time
| where unique_files > 100
| sort -unique_files
```

### Tarea

1. Busca eliminacion de shadow copies
2. Detecta intentos de deshabilitar backups
3. Identifica procesos modificando muchos archivos

---

## Parte 3: Respuesta Inmediata

### Ejercicio 3.1: Contention Decision Tree

```
STEP 1: Evaluar scope
├── Un solo host → Aislar inmediatamente
├── Multiples hosts → Evaluar spread rate
│   ├── Spreading activamente → Network-wide containment
│   └── Spread detenido → Aislar affected hosts
└── Critical infrastructure → Evaluate business impact

STEP 2: Isolation
├── EDR available → Network isolation via console
├── No EDR → Manual network disconnect
└── VMs → Snapshot before isolation

STEP 3: Preserve evidence
├── Memory dump (si posible)
├── Disk image of encrypted system
├── Logs export
└── Ransom note collection
```

### Ejercicio 3.2: Identificar Ransomware Family

```
1. Ransom note analysis
   - Filename pattern (.txt, .html)
   - Content/wording
   - Bitcoin addresses
   - Contact methods

2. File extension
   - .locked, .encrypted
   - Random extensions
   - Family-specific (.ryuk, .conti)

3. ID Ransomware
   - Upload ransom note
   - Upload encrypted file sample
   - id-ransomware.malwarehunterteam.com

4. VirusTotal
   - Upload ransomware binary (if found)
   - Check hash
```

### Tarea

1. Documenta procedimiento de aislamiento
2. Practica identificacion con ransom notes de ejemplo
3. Crea checklist de evidence collection

---

## Parte 4: Investigacion del Ataque

### Ejercicio 4.1: Determinar Entry Point

```spl
# Timeline de host paciente cero
index=* host="[FIRST_INFECTED]" earliest=-7d
| table _time, sourcetype, EventCode, Message
| sort _time

# Phishing check
index=email recipient="*@company.com" earliest=-7d
| search attachment_type IN ("doc","docm","xls","xlsm","zip")
| table _time, sender, recipient, subject, attachment_name

# RDP exposure check
index=firewall dest_port=3389 action=allowed
| stats count by src_ip
| sort -count
```

### Ejercicio 4.2: Lateral Movement Path

```spl
# Mapa de movimiento
index=security EventCode=4624 Logon_Type IN (3, 10)
| stats values(host) as targets by Source_Network_Address, Account_Name
| where mvcount(targets) > 1

# Timeline de credenciales comprometidas
index=security (EventCode=4624 OR EventCode=4625) Account_Name="[COMPROMISED_USER]"
| table _time, host, EventCode, Source_Network_Address, Logon_Type
| sort _time
```

### Ejercicio 4.3: Identify Ransomware Deployment

```spl
# Execution del ransomware
index=sysmon EventCode=1 host IN ([AFFECTED_HOSTS])
| where NOT match(Image, "(?i)(system32|program files)")
| table _time, host, User, ParentImage, Image, CommandLine
| sort _time

# Remote execution tools
index=sysmon EventCode=1
| regex Image="(?i)(psexec|wmic|powershell)"
| regex CommandLine="(?i)(\\\\[a-z]|\/node:)"
| table _time, host, CommandLine
```

### Tarea

1. Reconstruye timeline del ataque
2. Identifica usuario(s) comprometido(s)
3. Mapea lateral movement path

---

## Parte 5: Scope Assessment

### Ejercicio 5.1: Identificar hosts afectados

```spl
# Hosts con archivos encriptados
index=sysmon EventCode=11
| regex TargetFilename="(?i)\.(locked|encrypted|[ransomware_extension])$"
| stats dc(TargetFilename) as encrypted_files by host
| sort -encrypted_files

# Hosts con ransom notes
index=sysmon EventCode=11
| regex TargetFilename="(?i)(readme|decrypt|recover|ransom)"
| stats count by host, TargetFilename
```

### Ejercicio 5.2: Identificar IOCs del ataque

```
Extraer:
1. Hashes de ransomware binary
2. Hashes de tools usados (Mimikatz, PsExec)
3. IPs de C2 (si hay)
4. Cuentas comprometidas
5. Ransom note content
```

### Ejercicio 5.3: Business Impact

```
Documentar:
1. Sistemas afectados (count)
2. Sistemas criticos afectados
3. Data encrypted (volume estimate)
4. Services impacted
5. Estimated downtime
```

---

## Parte 6: Eradication

### Ejercicio 6.1: Block IOCs

```
1. Firewall
   - Block C2 IPs/domains
   - Block ransomware download URLs

2. EDR/AV
   - Add ransomware hashes
   - Block execution

3. Email
   - Block sender domains
   - Quarantine related emails

4. AD
   - Disable compromised accounts
   - Reset passwords
```

### Ejercicio 6.2: Clean Infected Systems

```
OPTION A: Reimage (Recommended)
1. Verify backup availability
2. Reimage from clean image
3. Apply latest patches
4. Restore data from backup
5. Verify clean state

OPTION B: Manual Clean (If needed)
1. Boot from clean media
2. Remove ransomware files
3. Remove persistence
4. Scan with multiple AV
5. Verify no backdoors remain
```

---

## Parte 7: Recovery

### Ejercicio 7.1: Recovery Planning

```
PRIORITY ORDER:
1. Domain Controllers
2. DNS/DHCP
3. Authentication systems
4. Critical business systems
5. User workstations

FOR EACH SYSTEM:
1. Verify backup integrity
2. Restore from last known good
3. Patch before reconnecting
4. Install/verify EDR
5. Monitor closely
```

### Ejercicio 7.2: Data Recovery Options

```
OPTION 1: Restore from backup
- Verify backup not encrypted
- Test restore on isolated system
- Restore to production

OPTION 2: Decryptor available
- Check nomoreransom.org
- Verify decryptor for specific variant
- Test on sample files first

OPTION 3: No backup/decryptor
- Preserve encrypted files
- Document for insurance
- Evaluate ransom payment (last resort)
```

### Ejercicio 7.3: Reconnection Checklist

```
Before reconnecting system:
□ Reimaged or verified clean
□ All patches applied
□ EDR installed and reporting
□ Firewall rules applied
□ User credentials reset
□ MFA enabled (if applicable)
□ Backup verified working
□ Monitoring in place
```

---

## Parte 8: Post-Incident

### Ejercicio 8.1: Lessons Learned

```
REVIEW:
1. How did attacker get in?
2. How did they move laterally?
3. Why weren't they detected earlier?
4. What controls failed?
5. What worked well?
6. What needs improvement?

ACTION ITEMS:
1. Close initial access vector
2. Improve detection for TTPs used
3. Enhance backup protection
4. Implement network segmentation
5. Improve user awareness
```

### Ejercicio 8.2: Detection Improvements

```spl
# Nuevas alertas a crear:

# 1. Shadow copy deletion
index=sysmon EventCode=1
| regex CommandLine="(?i)(vssadmin|wmic).*shadow.*delete"
| stats count by host
| where count > 0

# 2. Mass file encryption pattern
index=sysmon EventCode=11
| bucket _time span=1m
| stats dc(TargetFilename) as unique_files by host, Image
| where unique_files > 50

# 3. Ransomware note creation
index=sysmon EventCode=11
| regex TargetFilename="(?i)(readme|decrypt|recover).*\.(txt|html)"
```

---

## Ejercicio Final: Simulacion Completa

### Scenario

```
09:00 - EDR alert: Multiple encryption events on FILE-SERVER-01
09:05 - Users report cannot access files
09:10 - IT discovers ransom notes
09:15 - SOC engaged

Tu equipo debe:
1. Contener el ataque
2. Investigar scope
3. Identificar entry point
4. Eradicar amenaza
5. Planear recovery
6. Documentar todo
```

### Timeline Template

```markdown
# Ransomware Incident Timeline

## Detection (T+0)
- 09:00 - Initial alert
- 09:05 - User reports
- 09:10 - Confirmation

## Containment (T+15m)
- 09:15 - [action]
- 09:20 - [action]

## Investigation (T+1h)
- [findings]

## Eradication (T+4h)
- [actions]

## Recovery (T+24h)
- [status]

## Post-Incident (T+1w)
- [lessons learned]
```

### Report Template

```markdown
# Ransomware Incident Report

## Executive Summary
[1 paragraph summary]

## Incident Details
- Detection Time: [time]
- Ransomware Family: [family]
- Affected Systems: [count]
- Business Impact: [description]

## Attack Analysis
### Initial Access
[description]

### Execution Timeline
[timeline]

### Scope
- Hosts encrypted: X
- Data encrypted: X TB
- Backups affected: Yes/No

## Response Actions
### Containment
[actions taken]

### Eradication
[actions taken]

### Recovery
[status and timeline]

## IOCs
[list]

## Recommendations
1. [recommendation]
2. [recommendation]

## Appendix
[supporting evidence]
```

---

## Verificacion

Responde:
1. Primera accion al detectar ransomware activo?
2. Por que atacantes eliminan shadow copies?
3. Como determinas ransomware family?
4. Cuando consideras pagar el rescate?
