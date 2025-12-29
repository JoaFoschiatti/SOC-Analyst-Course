---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 12
status: not-started
difficulty: beginner
tags:
  - concepto
  - windows
  - powershell
  - comandos
---

# Comandos PowerShell para SOC

## Resumen

> [!abstract] En una frase
> Comandos PowerShell esenciales para investigacion de sistemas, analisis de red, y respuesta a incidentes en Windows.

---

## Sistema

### Informacion General

```powershell
# Info del sistema
Get-ComputerInfo
Get-ComputerInfo | Select-Object OsName, OsVersion, WindowsProductName

# Hostname
$env:COMPUTERNAME
hostname

# Usuario actual
$env:USERNAME
whoami
[System.Security.Principal.WindowsIdentity]::GetCurrent().Name

# Uptime
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime

# Usuarios conectados
query user
Get-CimInstance Win32_LoggedOnUser
```

### Procesos

```powershell
# Todos los procesos
Get-Process

# Con detalles
Get-Process | Select-Object Name, Id, CPU, WorkingSet, Path

# Proceso especifico
Get-Process -Name chrome
Get-Process -Id 1234

# Procesos con conexiones de red
Get-NetTCPConnection | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess

# Path del ejecutable
Get-Process | Where-Object {$_.Path} | Select-Object Name, Path

# Procesos por usuario
Get-Process -IncludeUserName | Select-Object Name, UserName

# Matar proceso
Stop-Process -Name notepad
Stop-Process -Id 1234 -Force

# Procesos hijo de un proceso
Get-CimInstance Win32_Process | Where-Object {$_.ParentProcessId -eq 1234}
```

### Servicios

```powershell
# Todos los servicios
Get-Service

# Solo corriendo
Get-Service | Where-Object {$_.Status -eq "Running"}

# Servicio especifico
Get-Service -Name "wuauserv"

# Con detalles
Get-CimInstance Win32_Service | Select-Object Name, State, StartMode, PathName

# Iniciar/Detener
Start-Service -Name "ServiceName"
Stop-Service -Name "ServiceName"
Restart-Service -Name "ServiceName"

# Buscar por path (IOC hunting)
Get-CimInstance Win32_Service | Where-Object {$_.PathName -like "*temp*"}
```

---

## Red

### Configuracion

```powershell
# Interfaces de red
Get-NetAdapter
Get-NetAdapter | Select-Object Name, Status, MacAddress

# Configuracion IP
Get-NetIPAddress
Get-NetIPConfiguration

# DNS
Get-DnsClientServerAddress
```

### Conexiones

```powershell
# Conexiones TCP
Get-NetTCPConnection

# Solo establecidas
Get-NetTCPConnection -State Established

# Con proceso
Get-NetTCPConnection | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, @{Name="Process";Expression={(Get-Process -Id $_.OwningProcess).Name}}

# Puerto especifico
Get-NetTCPConnection -LocalPort 445
Get-NetTCPConnection -RemotePort 4444

# Conexiones UDP
Get-NetUDPEndpoint

# Escuchando (listening)
Get-NetTCPConnection -State Listen
```

### Firewall

```powershell
# Estado del firewall
Get-NetFirewallProfile

# Reglas activas
Get-NetFirewallRule | Where-Object {$_.Enabled -eq $true}

# Reglas de entrada
Get-NetFirewallRule -Direction Inbound | Select-Object Name, Enabled, Action
```

---

## Usuarios y Grupos

```powershell
# Usuarios locales
Get-LocalUser
Get-LocalUser | Select-Object Name, Enabled, LastLogon

# Usuario especifico
Get-LocalUser -Name Administrator

# Grupos locales
Get-LocalGroup

# Miembros de un grupo
Get-LocalGroupMember -Group "Administrators"

# Crear usuario
New-LocalUser -Name "nuevo" -Password (ConvertTo-SecureString "Password123!" -AsPlainText -Force)

# Agregar a grupo
Add-LocalGroupMember -Group "Administrators" -Member "nuevo"

# Deshabilitar usuario
Disable-LocalUser -Name "comprometido"
```

---

## Archivos

### Busqueda

```powershell
# Buscar por nombre
Get-ChildItem -Path C:\ -Recurse -Filter "*.exe" -ErrorAction SilentlyContinue

# Archivos modificados recientemente
Get-ChildItem -Path C:\Users -Recurse | Where-Object {$_.LastWriteTime -gt (Get-Date).AddDays(-1)}

# Archivos grandes
Get-ChildItem -Path C:\ -Recurse | Where-Object {$_.Length -gt 100MB}

# Archivos ocultos
Get-ChildItem -Path C:\Users -Hidden -Recurse

# Buscar contenido
Select-String -Path "C:\*.txt" -Pattern "password"
Get-ChildItem -Recurse *.log | Select-String "error"
```

### Hashes

```powershell
# Hash de archivo
Get-FileHash archivo.exe
Get-FileHash archivo.exe -Algorithm MD5
Get-FileHash archivo.exe -Algorithm SHA256

# Hash de multiples archivos
Get-ChildItem *.exe | Get-FileHash

# Comparar hash
(Get-FileHash archivo.exe).Hash -eq "ABC123..."
```

### Streams Alternativos (ADS)

```powershell
# Ver streams
Get-Item archivo.txt -Stream *

# Leer stream
Get-Content archivo.txt -Stream "hidden"

# Buscar archivos con ADS
Get-ChildItem -Recurse | ForEach-Object { Get-Item $_.FullName -Stream * } | Where-Object {$_.Stream -ne ':$DATA'}
```

---

## Registry

```powershell
# Navegar registry
Set-Location HKLM:\SOFTWARE
Get-ChildItem

# Leer valor
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"

# Buscar en registry
Get-ChildItem -Path HKLM:\SOFTWARE -Recurse | Where-Object {$_.Name -like "*malware*"}

# Programas de inicio (persistencia)
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"
```

---

## Event Logs

```powershell
# Logs disponibles
Get-EventLog -List
Get-WinEvent -ListLog *

# Eventos de seguridad
Get-EventLog -LogName Security -Newest 100
Get-WinEvent -LogName Security -MaxEvents 100

# Eventos especificos
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 10

# Logins exitosos (4624)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
    Select-Object TimeCreated, Message -First 10

# Logins fallidos (4625)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
    Select-Object TimeCreated, Message -First 10

# Por rango de tiempo
$start = (Get-Date).AddDays(-1)
$end = Get-Date
Get-WinEvent -FilterHashtable @{LogName='Security'; StartTime=$start; EndTime=$end}
```

---

## Relevancia SOC

### Script de Triaje Rapido

```powershell
# Recolectar info rapida
Write-Host "=== SYSTEM INFO ===" -ForegroundColor Green
Get-ComputerInfo | Select-Object OsName, OsVersion, CsName

Write-Host "`n=== LOGGED USERS ===" -ForegroundColor Green
query user

Write-Host "`n=== NETWORK CONNECTIONS ===" -ForegroundColor Green
Get-NetTCPConnection -State Established |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess

Write-Host "`n=== SUSPICIOUS PROCESSES ===" -ForegroundColor Green
Get-Process | Where-Object {$_.Path -like "*temp*" -or $_.Path -like "*appdata*"} |
    Select-Object Name, Id, Path

Write-Host "`n=== RUN KEYS ===" -ForegroundColor Green
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue
```

### Buscar IOCs

```powershell
# Conexiones a IP sospechosa
Get-NetTCPConnection | Where-Object {$_.RemoteAddress -eq "10.0.0.1"}

# Proceso por hash
Get-Process | ForEach-Object {
    if ($_.Path) {
        $hash = (Get-FileHash $_.Path -ErrorAction SilentlyContinue).Hash
        if ($hash -eq "HASH_MALICIOSO") {
            Write-Host "ENCONTRADO: $($_.Name) - $($_.Path)"
        }
    }
}

# Servicios sospechosos
Get-CimInstance Win32_Service | Where-Object {
    $_.PathName -like "*temp*" -or
    $_.PathName -like "*appdata*" -or
    $_.PathName -like "*.bat*"
}
```

---

## Preguntas de Repaso

1. **Como ves conexiones de red con el proceso asociado?**
2. **Como calculas el hash de un archivo?**
3. **Como buscas en los Event Logs por ID de evento?**

