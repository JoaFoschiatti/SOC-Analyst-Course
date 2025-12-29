---
created: 2025-01-01
type: lab
level: 2
lab-number: 26
estimated-time: 75min
status: not-started
tags:
  - lab
  - edr
  - endpoint
  - investigation
---

# Lab 026: Investigacion con EDR

## Objetivo

Aprender a usar herramientas EDR para investigar actividad sospechosa en endpoints.

---

## Prerequisitos

- Acceso a plataforma EDR (CrowdStrike, Carbon Black, SentinelOne, Defender)
- Host(s) con agente instalado
- Datos de telemetria

---

## Parte 1: Conceptos EDR

### Telemetria que captura EDR

```
PROCESS:
- Process creation
- Process termination
- Parent-child relationships
- Command lines
- Hashes

FILE:
- File creates/modifications
- File deletes
- File renames
- Hash of files accessed

NETWORK:
- DNS queries
- Network connections
- Ports/protocols

REGISTRY (Windows):
- Key creates/deletes
- Value modifications
- Persistence locations

LOADED MODULES:
- DLLs loaded
- Drivers loaded
```

---

## Parte 2: Busqueda de Procesos

### Ejercicio 2.1: Process Tree

```
En tu EDR, buscar:
1. Proceso especifico (ej: powershell.exe)
2. Ver arbol de proceso padre
3. Ver procesos hijos

Preguntas:
- Que proceso inicio PowerShell?
- Es Office spawning cmd/powershell? (sospechoso)
- Hay cadena explorer → word → cmd? (macro)
```

### Ejercicio 2.2: Command Line Analysis

```
Buscar patrones sospechosos:

PowerShell:
- -enc (encoded)
- -nop (no profile)
- -w hidden
- downloadstring
- iex

CMD:
- /c con comandos largos
- && multiples comandos
- Pipes a archivos

WMI:
- wmic process call create
- wmic /node:
```

### Ejercicio 2.3: Query ejemplo (pseudo)

```
// CrowdStrike Falcon
event_type=ProcessRollup2
| FileName="powershell.exe"
| CommandLine=*enc*
| table ComputerName, UserName, ParentFileName, CommandLine

// Microsoft Defender
DeviceProcessEvents
| where FileName == "powershell.exe"
| where ProcessCommandLine contains "-enc"
| project Timestamp, DeviceName, AccountName, ProcessCommandLine
```

### Tarea

1. Busca ejecuciones de PowerShell
2. Filtra por flags sospechosos
3. Analiza procesos padre

---

## Parte 3: Investigar Persistence

### Ejercicio 3.1: Registry modifications

```
Buscar modificaciones en:
- HKCU\Software\Microsoft\Windows\CurrentVersion\Run
- HKLM\Software\Microsoft\Windows\CurrentVersion\Run
- HKLM\SYSTEM\CurrentControlSet\Services

Query ejemplo:
event_type=RegistryOperationType
| RegObjectName=*CurrentVersion\\Run*
| table ComputerName, ProcessName, RegValueName, RegValueData
```

### Ejercicio 3.2: Scheduled Tasks

```
Buscar:
- schtasks.exe /create
- at.exe
- Task XML files creados

event_type=ProcessRollup2
| FileName IN ("schtasks.exe", "at.exe")
| CommandLine=*create*
```

### Ejercicio 3.3: Services

```
Buscar:
- sc.exe create
- New service installations
- Service binary modifications

event_type=ProcessRollup2
| FileName="sc.exe"
| CommandLine=*create*
```

### Tarea

1. Busca creacion de Run keys
2. Lista scheduled tasks creadas
3. Identifica servicios nuevos

---

## Parte 4: Network Activity

### Ejercicio 4.1: DNS Queries

```
Buscar:
- Queries a dominios sospechosos
- DNS con subdominios largos (tunneling)
- Queries TXT

event_type=DnsRequest
| DomainName=*.evil.com OR len(DomainName) > 50
| table ComputerName, ProcessName, DomainName
```

### Ejercicio 4.2: Network Connections

```
Buscar:
- Conexiones a IPs maliciosas
- Puertos no estandar
- Conexiones frecuentes (beaconing)

event_type=NetworkConnect
| RemotePort NOT IN (80, 443, 53)
| table ComputerName, ProcessName, RemoteIP, RemotePort
```

### Ejercicio 4.3: Correlacionar proceso-red

```
// Que proceso hace conexion a IP sospechosa
event_type=NetworkConnect
| RemoteIP="1.2.3.4"
| table ProcessName, ParentProcessName, LocalPort, RemotePort
```

### Tarea

1. Lista conexiones a IPs externas
2. Identifica proceso que hace cada conexion
3. Busca beaconing patterns

---

## Parte 5: File Activity

### Ejercicio 5.1: Files creados

```
Buscar:
- Ejecutables en temp/downloads
- Scripts (.ps1, .bat, .vbs)
- DLLs en ubicaciones inusuales

event_type=FileWritten
| TargetFileName=*\Temp\*.exe
| table ComputerName, ProcessName, TargetFileName
```

### Ejercicio 5.2: File modifications

```
// Archivos de sistema modificados
event_type=FileWritten
| TargetFileName=*\Windows\System32\*
| ProcessName NOT IN ("TrustedInstaller.exe", "msiexec.exe")
| table ComputerName, ProcessName, TargetFileName
```

### Ejercicio 5.3: Extraccion de hash

```
// Hash de archivo sospechoso
event_type=FileWritten
| TargetFileName="C:\Users\*\malware.exe"
| table SHA256, TargetFileName

// Buscar en VirusTotal
```

### Tarea

1. Busca archivos creados en Temp
2. Identifica ejecutables dropped
3. Extrae hashes y verifica en VT

---

## Parte 6: Lateral Movement Detection

### Ejercicio 6.1: Remote execution

```
Buscar:
- PsExec service creation
- WMI remote execution
- WinRM/PSRemoting

// PsExec
event_type=ProcessRollup2
| FileName="psexec.exe" OR FileName="psexesvc.exe"

// WMI
event_type=ProcessRollup2
| FileName="wmic.exe"
| CommandLine=*/node:*
```

### Ejercicio 6.2: Remote logins

```
// RDP connections
event_type=UserLogon
| LogonType=10
| table ComputerName, UserName, SourceIP
```

### Ejercicio 6.3: SMB Activity

```
// Acceso a shares administrativos
event_type=NetworkConnect
| RemotePort=445
| table ComputerName, ProcessName, RemoteIP
```

### Tarea

1. Busca indicadores de PsExec
2. Lista RDP entre hosts internos
3. Identifica SMB anomalo

---

## Parte 7: Containment con EDR

### Ejercicio 7.1: Network Isolation

```
La mayoria de EDRs permiten:
1. Aislar host de la red
2. Mantener conexion a consola EDR
3. Preservar evidencia

Pasos:
1. Identificar host comprometido
2. Documentar estado actual
3. Ejecutar isolation
4. Verificar aislamiento
```

### Ejercicio 7.2: Kill Process

```
En EDR:
1. Identificar proceso malicioso
2. Kill process tree
3. Verificar terminacion
4. Monitorear respawn
```

### Ejercicio 7.3: Quarantine File

```
En EDR:
1. Identificar archivo malicioso
2. Quarantine/delete
3. Verificar eliminacion
4. Buscar copias en otros hosts
```

---

## Parte 8: Timeline de Incidente

### Ejercicio 8.1: Construir timeline

```
Usando EDR, crear timeline:

1. Initial Access
   - Que proceso/archivo fue primero?
   - Como llego al host?

2. Execution
   - Que se ejecuto?
   - Que procesos creo?

3. Persistence
   - Que mecanismos se instalaron?

4. Defense Evasion
   - Intento de disabling AV?
   - Injection?

5. Discovery
   - Que comandos de reconocimiento?

6. Lateral Movement
   - Se movio a otros hosts?

7. Collection/Exfil
   - Que datos se accedieron?
   - Donde se enviaron?
```

---

## Ejercicio Final: Investigacion Completa

### Scenario

EDR alerta: "Suspicious PowerShell with encoded command on WS-FINANCE-05"

```
Investigar usando EDR:

1. Proceso inicial
   - Que ejecuto PowerShell?
   - Command line completo?
   - Usuario?

2. Actividad de red
   - Conexiones externas?
   - DNS queries?

3. Archivos
   - Archivos creados/modificados?
   - Hashes?

4. Persistence
   - Cambios en registry?
   - Services/tasks?

5. Lateral movement
   - Movimiento a otros hosts?

6. Scope
   - Otros hosts afectados?
```

### Reporte

```markdown
# EDR Investigation Report

## Alert Summary
- Host: WS-FINANCE-05
- Alert: Suspicious PowerShell
- Time: [timestamp]
- User: [user]

## Process Analysis
### Execution Chain
```
explorer.exe
└── outlook.exe
    └── WINWORD.EXE
        └── cmd.exe
            └── powershell.exe [SUSPICIOUS]
```

### PowerShell Details
- PID: 1234
- CommandLine: powershell.exe -enc [base64]
- Decoded: [decoded command]
- Parent: cmd.exe (PID 1230)

## Network Activity
| Time | Process | Destination | Port |
|------|---------|-------------|------|
| 10:05 | powershell.exe | 1.2.3.4 | 443 |

## File Activity
| Time | Action | Path | Hash |
|------|--------|------|------|
| 10:05 | Created | C:\Temp\a.exe | abc123 |

## Persistence
- Registry: HKCU\...\Run\malware = C:\Temp\a.exe

## IOCs
- IP: 1.2.3.4
- Domain: evil.com
- Hash: abc123...

## Scope Assessment
- Other hosts with IOCs: [list]

## Containment Actions Taken
1. Host isolated
2. Malicious process killed
3. File quarantined

## Recommendations
1. Reset user credentials
2. Block IOCs at perimeter
3. Hunt for IOCs across environment
```

---

## Verificacion

Responde:
1. Que datos captura un EDR?
2. Como identificas parent-child anomalo?
3. Que es network isolation?
4. Como construyes timeline desde EDR?
