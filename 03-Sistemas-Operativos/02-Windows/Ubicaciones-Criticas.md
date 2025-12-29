---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 15
status: not-started
difficulty: beginner
tags:
  - concepto
  - windows
  - forense
  - artefactos
---

# Ubicaciones Criticas en Windows

## Resumen

> [!abstract] En una frase
> Conocer las ubicaciones criticas de Windows permite encontrar evidencia de actividad maliciosa, desde archivos ejecutados hasta persistencia y artefactos forenses.

---

## Directorios del Sistema

### Windows

```
C:\Windows\                     # Sistema operativo
C:\Windows\System32\            # Binarios 64-bit del sistema
C:\Windows\SysWOW64\            # Binarios 32-bit (en sistemas 64-bit)
C:\Windows\Temp\                # Archivos temporales del sistema
C:\Windows\Prefetch\            # Cache de ejecucion
C:\Windows\Tasks\               # Tareas programadas legacy
```

### Usuarios

```
C:\Users\<usuario>\             # Perfil del usuario
C:\Users\<usuario>\Desktop\     # Escritorio
C:\Users\<usuario>\Documents\   # Documentos
C:\Users\<usuario>\Downloads\   # Descargas
C:\Users\<usuario>\AppData\     # Datos de aplicaciones
```

### AppData (Oculto)

```
C:\Users\<usuario>\AppData\
├── Local\                      # Datos locales
│   ├── Temp\                   # Temporales del usuario
│   ├── Microsoft\              # Datos de MS apps
│   └── Programs\               # Apps instaladas por usuario
├── LocalLow\                   # Low integrity apps
└── Roaming\                    # Datos que "roaman" con perfil
```

### ProgramData (Oculto)

```
C:\ProgramData\                 # Datos de apps para todos los usuarios
C:\ProgramData\Microsoft\       # Datos de apps Microsoft
```

---

## Ubicaciones de Persistencia

### Startup Folders

```
# Usuario actual
C:\Users\<usuario>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\

# Todos los usuarios
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup\
```

### Scheduled Tasks

```
C:\Windows\System32\Tasks\      # Tareas XML
C:\Windows\Tasks\               # Tareas legacy (.job)
```

### Services

```
# Registry
HKLM\SYSTEM\CurrentControlSet\Services\

# Archivos de servicio (depende del servicio)
C:\Windows\System32\
C:\Program Files\
```

---

## Artefactos Forenses

### Prefetch

Evidencia de ejecucion de programas:

```
C:\Windows\Prefetch\

Archivos: PROGRAMA-HASH.pf
Contenido:
- Nombre del ejecutable
- Numero de ejecuciones
- Ultima ejecucion
- Archivos cargados
```

```powershell
# Ver archivos prefetch
Get-ChildItem C:\Windows\Prefetch\ | Sort-Object LastWriteTime -Descending

# Buscar programa especifico
Get-ChildItem C:\Windows\Prefetch\*MALWARE*
```

### Recycle Bin

```
C:\$Recycle.Bin\<SID del usuario>\

Archivos:
$I...  # Metadata (nombre original, fecha)
$R...  # Contenido del archivo
```

### Recent Files

```
C:\Users\<usuario>\AppData\Roaming\Microsoft\Windows\Recent\
# Archivos .lnk apuntando a archivos recientes
```

### Jumplists

```
C:\Users\<usuario>\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\
C:\Users\<usuario>\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\
```

### Browser Data

```
# Chrome
C:\Users\<usuario>\AppData\Local\Google\Chrome\User Data\Default\
├── History                     # SQLite database
├── Cookies                     # Cookies
├── Login Data                  # Passwords guardados
└── Cache\                      # Cache del navegador

# Firefox
C:\Users\<usuario>\AppData\Roaming\Mozilla\Firefox\Profiles\<profile>\
├── places.sqlite               # History y bookmarks
├── cookies.sqlite              # Cookies
└── logins.json                 # Passwords

# Edge
C:\Users\<usuario>\AppData\Local\Microsoft\Edge\User Data\Default\
```

### PowerShell History

```
C:\Users\<usuario>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

```powershell
# Ver historial de PowerShell
Get-Content (Get-PSReadLineOption).HistorySavePath
```

---

## Logs y Eventos

### Event Logs

```
C:\Windows\System32\winevt\Logs\
├── Security.evtx
├── System.evtx
├── Application.evtx
└── Microsoft-Windows-PowerShell%4Operational.evtx
```

### IIS Logs

```
C:\inetpub\logs\LogFiles\
```

### NTFS Artifacts

```
# Master File Table (forense)
C:\$MFT

# USN Journal (cambios de archivos)
C:\$Extend\$UsnJrnl

# $LogFile (transacciones NTFS)
C:\$LogFile
```

---

## Ubicaciones Sospechosas

### Donde Buscar Malware

```powershell
# Ejecutables en Temp
Get-ChildItem -Path "C:\Windows\Temp","C:\Users\*\AppData\Local\Temp" -Filter *.exe -Recurse -ErrorAction SilentlyContinue

# Scripts en Temp
Get-ChildItem -Path "C:\Windows\Temp","C:\Users\*\AppData\Local\Temp" -Include *.ps1,*.bat,*.vbs,*.js -Recurse -ErrorAction SilentlyContinue

# Archivos en ProgramData raiz
Get-ChildItem -Path "C:\ProgramData" -File | Where-Object {$_.Extension -in @('.exe','.dll','.ps1')}

# Archivos ocultos sospechosos
Get-ChildItem -Path "C:\Users" -Recurse -Hidden -Force -ErrorAction SilentlyContinue | Where-Object {$_.Extension -in @('.exe','.dll')}
```

### Ubicaciones Comunmente Abusadas

```
C:\Windows\Temp\                # Muy comun
C:\Users\Public\                # Todos pueden escribir
C:\ProgramData\                 # Oculto, todos escriben
C:\Users\<user>\AppData\Local\Temp\  # Permisos de usuario
C:\Windows\System32\spool\drivers\color\  # Obscuro
C:\Windows\debug\               # Poco monitoreado
```

---

## Relevancia SOC

### Checklist de Investigacion

```powershell
# 1. Prefetch - Que se ejecuto?
Get-ChildItem C:\Windows\Prefetch\ | Sort-Object LastWriteTime -Desc | Select-Object -First 20

# 2. Temp folders - Archivos sospechosos
Get-ChildItem -Path "C:\Windows\Temp","C:\Users\*\AppData\Local\Temp" -Recurse -ErrorAction SilentlyContinue |
    Where-Object {$_.CreationTime -gt (Get-Date).AddDays(-1)}

# 3. Downloads recientes
Get-ChildItem -Path "C:\Users\*\Downloads" -Recurse |
    Where-Object {$_.CreationTime -gt (Get-Date).AddDays(-7)} |
    Select-Object FullName, CreationTime

# 4. PowerShell history
Get-ChildItem "C:\Users\*\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\*.txt" |
    ForEach-Object { Get-Content $_ }

# 5. Startup items
Get-ChildItem "C:\Users\*\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup"
Get-ChildItem "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup"

# 6. Scheduled Tasks
Get-ScheduledTask | Where-Object {$_.State -eq "Ready"} |
    Select-Object TaskName, TaskPath, @{N='Action';E={$_.Actions.Execute}}
```

### Timeline de Actividad

```powershell
# Archivos creados/modificados en rango de tiempo
$start = Get-Date "2025-01-15 10:00"
$end = Get-Date "2025-01-15 12:00"

Get-ChildItem -Path C:\ -Recurse -ErrorAction SilentlyContinue |
    Where-Object {$_.CreationTime -gt $start -and $_.CreationTime -lt $end} |
    Select-Object FullName, CreationTime |
    Sort-Object CreationTime
```

### Indicadores de Compromiso

```
✓ Ejecutables en C:\Windows\Temp\
✓ Scripts en directorios de usuario
✓ Prefetch de herramientas de hacking
✓ PowerShell history con comandos sospechosos
✓ Tasks programadas apuntando a temp
✓ Archivos recientes con extensiones dobles (.pdf.exe)
```

---

## Herramientas de Recoleccion

- **KAPE** - Recoleccion forense automatizada
- **Velociraptor** - Triaje remoto
- **FTK Imager** - Imaging y recoleccion
- **Arsenal Image Mounter** - Montar imagenes

---

## Preguntas de Repaso

1. **Donde se guarda el historial de PowerShell?**
2. **Que contiene el directorio Prefetch?**
3. **Cuales son las ubicaciones de Startup folders?**

