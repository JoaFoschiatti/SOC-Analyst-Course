---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 9
status: not-started
difficulty: intermediate
tags:
  - concepto
  - mitre
  - attck
  - tecnicas
---

# Tecnicas MITRE ATT&CK

## Resumen

> [!abstract] En una frase
> Las tecnicas describen el "que" hacen los adversarios para lograr sus objetivos tacticos, con sub-tecnicas que detallan variaciones especificas de implementacion.

---

## Estructura de Tecnicas

```
TECNICA
│
├── ID: T1059
├── Nombre: Command and Scripting Interpreter
├── Descripcion: Adversaries may abuse command and script interpreters...
│
├── Sub-tecnicas:
│   ├── T1059.001 PowerShell
│   ├── T1059.002 AppleScript
│   ├── T1059.003 Windows Command Shell
│   ├── T1059.004 Unix Shell
│   ├── T1059.005 Visual Basic
│   ├── T1059.006 Python
│   └── ...
│
├── Mitigaciones: M1042, M1045...
├── Detecciones: Process monitoring, Script logging...
└── Ejemplos: APT29 uses PowerShell...
```

---

## Tecnicas Criticas para SOC

### T1059: Command and Scripting Interpreter

```
Por que importa:
- Casi todo malware usa scripts
- Facil de detectar si se monitorea

Sub-tecnicas clave:
T1059.001 PowerShell
- Muy comun en Windows attacks
- Encoded commands frecuentes
- Living-off-the-land

T1059.003 Windows Command Shell
- cmd.exe usage
- Batch scripts

T1059.005 Visual Basic
- Macros en Office
- VBScript
```

### T1566: Phishing

```
Vector de entrada #1

Sub-tecnicas:
T1566.001 Spearphishing Attachment
- Documentos maliciosos
- Ejecutables disfrazados

T1566.002 Spearphishing Link
- URLs a sitios maliciosos
- Credential harvesting

T1566.003 Spearphishing via Service
- LinkedIn, Slack
- Social media DMs
```

### T1003: OS Credential Dumping

```
Post-explotacion critica

Sub-tecnicas:
T1003.001 LSASS Memory
- Mimikatz clasico
- Volatil pero efectivo

T1003.002 Security Account Manager
- SAM database
- Offline attack

T1003.003 NTDS
- Active Directory
- Domain credentials

T1003.006 DCSync
- Replicacion de DC
- Sin acceso directo a DC
```

### T1055: Process Injection

```
Evasion + Privilege escalation

Sub-tecnicas:
T1055.001 DLL Injection
- LoadLibrary
- Classic technique

T1055.002 Portable Executable Injection
- PE in memory

T1055.003 Thread Execution Hijacking
- Suspend/resume threads

T1055.012 Process Hollowing
- Reemplazo de proceso legitimo
```

### T1021: Remote Services

```
Lateral movement principal

Sub-tecnicas:
T1021.001 Remote Desktop Protocol
- RDP sessions
- Grafico, facil de usar

T1021.002 SMB/Windows Admin Shares
- C$, ADMIN$
- PsExec style

T1021.003 DCOM
- Distributed COM

T1021.004 SSH
- Linux lateral movement

T1021.006 Windows Remote Management
- WinRM/PowerShell Remoting
```

---

## Detectar Tecnicas

### Proceso General

```
1. IDENTIFICAR tecnica a detectar
2. REVISAR data sources necesarios
3. VERIFICAR que logs tienes
4. DESARROLLAR regla de deteccion
5. PROBAR con datos reales/simulados
6. TUNING para reducir FPs
```

### Ejemplo: T1059.001 PowerShell

```
Data Sources:
- Process: Process Creation
- Script: Script Execution
- Command: Command Execution

Logs necesarios:
- Sysmon Event 1 (Process Create)
- PowerShell ScriptBlock Logging (4104)
- PowerShell Module Logging (4103)

Regla Sigma:
title: Suspicious PowerShell Invocation
detection:
  selection:
    Image|endswith: '\powershell.exe'
    CommandLine|contains:
      - '-enc'
      - '-nop'
      - '-w hidden'
      - 'IEX'
      - 'Invoke-'
  condition: selection

Query Splunk:
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)(-enc|-nop|hidden|IEX|Invoke-)"
```

### Ejemplo: T1003.001 LSASS Memory

```
Data Sources:
- Process: Process Access

Logs necesarios:
- Sysmon Event 10 (ProcessAccess)

Regla Sigma:
title: LSASS Memory Access
detection:
  selection:
    EventID: 10
    TargetImage|endswith: '\lsass.exe'
    GrantedAccess|contains:
      - '0x1010'
      - '0x1410'
  filter:
    SourceImage|endswith:
      - '\wmiprvse.exe'
      - '\svchost.exe'
  condition: selection and not filter
```

---

## Mapear Cobertura

### ATT&CK Navigator

```
Uso:
1. Cargar matriz en Navigator
2. Marcar tecnicas detectadas (verde)
3. Marcar gaps (rojo)
4. Priorizar desarrollo

Layers:
- Current detection coverage
- Threat actor X techniques
- Priority for next quarter
```

### Heatmap de Grupos

```
1. Identificar grupos relevantes
2. Obtener sus tecnicas de ATT&CK
3. Comparar con tu cobertura
4. Gap = Prioridad

Ejemplo:
APT29 usa 50 tecnicas
Detectamos 35 de ellas
Gap: 15 tecnicas a priorizar
```

---

## Data Sources

### Concepto

```
Cada tecnica lista data sources necesarios:

Categorias:
- Process (creation, access)
- File (creation, modification)
- Network (connection, traffic)
- Command (execution)
- Script (execution)
- User Account (authentication)
- Windows Registry
- Cloud (API calls)
```

### Mapeo a Logs

```
Data Source          → Log/Herramienta
─────────────────────────────────────────
Process Creation     → Sysmon 1, 4688
Process Access       → Sysmon 10
File Creation        → Sysmon 11
Network Connection   → Sysmon 3, Firewall
Registry             → Sysmon 12-14
Script Execution     → PowerShell 4104
Authentication       → 4624, 4625
```

---

## Mitigaciones

### Estructura

```
Cada tecnica tiene mitigaciones sugeridas:

M1042 Disable or Remove Feature
M1026 Privileged Account Management
M1017 User Training
M1049 Antivirus/Antimalware
M1045 Code Signing
...
```

### Ejemplo

```
T1059.001 PowerShell
Mitigaciones:
- M1042: Remover si no es necesario
- M1045: Ejecutar solo scripts firmados
- M1026: Limitar quien puede usar PowerShell
- M1038: Execution Prevention (AppLocker)
```

---

## Tecnicas por Frecuencia

### Mas Comunes (2024)

```
1. T1059 Command/Scripting (88%)
2. T1055 Process Injection (73%)
3. T1027 Obfuscated Files (69%)
4. T1566 Phishing (65%)
5. T1003 Credential Dumping (62%)
6. T1021 Remote Services (58%)
7. T1053 Scheduled Task (55%)
8. T1547 Boot/Logon Autostart (52%)
9. T1070 Indicator Removal (49%)
10. T1071 Application Layer Protocol (47%)

Fuente: MITRE ATT&CK statistics
```

---

## Preguntas de Repaso

1. **Cual es la relacion entre tecnica y sub-tecnica?**
2. **Que data sources necesitas para detectar T1003.001?**
3. **Como usas ATT&CK Navigator para mapear cobertura?**

