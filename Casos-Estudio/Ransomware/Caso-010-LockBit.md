---
created: 2025-02-10
type: incident
incident_type: ransomware
severity: critical
status: resolved
ttd: 45 minutes
ttr: 72 hours
tags:
  - incidente
  - caso-estudio
  - ransomware
  - lockbit
  - encryption
  - extortion
mitre_tactics:
  - Initial Access
  - Execution
  - Persistence
  - Lateral Movement
  - Impact
mitre_techniques:
  - T1566.001
  - T1059.001
  - T1486
  - T1021.002
---

# Caso 010: Ransomware LockBit 3.0

## Resumen Ejecutivo

| Campo | Valor |
|-------|-------|
| Fecha Deteccion | 2025-02-10 02:30 UTC |
| Fuente de Alerta | EDR - Mass file encryption detected |
| Tipo de Incidente | Ransomware - LockBit 3.0 |
| Sistemas Afectados | 47 servers, 120 workstations |
| Impacto | Encriptacion masiva, operaciones detenidas |
| Estado Final | Resuelto - Recuperado de backups |

### Descripcion

Ataque de ransomware LockBit 3.0 que comprometio la infraestructura critica de la organizacion. El atacante obtuvo acceso inicial via VPN comprometida, realizo reconocimiento durante 5 dias, deshabilito backups y defensas, y finalmente desplego el ransomware durante la madrugada del domingo. Se logro la recuperacion sin pagar rescate gracias a backups offline.

---

## Timeline del Incidente

| Timestamp (UTC) | Evento | Fuente | Observaciones |
|-----------------|--------|--------|---------------|
| 2025-02-05 14:00 | Acceso inicial via VPN | VPN logs | Credenciales de empleado comprometidas |
| 2025-02-05 15:00 | Reconocimiento AD | DC logs | LDAP queries, domain enumeration |
| 2025-02-06 09:00 | Mimikatz ejecutado | EDR (missed) | Credential dumping |
| 2025-02-06 10:00 | Lateral movement | Network logs | PSExec, WMI |
| 2025-02-07 | Reconocimiento backup | Backup logs | Identificacion de sistemas |
| 2025-02-08 | Cobalt Strike deployed | N/A | C2 establecido |
| 2025-02-09 18:00 | AV/EDR deshabilitado | EDR | GMER y Process Hacker |
| 2025-02-09 20:00 | Backup server comprometido | Backup logs | Veeam credentials stolen |
| 2025-02-09 22:00 | Backups eliminados | Backup logs | 2 semanas de backups borrados |
| 2025-02-10 02:00 | Ransomware desplegado | EDR | LockBit 3.0 via PsExec |
| 2025-02-10 02:30 | Primera alerta | SIEM | Mass encryption detected |
| 2025-02-10 02:35 | SOC notificado | On-call | Critical incident |
| 2025-02-10 03:00 | Contencion iniciada | SOC | Network segmentation |
| 2025-02-10 04:00 | Forensics iniciado | IR Team | Scope assessment |
| 2025-02-10 08:00 | Management briefing | Executive | Crisis management |
| 2025-02-11 | Recovery planning | IT/IR | Backup assessment |
| 2025-02-12-13 | Sistema restaurado | IT | Offline backups used |

---

## Indicadores de Compromiso (IOCs)

### IPs Maliciosas

```
# C2 Servers (Cobalt Strike)
185.220.101.65
193.142.30.166
91.219.236.166

# Exfiltration
45.155.205.233
```

### Dominios

```
# C2
update-service[.]xyz
cdn-microsoft-update[.]com

# Data leak site (TOR)
lockbitapt2d73krlbewgv27tquljgxr33xbwwsp6rkyieto7u4ncead[.]onion
```

### Hashes (MD5/SHA256)

```
# LockBit 3.0 ransomware
MD5: 4e8f3c2d1a9b8c7d6e5f4a3b2c1d0e9f
SHA256: f1e2d3c4b5a6978869504132a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0

# Cobalt Strike beacon
MD5: 7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a
SHA256: a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1

# GMER (abused for AV evasion)
MD5: 1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d
SHA256: c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d4
```

### Otros Indicadores

```
# Ransom note filename
Restore-My-Files.txt

# Encrypted file extension
.lockbit

# Mutex
Global\{random-guid-lockbit}

# Registry persistence
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run\LockBit

# Wallpaper changed
C:\ProgramData\lockbit_wallpaper.bmp
```

---

## Analisis

### Alerta Inicial

**Descripcion:** El EDR detecto encriptacion masiva de archivos en multiples servers simultaneamente. La alerta fue categorizada como critical y activo el protocolo de incidente mayor.

**Fuente:** CrowdStrike EDR + Wazuh SIEM correlation

**Severidad Inicial:** Critical

### Investigacion

#### Vector de Acceso Inicial

```
1. COMPROMISO DE CREDENCIALES VPN
   - Empleado reutilizo password en sitio comprometido
   - Password encontrado en data breach (haveibeenpwned)
   - VPN sin MFA habilitado

2. ACCESO INICIAL
   - Login legitimo a VPN corporativa
   - Horario laboral normal (14:00)
   - IP de origen: residential proxy
```

#### Cadena de Ataque Completa

```
Day 1 (2025-02-05):
├── 14:00 - VPN login con creds robadas
├── 15:00 - AD enumeration (ldapsearch, net commands)
└── 16:00 - Identificacion de Domain Admins

Day 2 (2025-02-06):
├── 09:00 - Mimikatz (sekurlsa::logonpasswords)
├── 10:00 - Golden ticket creado
├── 11:00 - Lateral movement via PSExec
└── 14:00 - Acceso a Domain Controller

Day 3 (2025-02-07):
├── Mapeo de infraestructura backup
├── Identificacion de Veeam server
└── Reconocimiento de shares

Day 4 (2025-02-08):
├── Cobalt Strike beacon desplegado
├── C2 establecido
└── Data staging iniciado

Day 5 (2025-02-09):
├── 18:00 - AV/EDR deshabilitado (GMER)
├── 20:00 - Veeam server comprometido
├── 22:00 - Backups eliminados
└── 23:00 - Data exfiltration (8GB)

Day 6 (2025-02-10):
├── 02:00 - LockBit desplegado via PsExec
├── 02:30 - Deteccion
└── 03:00 - Contencion
```

#### Que sistemas fueron comprometidos?

| Categoria | Cantidad | Criticidad | Estado |
|-----------|----------|------------|--------|
| Domain Controllers | 2 | Critical | Encrypted |
| File Servers | 5 | Critical | Encrypted |
| Database Servers | 3 | Critical | Encrypted |
| Backup Server | 1 | Critical | Encrypted + Wiped |
| Application Servers | 36 | High | Encrypted |
| Workstations | 120 | Medium | Encrypted |

### Root Cause Analysis

**Causa raiz:**
1. Falta de MFA en VPN
2. Reutilizacion de passwords
3. Monitoreo insuficiente de AD
4. Backups no aislados de la red

**Vulnerabilidades explotadas:**
- Credenciales debiles/reutilizadas
- Falta de segmentacion de red
- Backups accesibles desde red corporativa
- EDR en modo detect-only (no prevent)

---

## Acciones Tomadas

### Fase 1: Deteccion e Identificacion

- [x] Alerta recibida y confirmada
- [x] Equipo de IR activado
- [x] Scope inicial determinado
- [x] Management notificado

### Fase 2: Contencion

- [x] Desconexion de red afectada
- [x] VPN deshabilitada
- [x] Segmentacion de red critica
- [x] Preservacion de evidencia
- [x] Sistemas no afectados aislados

### Fase 3: Erradicacion

- [x] Identificacion de todos los sistemas comprometidos
- [x] Limpieza de C2 y backdoors
- [x] Password reset de todas las cuentas
- [x] Rebuild de Domain Controllers
- [x] Reimagen de sistemas afectados

### Fase 4: Recuperacion

- [x] Restauracion desde backups offline (3 semanas atras)
- [x] Rebuild de infraestructura critica
- [x] Validacion de integridad de datos
- [x] Restauracion gradual de servicios
- [x] Monitoreo intensivo

---

## Impacto del Negocio

### Cuantificacion

| Aspecto | Impacto |
|---------|---------|
| Downtime | 72 horas |
| Datos perdidos | 3 semanas de cambios |
| Costo de recuperacion | ~$500,000 |
| Perdida de productividad | ~$200,000 |
| Dano reputacional | Significativo |
| Rescate demandado | $2.5M (no pagado) |

### Servicios Afectados

- Email: 72 horas sin servicio
- ERP: 48 horas sin servicio
- File shares: 72 horas
- Sistemas de produccion: 48 horas

---

## Evidencia Recolectada

| Tipo | Descripcion | Hash | Ubicacion |
|------|-------------|------|-----------|
| Malware | LockBit binary | SHA256: f1e2... | /evidence/caso010/lockbit.zip |
| Malware | Cobalt Strike | SHA256: a0b1... | /evidence/caso010/beacon.zip |
| Memory | DC memory dump | SHA256: b2c3... | /evidence/caso010/dc_mem.raw |
| Disk | Forensic images (3 hosts) | Multiple | /evidence/caso010/disks/ |
| Logs | VPN logs | SHA256: c3d4... | /evidence/caso010/vpn.log |
| Logs | AD logs | SHA256: d4e5... | /evidence/caso010/ad_logs/ |
| Ransom note | Restore-My-Files.txt | SHA256: e5f6... | /evidence/caso010/note.txt |

---

## Mapeo MITRE ATT&CK

| Tactica | Tecnica | ID | Evidencia |
|---------|---------|-----|-----------|
| Initial Access | Valid Accounts: VPN | T1078.003 | Credenciales robadas |
| Execution | Command Line Interface | T1059.001 | PowerShell, cmd |
| Persistence | Create Account | T1136 | Cuentas de backup |
| Privilege Escalation | Golden Ticket | T1558.001 | Mimikatz |
| Defense Evasion | Disable Security Tools | T1562.001 | GMER para AV |
| Credential Access | OS Credential Dumping | T1003.001 | Mimikatz lsass |
| Discovery | Remote System Discovery | T1018 | AD enumeration |
| Lateral Movement | SMB/Windows Admin Shares | T1021.002 | PsExec |
| Collection | Data Staged | T1074 | Datos para exfil |
| Exfiltration | Exfil Over C2 | T1041 | 8GB exfiltrado |
| Impact | Data Encrypted for Impact | T1486 | LockBit encryption |
| Impact | Inhibit System Recovery | T1490 | Backup deletion |

---

## Lecciones Aprendidas

### Que funciono bien?

- Backups offline existian (aunque antiguos)
- Deteccion fue rapida una vez iniciado el cifrado
- Equipo de IR respondio efectivamente
- Decision de no pagar fue correcta

### Que se puede mejorar?

- MFA en VPN es critico
- Monitoreo de AD debe mejorar
- Backups deben estar aislados
- EDR debe estar en modo prevent
- Necesitamos deteccion de Cobalt Strike

### Recomendaciones

- [x] MFA obligatorio para VPN y acceso remoto
- [x] Implementar PAM para privileged accounts
- [x] Backups offline y air-gapped
- [x] EDR en modo prevent
- [ ] Implementar NDR (Network Detection & Response)
- [ ] Zero Trust Architecture
- [ ] Purple team exercises trimestrales
- [ ] Honey tokens para detectar AD recon
- [ ] Segmentacion de red granular

---

## Ransomware Analysis

### LockBit 3.0 Caracteristicas

```
Encryption:
- Algorithm: AES + RSA
- File extension: .lockbit
- Partial encryption for speed
- Multi-threaded

Evasion:
- Anti-debugging
- Anti-VM checks
- Process termination (AV, backup software)
- Shadow copy deletion

Additional:
- Wallpaper change
- Print ransom note to printers
- Self-delete after execution
```

### Ransom Note

```
All your important files have been encrypted!

Your files are safe! Only modified. (AES+RSA)

Any attempt to restore your files with third-party software
will be fatal for your files!

To decrypt files you need to obtain the private key.

HOW TO GET PRIVATE KEY:
1. Download TOR Browser: https://www.torproject.org
2. Go to: lockbitapt2d73krlbewgv27tquljgxr33xbwwsp6rkyieto7u4ncead.onion
3. Enter your Personal ID: [REDACTED]

WARNING:
- Do not rename encrypted files
- Do not try to decrypt using third party software
- You have 72 hours to contact us

---
LockBit 3.0 Ransomware
```

---

## Detection Queries

### Pre-Encryption Detection

```kql
// Suspicious AD Enumeration
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4662 // Object access
| where ObjectType contains "domainDNS"
| where SubjectUserName !in (known_admin_accounts)
| summarize count() by SubjectUserName, bin(TimeGenerated, 1h)
| where count_ > 50

// PsExec Lateral Movement
DeviceProcessEvents
| where FileName =~ "PSEXESVC.exe"
| project Timestamp, DeviceName, InitiatingProcessFileName, ProcessCommandLine
```

### Cobalt Strike Detection

```yaml
# Sigma rule for Cobalt Strike named pipes
title: Cobalt Strike Named Pipe
logsource:
    category: pipe_created
    product: windows
detection:
    selection:
        PipeName|startswith:
            - '\\MSSE-'
            - '\\postex_'
            - '\\status_'
    condition: selection
level: critical
```

---

## Referencias

- [[10-Incident-Response/02-Playbooks/Playbook-Ransomware|Playbook: Ransomware]]
- [[Labs/Nivel-3-Avanzado/Lab-029-Ransomware-Response|Lab: Ransomware Response]]
- [CISA: LockBit 3.0 Ransomware](https://www.cisa.gov/lockbit)
- [FBI: Ransomware Guide](https://www.fbi.gov/investigate/cyber)
