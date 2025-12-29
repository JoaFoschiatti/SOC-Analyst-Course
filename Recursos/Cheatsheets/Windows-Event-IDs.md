---
type: cheatsheet
tags:
  - cheatsheet
  - windows
  - logs
  - eventos
---

# Windows Event IDs - Referencia SOC

## Event IDs Criticos

### Autenticacion

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| **4624** | Login exitoso | Alta - Ver tipo de logon |
| **4625** | Login fallido | Alta - Detectar brute force |
| **4634** | Logoff | Media |
| **4647** | User initiated logoff | Media |
| **4648** | Login con credenciales explicitas | Alta - RunAs |
| **4672** | Privilegios especiales asignados | Alta - Admin logon |

### Logon Types (4624)

| Tipo | Nombre | Descripcion |
|------|--------|-------------|
| 2 | Interactive | Local keyboard/screen |
| 3 | Network | Acceso desde red (shares) |
| 4 | Batch | Scheduled task |
| 5 | Service | Service startup |
| 7 | Unlock | Workstation unlock |
| 8 | NetworkCleartext | HTTP Basic auth |
| 9 | NewCredentials | RunAs /netonly |
| 10 | RemoteInteractive | RDP |
| 11 | CachedInteractive | Cached domain creds |

---

### Gestion de Cuentas

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| **4720** | Cuenta de usuario creada | Alta |
| **4722** | Cuenta habilitada | Media |
| **4723** | Intento cambio de password | Alta |
| **4724** | Intento reset de password | Alta |
| **4725** | Cuenta deshabilitada | Media |
| **4726** | Cuenta eliminada | Alta |
| **4728** | Miembro añadido a grupo global | Alta |
| **4732** | Miembro añadido a grupo local | Alta |
| **4756** | Miembro añadido a grupo universal | Alta |

---

### Procesos

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| **4688** | Nuevo proceso creado | Alta - Requiere audit |
| **4689** | Proceso terminado | Media |

> [!tip] Habilitar logging de procesos
> ```
> gpedit.msc →
> Computer Configuration →
> Windows Settings →
> Security Settings →
> Advanced Audit Policy Configuration →
> Detailed Tracking →
> Audit Process Creation: Success
> ```

---

### Servicios

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| **7034** | Service crashed | Media |
| **7035** | Service control sent | Media |
| **7036** | Service started/stopped | Media |
| **7040** | Service start type changed | Alta |
| **7045** | New service installed | Alta |

---

### Scheduled Tasks

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| **4698** | Scheduled task created | Alta |
| **4699** | Scheduled task deleted | Media |
| **4700** | Scheduled task enabled | Media |
| **4701** | Scheduled task disabled | Media |
| **4702** | Scheduled task updated | Alta |

---

### PowerShell

| Event ID | Log | Descripcion |
|----------|-----|-------------|
| **4103** | PowerShell/Operational | Module logging |
| **4104** | PowerShell/Operational | Script block logging |

> [!warning] Importante
> PowerShell logging debe estar habilitado. Es critico para detectar ataques.

---

### Windows Defender

| Event ID | Descripcion |
|----------|-------------|
| **1116** | Malware detectado |
| **1117** | Accion tomada contra malware |
| **5001** | Real-time protection deshabilitado |

---

### RDP

| Event ID | Log | Descripcion |
|----------|-----|-------------|
| **21** | TerminalServices-LocalSessionManager | Session logon successful |
| **22** | TerminalServices-LocalSessionManager | Shell start |
| **23** | TerminalServices-LocalSessionManager | Session logoff |
| **24** | TerminalServices-LocalSessionManager | Session disconnect |
| **25** | TerminalServices-LocalSessionManager | Session reconnect |

---

### Firewall

| Event ID | Descripcion |
|----------|-------------|
| **5152** | Packet dropped |
| **5156** | Connection allowed |
| **5157** | Connection blocked |

---

## Sysmon Event IDs

Si tienes Sysmon instalado (recomendado):

| Event ID | Descripcion |
|----------|-------------|
| **1** | Process Create |
| **2** | File creation time changed |
| **3** | Network connection |
| **5** | Process terminated |
| **6** | Driver loaded |
| **7** | Image loaded (DLL) |
| **8** | CreateRemoteThread |
| **10** | Process access |
| **11** | File create |
| **12** | Registry object added/deleted |
| **13** | Registry value set |
| **15** | Alternate data stream |
| **22** | DNS query |

---

## Queries PowerShell

```powershell
# Logons fallidos ultimas 24h
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
    StartTime=(Get-Date).AddDays(-1)
}

# Nuevas cuentas creadas
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4720
}

# Procesos creados
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4688
}

# PowerShell scripts ejecutados
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4104
}
```

---

## Queries Splunk

```spl
# Logons fallidos
index=windows EventCode=4625

# Brute force (>5 intentos en 5 min)
index=windows EventCode=4625
| stats count by src_ip, user
| where count > 5

# Nuevos servicios
index=windows EventCode=7045

# PowerShell sospechoso
index=windows EventCode=4104
| search ScriptBlockText="*download*" OR
         ScriptBlockText="*invoke-expression*"
```

---

## Detecciones Comunes

### Brute Force

```
Multiples 4625 → seguido de 4624
Del mismo origen, mismo usuario
```

### Lateral Movement

```
4648 (explicit creds) desde workstation
4624 tipo 3 o 10 a otros sistemas
```

### Persistence

```
7045 (nuevo servicio)
4698 (nueva scheduled task)
4688 con reg.exe modificando Run keys
```

### Privilege Escalation

```
4672 para usuario no-admin
4728/4732 añadiendo a grupos privilegiados
```

---

## Recursos

- [Microsoft Security Auditing](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [Ultimate Windows Security](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/)
- [SANS Windows Logging Cheat Sheet](https://www.sans.org/posters/windows-auditing-poster/)
