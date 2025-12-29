---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 8
status: not-started
difficulty: beginner
tags:
  - concepto
  - mitre
  - attck
  - tacticas
---

# Tacticas MITRE ATT&CK

## Resumen

> [!abstract] En una frase
> Las tacticas representan el "por que" de las acciones adversarias, organizando las tecnicas segun los objetivos que el atacante busca lograr en cada fase del ataque.

---

## Las 14 Tacticas Enterprise

```
┌─────────────────────────────────────────────────────────────────┐
│                     CICLO DE ATAQUE                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   PRE-ATTACK              ATTACK                 POST-ATTACK   │
│  ┌───────────┐  ┌──────────────────────────┐  ┌───────────┐   │
│  │Reconnais- │  │ Initial    │ Privilege  │  │Collection │   │
│  │  sance    │→ │ Access  →  │ Escalation │→ │     ↓     │   │
│  │     ↓     │  │    ↓       │     ↓      │  │   C2      │   │
│  │ Resource  │  │Execution → │ Defense    │  │     ↓     │   │
│  │Development│  │    ↓       │ Evasion    │  │Exfiltrat  │   │
│  └───────────┘  │Persistence │     ↓      │  │     ↓     │   │
│                 │    ↓       │ Credential │  │ Impact    │   │
│                 │Lateral Mov │ Access     │  └───────────┘   │
│                 │    ↓       │     ↓      │                   │
│                 │ Discovery  │ (repeat)   │                   │
│                 └────────────┴────────────┘                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## TA0043: Reconnaissance

### Objetivo

```
Recolectar informacion para planear el ataque.
```

### Tecnicas Comunes

```
T1595 Active Scanning
- Port scanning
- Vulnerability scanning

T1592 Gather Victim Host Info
- OS versions
- Software installed

T1589 Gather Victim Identity Info
- Employee names
- Email addresses

T1593 Search Open Websites/Domains
- LinkedIn
- Company website
```

### Deteccion

```
Dificil de detectar (externa):
- Logs de firewall/WAF
- Honeypots
- Threat intel (actor profiling)
```

---

## TA0042: Resource Development

### Objetivo

```
Preparar recursos para el ataque:
- Infraestructura
- Herramientas
- Accesos
```

### Tecnicas Comunes

```
T1583 Acquire Infrastructure
- Comprar dominios
- VPS/servidores

T1586 Compromise Accounts
- Comprar credenciales
- Phishing previo

T1588 Obtain Capabilities
- Comprar exploits
- Malware-as-a-Service
```

### Deteccion

```
Principalmente via Threat Intel:
- Dominios nuevos
- Certificados sospechosos
- Dark web monitoring
```

---

## TA0001: Initial Access

### Objetivo

```
Obtener acceso inicial al ambiente de la victima.
```

### Tecnicas Comunes

```
T1566 Phishing
- Attachment malicioso
- Link a sitio falso

T1190 Exploit Public-Facing App
- Vulnerabilidades web
- Services expuestos

T1078 Valid Accounts
- Credenciales robadas
- Default passwords

T1133 External Remote Services
- VPN comprometida
- RDP expuesto
```

### Deteccion

```
- Email gateway alerts
- Failed/successful logins anomalos
- Web application logs
- EDR first execution
```

---

## TA0002: Execution

### Objetivo

```
Ejecutar codigo malicioso.
```

### Tecnicas Comunes

```
T1059 Command and Scripting
- PowerShell
- Bash
- Python

T1204 User Execution
- Click en link
- Abrir documento

T1569 System Services
- Service execution
- Scheduled tasks
```

### Deteccion

```
- Process creation logs
- Sysmon Event 1
- Script block logging
- Command line auditing
```

---

## TA0003: Persistence

### Objetivo

```
Mantener acceso aunque el sistema reinicie o se remedie parcialmente.
```

### Tecnicas Comunes

```
T1547 Boot or Logon Autostart
- Registry Run keys
- Startup folders

T1053 Scheduled Task/Job
- Windows Task Scheduler
- Cron jobs

T1136 Create Account
- Local accounts
- Domain accounts

T1543 Create or Modify System Process
- Windows Services
- Systemd
```

### Deteccion

```
- Registry monitoring
- Scheduled task creation
- Account creation events
- Service installation
```

---

## TA0004: Privilege Escalation

### Objetivo

```
Obtener mayores permisos en el sistema.
```

### Tecnicas Comunes

```
T1055 Process Injection
- DLL injection
- Process hollowing

T1068 Exploitation for Privilege Escalation
- Kernel exploits
- Service exploits

T1548 Abuse Elevation Control
- UAC bypass
- Sudo abuse
```

### Deteccion

```
- Anomalous token usage
- UAC events
- Privilege changes
- Sysmon Event 8, 10
```

---

## TA0005: Defense Evasion

### Objetivo

```
Evitar ser detectado por defensas.
```

### Tecnicas Comunes

```
T1070 Indicator Removal
- Clear logs
- Delete files

T1027 Obfuscated Files
- Encoding
- Packing
- Encryption

T1562 Impair Defenses
- Disable AV
- Stop logging

T1036 Masquerading
- Rename files
- Use legit names
```

### Deteccion

```
- Log gaps (logs cleared)
- AV/EDR tampering
- Suspicious file names
- Encoded commands
```

---

## TA0006: Credential Access

### Objetivo

```
Robar credenciales para acceso adicional.
```

### Tecnicas Comunes

```
T1003 OS Credential Dumping
- Mimikatz (LSASS)
- SAM database
- DCSync

T1110 Brute Force
- Password spraying
- Credential stuffing

T1555 Credentials from Password Stores
- Browser passwords
- Credential managers
```

### Deteccion

```
- LSASS access (Sysmon 10)
- Failed logins
- Unusual auth events
- Credential file access
```

---

## TA0007: Discovery

### Objetivo

```
Entender el ambiente para planear siguiente fase.
```

### Tecnicas Comunes

```
T1087 Account Discovery
- net user, Get-ADUser

T1082 System Information Discovery
- systeminfo, uname

T1083 File and Directory Discovery
- dir, find

T1018 Remote System Discovery
- ping sweep, port scan interno
```

### Deteccion

```
- Reconnaissance commands
- AD enumeration
- Network scanning interno
```

---

## TA0008: Lateral Movement

### Objetivo

```
Moverse a otros sistemas en la red.
```

### Tecnicas Comunes

```
T1021 Remote Services
- RDP, SSH
- SMB, WinRM

T1570 Lateral Tool Transfer
- Copy malware via SMB

T1550 Use Alternate Authentication
- Pass-the-Hash
- Pass-the-Ticket
```

### Deteccion

```
- Logon Type 10, 3
- Remote execution events
- File transfers entre hosts
```

---

## TA0009: Collection

### Objetivo

```
Recolectar datos de interes.
```

### Tecnicas Comunes

```
T1560 Archive Collected Data
- Zip, rar

T1005 Data from Local System

T1114 Email Collection
```

---

## TA0011: Command and Control

### Objetivo

```
Comunicacion con sistemas comprometidos.
```

### Tecnicas Comunes

```
T1071 Application Layer Protocol
- HTTP/HTTPS C2
- DNS tunneling

T1573 Encrypted Channel
- TLS to C2

T1571 Non-Standard Port
```

---

## TA0010: Exfiltration

### Objetivo

```
Robar datos fuera de la red.
```

---

## TA0040: Impact

### Objetivo

```
Afectar la disponibilidad o integridad.
```

### Tecnicas Comunes

```
T1486 Data Encrypted for Impact (Ransomware)
T1489 Service Stop
T1490 Inhibit System Recovery
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre Initial Access y Execution?**
2. **Por que Persistence es critico para el atacante?**
3. **Que tactica busca evitar deteccion?**

