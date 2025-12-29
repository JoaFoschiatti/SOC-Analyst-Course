---
created: 2025-01-01
type: lab
level: 2
lab-number: 13
estimated-time: 60min
status: not-started
tags:
  - lab
  - logs
  - windows
  - event-viewer
---

# Lab 013: Analisis de Logs Windows

## Objetivo

Analizar eventos de seguridad de Windows para detectar actividad maliciosa.

---

## Prerequisitos

- VM Windows con Event Viewer
- PowerShell
- Logs de ejemplo o actividad generada

---

## Parte 1: Event IDs Criticos

### Referencia rapida

```
AUTENTICACION:
4624 - Logon exitoso
4625 - Logon fallido
4634 - Logoff
4647 - User initiated logoff
4648 - Logon with explicit credentials

CUENTAS:
4720 - Account created
4722 - Account enabled
4723 - Password change attempt
4724 - Password reset attempt
4725 - Account disabled
4726 - Account deleted
4732 - Member added to security group

PROCESOS:
4688 - Process creation
4689 - Process termination

SERVICIOS:
7034 - Service crashed
7035 - Service control
7036 - Service state change
7045 - Service installed

SYSTEM:
1102 - Audit log cleared
4616 - System time changed
```

---

## Parte 2: PowerShell para Logs

### Ejercicio 2.1: Queries basicas

```powershell
# Ver eventos de Security
Get-WinEvent -LogName Security -MaxEvents 10

# Filtrar por Event ID
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    ID=4625
} -MaxEvents 100

# Eventos de un rango de tiempo
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    StartTime=(Get-Date).AddHours(-1)
}
```

### Ejercicio 2.2: Formato de salida

```powershell
# Tabla legible
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4624} -MaxEvents 10 |
    Format-Table TimeCreated, Id, Message -Wrap

# Exportar a CSV
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4624} -MaxEvents 100 |
    Select-Object TimeCreated, Id, @{N='User';E={$_.Properties[5].Value}} |
    Export-Csv logons.csv -NoTypeInformation
```

### Tarea

1. Lista los ultimos 20 eventos de logon exitoso
2. Lista los ultimos 20 eventos de logon fallido
3. Exporta ambos a CSV

---

## Parte 3: Detectar Brute Force

### Ejercicio 3.1: Logons fallidos excesivos

```powershell
# Contar 4625 por cuenta
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4625} -MaxEvents 1000 |
    ForEach-Object {
        [PSCustomObject]@{
            Time = $_.TimeCreated
            Account = $_.Properties[5].Value
            SourceIP = $_.Properties[19].Value
            FailureReason = $_.Properties[8].Value
        }
    } | Group-Object Account | Sort-Object Count -Descending
```

### Ejercicio 3.2: Alertar si supera threshold

```powershell
$threshold = 10
$timeWindow = (Get-Date).AddMinutes(-30)

$failedLogons = Get-WinEvent -FilterHashtable @{
    LogName='Security'
    ID=4625
    StartTime=$timeWindow
} -ErrorAction SilentlyContinue |
    Group-Object {$_.Properties[5].Value} |
    Where-Object {$_.Count -gt $threshold}

if ($failedLogons) {
    foreach ($account in $failedLogons) {
        Write-Host "ALERT: $($account.Name) - $($account.Count) failed logons" -ForegroundColor Red
    }
}
```

### Tarea

1. Busca cuentas con mas de 5 logons fallidos
2. Identifica la IP origen de los intentos
3. Determina si es ataque o usuario olvidando password

---

## Parte 4: Detectar Lateral Movement

### Ejercicio 4.1: Logons Type 3 y 10

```powershell
# Type 3 = Network logon
# Type 10 = RemoteInteractive (RDP)

Get-WinEvent -FilterHashtable @{LogName='Security';ID=4624} -MaxEvents 500 |
    ForEach-Object {
        $logonType = $_.Properties[8].Value
        if ($logonType -eq 3 -or $logonType -eq 10) {
            [PSCustomObject]@{
                Time = $_.TimeCreated
                User = $_.Properties[5].Value
                LogonType = $logonType
                SourceIP = $_.Properties[18].Value
                SourceHost = $_.Properties[11].Value
            }
        }
    } | Format-Table
```

### Ejercicio 4.2: RDP entre workstations

```powershell
# Buscar RDP (Type 10) desde subredes internas
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4624} |
    Where-Object {$_.Properties[8].Value -eq 10} |
    ForEach-Object {
        [PSCustomObject]@{
            Time = $_.TimeCreated
            User = $_.Properties[5].Value
            SourceIP = $_.Properties[18].Value
        }
    } | Where-Object {$_.SourceIP -like "10.*" -or $_.SourceIP -like "192.168.*"}
```

### Tarea

1. Lista todos los logons Type 10 (RDP)
2. Identifica logons desde IPs internas
3. Hay patrones inusuales?

---

## Parte 5: Detectar Persistence

### Ejercicio 5.1: Servicios nuevos

```powershell
# Event 7045 - Nuevo servicio instalado
Get-WinEvent -FilterHashtable @{LogName='System';ID=7045} |
    ForEach-Object {
        [PSCustomObject]@{
            Time = $_.TimeCreated
            ServiceName = $_.Properties[0].Value
            ServicePath = $_.Properties[1].Value
            ServiceType = $_.Properties[2].Value
            StartType = $_.Properties[3].Value
            Account = $_.Properties[4].Value
        }
    } | Format-Table -Wrap
```

### Ejercicio 5.2: Scheduled Tasks

```powershell
# Event 4698 - Task created
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4698} -ErrorAction SilentlyContinue |
    ForEach-Object {
        [PSCustomObject]@{
            Time = $_.TimeCreated
            TaskName = $_.Properties[4].Value
            Creator = $_.Properties[1].Value
        }
    }
```

### Tarea

1. Lista servicios instalados en ultima semana
2. Busca servicios con paths sospechosos
3. Identifica tareas programadas recientes

---

## Parte 6: Detectar Defense Evasion

### Ejercicio 6.1: Log clearing

```powershell
# Event 1102 - Security log cleared
Get-WinEvent -FilterHashtable @{LogName='Security';ID=1102} -ErrorAction SilentlyContinue |
    ForEach-Object {
        [PSCustomObject]@{
            Time = $_.TimeCreated
            ClearedBy = $_.Properties[1].Value
        }
    }

# Event 104 - System log cleared
Get-WinEvent -FilterHashtable @{LogName='System';ID=104} -ErrorAction SilentlyContinue
```

### Ejercicio 6.2: PowerShell Logging

```powershell
# Script block logging (Event 4104)
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational';ID=4104} -MaxEvents 50 |
    ForEach-Object {
        [PSCustomObject]@{
            Time = $_.TimeCreated
            ScriptBlock = $_.Properties[2].Value.Substring(0, [Math]::Min(200, $_.Properties[2].Value.Length))
        }
    } | Format-Table -Wrap
```

### Tarea

1. Verifica si logs fueron limpiados recientemente
2. Busca PowerShell con comandos encoded
3. Identifica scripts sospechosos

---

## Parte 7: Timeline de Incidente

### Ejercicio 7.1: Construir timeline

```powershell
# Correlacionar multiples event IDs
$eventIDs = @(4624,4625,4688,4698,7045)
$startTime = (Get-Date).AddDays(-1)

$events = foreach ($id in $eventIDs) {
    Get-WinEvent -FilterHashtable @{
        LogName='Security','System'
        ID=$id
        StartTime=$startTime
    } -ErrorAction SilentlyContinue
}

$events | Sort-Object TimeCreated |
    Select-Object TimeCreated, Id, LogName, Message |
    Export-Csv timeline.csv -NoTypeInformation
```

### Tarea

1. Crea timeline de las ultimas 24 horas
2. Identifica cadena de eventos relacionados
3. Documenta hallazgos

---

## Ejercicio Final: Investigacion

### Scenario

Alerta: "Possible brute force followed by successful logon"

```
Investiga:
1. Cuantos intentos fallidos hubo?
2. Desde que IP(s)?
3. Que cuenta fue atacada?
4. Hubo logon exitoso despues?
5. Que actividad hubo post-logon?
```

### Reporte

```markdown
# Windows Log Analysis Report

## Alert
[Descripcion de la alerta]

## Investigation

### Failed Logons (4625)
- Count: X
- Target Account: [account]
- Source IPs: [list]
- Time Range: [start] - [end]

### Successful Logon (4624)
- Time: [timestamp]
- Logon Type: [type]
- Source IP: [ip]

### Post-Logon Activity
- Process Created (4688): [list]
- Services Installed (7045): [list]
- Tasks Created (4698): [list]

## Timeline
[Secuencia de eventos]

## Conclusion
[Assessment]

## Recommended Actions
[acciones]
```

---

## Verificacion

Responde:
1. Que Event ID indica logon fallido?
2. Como diferencias RDP de network logon?
3. Que evento indica que se limpiaron logs?
4. Como detectas lateral movement en logs?
