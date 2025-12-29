---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - windows
  - security
---

# Security Log de Windows

## Resumen

> [!abstract] En una frase
> El Security Log es el log mas importante de Windows para seguridad, registrando logins, accesos a objetos, cambios de politicas y otras actividades auditables.

---

## Habilitar Auditoria

### Via GUI

```
1. secpol.msc → Local Policies → Audit Policy
2. O gpedit.msc → Computer Config → Windows Settings → Security Settings → Advanced Audit Policy

Categorias principales:
- Account Logon
- Account Management
- Logon/Logoff
- Object Access
- Policy Change
- Privilege Use
- System
```

### Via PowerShell

```powershell
# Ver politica actual
auditpol /get /category:*

# Habilitar todo
auditpol /set /category:* /success:enable /failure:enable

# Solo logon events
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

---

## Categorias de Eventos

### Account Logon

```
4768 - Kerberos ticket (TGT) requested
4769 - Kerberos service ticket requested
4771 - Kerberos pre-authentication failed
4776 - NTLM authentication
```

### Logon/Logoff

```
4624 - Successful logon
4625 - Failed logon
4634 - Logoff
4647 - User initiated logoff
4648 - Logon with explicit credentials
4672 - Special privileges assigned
```

### Account Management

```
4720 - User account created
4722 - User account enabled
4723 - Password change attempt
4724 - Password reset attempt
4725 - User account disabled
4726 - User account deleted
4728 - Member added to security-enabled global group
4732 - Member added to security-enabled local group
4740 - Account locked out
```

### Object Access

```
4656 - Handle to object requested
4663 - Access to object
4670 - Permissions on object changed
5140 - Network share accessed
5145 - Network share object checked
```

### Process/System

```
4688 - Process created
4689 - Process terminated
7045 - Service installed (System log)
```

---

## Logon Types

| Tipo | Nombre | Descripcion |
|------|--------|-------------|
| 2 | Interactive | Login local (teclado) |
| 3 | Network | Acceso por red (SMB, etc.) |
| 4 | Batch | Tarea programada |
| 5 | Service | Inicio de servicio |
| 7 | Unlock | Desbloqueo de pantalla |
| 8 | NetworkCleartext | Login por red texto claro |
| 9 | NewCredentials | RunAs con /netonly |
| 10 | RemoteInteractive | RDP |
| 11 | CachedInteractive | Login con credenciales cacheadas |

---

## Analizar con PowerShell

### Logins Exitosos

```powershell
# Todos los logins exitosos
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
    Select-Object TimeCreated, @{N='User';E={$_.Properties[5].Value}},
                  @{N='LogonType';E={$_.Properties[8].Value}},
                  @{N='SourceIP';E={$_.Properties[18].Value}}

# Solo RDP (tipo 10)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
    Where-Object {$_.Properties[8].Value -eq 10}
```

### Logins Fallidos

```powershell
# Todos los fallos
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
    Select-Object TimeCreated, @{N='User';E={$_.Properties[5].Value}},
                  @{N='SourceIP';E={$_.Properties[19].Value}},
                  @{N='Reason';E={$_.Properties[8].Value}}

# Contar por IP
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
    Group-Object {$_.Properties[19].Value} |
    Sort-Object Count -Descending |
    Select-Object Name, Count -First 10
```

### Cambios de Cuenta

```powershell
# Usuarios creados
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720}

# Usuarios agregados a grupos
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4728,4732} |
    Select-Object TimeCreated, @{N='User';E={$_.Properties[0].Value}},
                  @{N='Group';E={$_.Properties[2].Value}}
```

### Procesos Creados

```powershell
# Requiere audit policy habilitada
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688} |
    Select-Object TimeCreated, @{N='NewProcess';E={$_.Properties[5].Value}},
                  @{N='ParentProcess';E={$_.Properties[13].Value}},
                  @{N='User';E={$_.Properties[1].Value}}
```

---

## Status Codes (4625)

| SubStatus | Significado |
|-----------|-------------|
| 0xC0000064 | Usuario no existe |
| 0xC000006A | Password incorrecto |
| 0xC0000072 | Cuenta deshabilitada |
| 0xC0000234 | Cuenta bloqueada |
| 0xC0000193 | Cuenta expirada |
| 0xC0000071 | Password expirado |

---

## Relevancia SOC

### Detectar Brute Force

```powershell
# Mas de 5 fallos en 10 minutos desde misma IP
$timespan = (Get-Date).AddMinutes(-10)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=$timespan} |
    Group-Object {$_.Properties[19].Value} |
    Where-Object {$_.Count -gt 5} |
    Select-Object Name, Count
```

### Detectar Lateral Movement

```powershell
# Logins tipo 3 (network) de cuentas de usuario (no servicio)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
    Where-Object {
        $_.Properties[8].Value -eq 3 -and
        $_.Properties[5].Value -notlike "*$"
    } | Select-Object TimeCreated, @{N='User';E={$_.Properties[5].Value}},
                      @{N='SourceIP';E={$_.Properties[18].Value}}
```

### Detectar Privileged Logons

```powershell
# Logins con privilegios especiales (4672)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4672} |
    Select-Object TimeCreated, @{N='User';E={$_.Properties[1].Value}}
```

### Detectar Account Changes

```powershell
# Cambios sospechosos de cuentas
Get-WinEvent -FilterHashtable @{
    LogName='Security';
    Id=4720,4722,4724,4725,4726,4728,4732
} | Select-Object TimeCreated, Id, Message
```

### Timeline

```powershell
# Actividad de usuario especifico
$user = "sospechoso"
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625,4634,4672} |
    Where-Object {$_.Properties[5].Value -eq $user -or $_.Properties[1].Value -eq $user} |
    Sort-Object TimeCreated |
    Select-Object TimeCreated, Id, @{N='Detail';E={$_.Message.Split("`n")[0]}}
```

---

## Preguntas de Repaso

1. **Que diferencia hay entre 4624 y 4625?**
2. **Que significa Logon Type 10?**
3. **Como detectas intentos de brute force en Security log?**

