---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 7
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - windows
  - event-ids
---

# Event IDs Criticos de Windows

## Resumen

> [!abstract] En una frase
> Conocer los Event IDs criticos permite detectar rapidamente actividad maliciosa como logins sospechosos, escalacion de privilegios y ejecucion de codigo.

---

## Referencia Rapida

### Top 10 para SOC

| Event ID | Log | Descripcion |
|----------|-----|-------------|
| **4624** | Security | Login exitoso |
| **4625** | Security | Login fallido |
| **4672** | Security | Privilegios especiales asignados |
| **4688** | Security | Proceso creado |
| **4720** | Security | Usuario creado |
| **4732** | Security | Usuario agregado a grupo |
| **7045** | System | Servicio instalado |
| **1102** | Security | Log limpiado |
| **4104** | PowerShell | Script block logging |
| **1** | Sysmon | Proceso creado (detallado) |

---

## Autenticacion

### Logins

```
4624 - Logon exitoso
      └─ Incluye: Usuario, LogonType, IP origen
      └─ Critico para tracking de accesos

4625 - Logon fallido
      └─ Incluye: Usuario intentado, IP, razon de fallo
      └─ Detectar brute force

4634 - Logoff
      └─ Fin de sesion

4647 - User-initiated logoff
      └─ Usuario cerro sesion manualmente

4648 - Logon con credenciales explicitas
      └─ runas, PSExec, etc.
      └─ Sospechoso si no es admin

4672 - Special privileges assigned
      └─ Login con privilegios de admin
      └─ Siempre revisar quien y cuando
```

### Kerberos

```
4768 - TGT requested
      └─ Ticket inicial de Kerberos
      └─ Normal en DC

4769 - Service ticket requested
      └─ Acceso a servicio
      └─ Muchos de un usuario = Kerberoasting?

4771 - Kerberos pre-auth failed
      └─ Password incorrecto via Kerberos
```

### NTLM

```
4776 - Credential validation
      └─ Autenticacion NTLM
      └─ Pass-the-hash si inesperado
```

---

## Gestion de Cuentas

### Usuarios

```
4720 - User created
      └─ Nuevo usuario creado
      └─ Alertar si no autorizado

4722 - User enabled
4725 - User disabled
4726 - User deleted

4723 - Password change by user
4724 - Password reset by admin
      └─ Revisar si admin legitimo

4740 - Account locked out
      └─ Puede indicar brute force
```

### Grupos

```
4728 - User added to global group
4732 - User added to local group
      └─ CRITICO: agregado a Administrators
      └─ Escalacion de privilegios

4756 - User added to universal group
4733 - User removed from local group
```

---

## Procesos y Ejecucion

### Process Creation

```
4688 - Process created (Security)
      └─ Requiere audit policy
      └─ Incluye command line si habilitado
      └─ Buscar: powershell, cmd, wscript, cscript

Sysmon Event 1 - Process created (mas detallado)
      └─ Hash, parent process, command line
      └─ Mejor que 4688 nativo
```

### Services

```
7045 - Service installed (System log)
      └─ Persistencia comun
      └─ Revisar servicios no estandar
      └─ Alertar si desde temp/user folders

7034 - Service crashed unexpectedly
7040 - Service start type changed
```

---

## Scheduled Tasks

```
4698 - Scheduled task created
4699 - Scheduled task deleted
4700 - Scheduled task enabled
4702 - Scheduled task updated

Task Scheduler Operational:
106 - Task registered
140 - Task updated
141 - Task removed
200 - Task executed
```

---

## Object Access

```
4656 - Handle to object requested
4663 - Object access (file, registry, etc.)
      └─ Requiere SACL configurado
      └─ Muy verboso

5140 - Network share accessed
      └─ Quien accede a shares
      └─ Lateral movement

5145 - Network share object checked
      └─ Acceso a archivo en share
```

---

## Policy y Auditoria

```
4719 - Audit policy changed
      └─ Atacante deshabilitando auditoria?

4739 - Domain policy changed
4670 - Permissions on object changed

1102 - Security log cleared
      └─ MUY SOSPECHOSO
      └─ Atacante borrando huellas
      └─ Siempre alertar
```

---

## PowerShell

```
4103 - Module logging
      └─ Comandos ejecutados

4104 - Script block logging
      └─ Contenido de scripts
      └─ Detectar obfuscation

4105 - Script started
4106 - Script stopped
```

---

## Remote Desktop

```
Security:
4624 tipo 10 - RDP login exitoso
4625 tipo 10 - RDP login fallido

TerminalServices-LocalSessionManager/Operational:
21 - Session logon succeeded
22 - Shell start notification
23 - Session logoff succeeded
24 - Session disconnect
25 - Session reconnect
```

---

## Firewall

```
Windows Firewall:
5156 - Connection allowed
5157 - Connection blocked
5158 - Bind allowed
5159 - Bind blocked

2004 - Rule added
2005 - Rule changed
2006 - Rule deleted
```

---

## Sysmon (Si instalado)

```
1  - Process creation
2  - File creation time changed
3  - Network connection
6  - Driver loaded
7  - Image loaded (DLL)
8  - CreateRemoteThread
10 - Process access
11 - File created
12 - Registry object added/deleted
13 - Registry value set
15 - FileCreateStreamHash (ADS)
22 - DNS query
```

---

## Queries de Deteccion

### Brute Force

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} |
    Group-Object {$_.Properties[19].Value} |
    Where-Object {$_.Count -gt 10}
```

### Privileged Logins

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4672} |
    Select-Object TimeCreated, @{N='User';E={$_.Properties[1].Value}}
```

### New Services

```powershell
Get-WinEvent -FilterHashtable @{LogName='System';Id=7045} |
    Select-Object TimeCreated, @{N='Service';E={$_.Properties[0].Value}},
                  @{N='Path';E={$_.Properties[1].Value}}
```

### Log Cleared

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=1102}
```

---

## MITRE ATT&CK Mapping

| Event ID | Tecnica MITRE |
|----------|---------------|
| 4624 (tipo 10) | T1021.001 Remote Desktop |
| 4625 multiples | T1110 Brute Force |
| 4648 | T1078 Valid Accounts |
| 4688/Sysmon 1 | T1059 Command Execution |
| 4720 | T1136 Create Account |
| 4732 (Admins) | T1098 Account Manipulation |
| 7045 | T1543.003 Windows Service |
| 1102 | T1070.001 Clear Logs |

---

## Preguntas de Repaso

1. **Que Event ID indica que alguien limpio el Security log?**
2. **Cual es el Event ID para creacion de usuarios?**
3. **Como detectas instalacion de servicios nuevos?**

