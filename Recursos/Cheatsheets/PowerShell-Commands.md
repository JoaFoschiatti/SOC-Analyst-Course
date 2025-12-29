---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - powershell
  - windows
---

# PowerShell Commands Cheatsheet

## Basicos

```powershell
Get-Help command            # Ayuda
Get-Command *process*       # Buscar comandos
Get-Alias                   # Ver aliases
$PSVersionTable             # Version de PS
Get-ExecutionPolicy         # Ver policy
Set-ExecutionPolicy Bypass  # Cambiar policy
```

## Navegacion

```powershell
Get-Location                # pwd
Set-Location C:\Users       # cd
Get-ChildItem               # ls / dir
Get-ChildItem -Recurse      # ls -R
Get-ChildItem -Hidden       # Archivos ocultos
```

## Archivos

```powershell
Get-Content file.txt                    # cat
Get-Content file.txt | Select -First 10 # head
Get-Content file.txt | Select -Last 10  # tail
Get-Content file.txt -Wait              # tail -f
Select-String "pattern" file.txt        # grep
Copy-Item src dest                      # cp
Move-Item src dest                      # mv
Remove-Item file                        # rm
New-Item -ItemType File file.txt        # touch
```

## Procesos

```powershell
Get-Process                             # Lista procesos
Get-Process -Name notepad               # Por nombre
Get-Process | Where CPU -gt 10          # Filtrar
Stop-Process -Name notepad              # Matar
Stop-Process -Id 1234                   # Matar por PID
Start-Process notepad                   # Iniciar

# Con detalles
Get-Process | Select Name, Id, Path, CommandLine
Get-CimInstance Win32_Process | Select Name, ProcessId, ParentProcessId, CommandLine
```

## Servicios

```powershell
Get-Service                             # Lista servicios
Get-Service -Name wuauserv              # Por nombre
Get-Service | Where Status -eq Running  # Solo running
Start-Service name                      # Iniciar
Stop-Service name                       # Detener
Restart-Service name                    # Reiniciar
```

## Red

```powershell
Get-NetIPAddress                        # IPs
Get-NetIPConfiguration                  # Config completa
Get-NetRoute                            # Tabla de ruteo
Get-NetTCPConnection                    # Conexiones TCP
Get-NetTCPConnection -State Established # Solo established
Get-DnsClientCache                      # Cache DNS
Resolve-DnsName domain.com              # Lookup DNS
Test-NetConnection host -Port 80        # Test puerto
```

## Usuarios y Grupos

```powershell
Get-LocalUser                           # Usuarios locales
Get-LocalGroup                          # Grupos locales
Get-LocalGroupMember Administrators     # Miembros de grupo
New-LocalUser -Name user                # Crear usuario
Add-LocalGroupMember -Group "Administrators" -Member user
```

## Event Logs

```powershell
Get-EventLog -LogName Security -Newest 100
Get-EventLog -LogName Security -InstanceId 4624

Get-WinEvent -LogName Security -MaxEvents 100
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4625}
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4625} |
    Select TimeCreated, @{N='User';E={$_.Properties[5].Value}}
```

## Registry

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
Get-ChildItem "HKLM:\SOFTWARE" -Recurse | Where Name -like "*run*"
Set-ItemProperty -Path "HKCU:\..." -Name "key" -Value "value"
New-ItemProperty -Path "HKCU:\..." -Name "key" -Value "value"
Remove-ItemProperty -Path "HKCU:\..." -Name "key"
```

## Scheduled Tasks

```powershell
Get-ScheduledTask                       # Lista tasks
Get-ScheduledTask | Where State -eq Ready
Get-ScheduledTaskInfo -TaskName "name"
Register-ScheduledTask                  # Crear
Unregister-ScheduledTask -TaskName "name"
```

## Hashes

```powershell
Get-FileHash file.exe                   # SHA256 default
Get-FileHash file.exe -Algorithm MD5    # MD5
Get-FileHash file.exe -Algorithm SHA1   # SHA1
Get-ChildItem *.exe | Get-FileHash      # Multiple files
```

## Sistema

```powershell
Get-ComputerInfo                        # Info del sistema
Get-CimInstance Win32_OperatingSystem   # Info OS
Get-Disk                                # Discos
Get-Volume                              # Volumenes
Get-PSDrive                             # Drives PS
systeminfo                              # Info detallada
```

## Active Directory

```powershell
# Requiere RSAT
Get-ADUser -Filter *
Get-ADUser username -Properties *
Get-ADGroup -Filter *
Get-ADGroupMember "Domain Admins"
Get-ADComputer -Filter *
Search-ADAccount -LockedOut
Unlock-ADAccount -Identity username
```

## Remote

```powershell
Enter-PSSession -ComputerName server    # Sesion remota
Invoke-Command -ComputerName server -ScriptBlock { commands }
New-PSSession -ComputerName server
```

## Formateo y Export

```powershell
| Format-Table                          # Tabla
| Format-List                           # Lista
| Out-File file.txt                     # A archivo
| Export-Csv file.csv                   # A CSV
| ConvertTo-Json                        # A JSON
| Out-GridView                          # GUI
```

## Indicadores Sospechosos

```powershell
# Flags sospechosos
-enc, -EncodedCommand          # Comando encoded
-nop, -NoProfile               # Sin profile
-w hidden, -WindowStyle Hidden # Ventana oculta
-ep bypass                     # Bypass policy
-exec bypass                   # Bypass execution

# Comandos sospechosos
Invoke-Expression (iex)
Invoke-WebRequest (iwr)
DownloadString
DownloadFile
Net.WebClient
Start-BitsTransfer
```
