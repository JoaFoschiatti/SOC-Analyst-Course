---
created: 2025-01-01
type: lab
level: 1
lab-number: 10
estimated-time: 45min
status: not-started
tags:
  - lab
  - windows
  - procesos
  - investigacion
---

# Lab 010: Investigacion de Procesos en Windows

## Objetivo

Aprender a analizar procesos en Windows para detectar actividad sospechosa.

---

## Prerequisitos

- VM Windows
- Process Explorer (Sysinternals)
- PowerShell

---

## Parte 1: Task Manager

### Ejercicio 1.1: Explorar Task Manager

```
1. Ctrl+Shift+Esc para abrir
2. More details (si esta en modo simple)
3. Revisar pestanas:
   - Processes
   - Performance
   - App history
   - Startup
   - Users
   - Details
   - Services
```

### Ejercicio 1.2: Agregar columnas utiles

```
En pestaña Details:
1. Click derecho en headers
2. Select columns
3. Agregar:
   - PID
   - Parent PID (si disponible)
   - Command line
   - Image path name
```

### Tarea

1. Lista los 5 procesos que mas memoria usan
2. Lista los 5 procesos que mas CPU usan
3. Encuentra el proceso de tu navegador

---

## Parte 2: Process Explorer

### Ejercicio 2.1: Instalacion

```
1. Descargar de Sysinternals
2. Ejecutar procexp.exe
3. Run as Administrator
```

### Ejercicio 2.2: Vista de arbol

```
Process Explorer muestra jerarquia:

System
├── smss.exe
└── csrss.exe

wininit.exe
├── services.exe
│   ├── svchost.exe
│   └── spoolsv.exe
└── lsass.exe

explorer.exe
├── chrome.exe
│   └── chrome.exe (tabs)
└── notepad.exe
```

### Tarea

1. Identifica el proceso padre de tu navegador
2. Encuentra todos los svchost.exe
3. Ve que servicios corre cada svchost

---

## Parte 3: Procesos Normales vs Sospechosos

### Ejercicio 3.1: Procesos del sistema

```
Procesos legitimos y sus paths:

smss.exe      → C:\Windows\System32\
csrss.exe     → C:\Windows\System32\
wininit.exe   → C:\Windows\System32\
services.exe  → C:\Windows\System32\
lsass.exe     → C:\Windows\System32\
svchost.exe   → C:\Windows\System32\
explorer.exe  → C:\Windows

Red flags:
- Path incorrecto (ej: lsass.exe en C:\Users\...)
- Nombre similar (ej: lasss.exe, svch0st.exe)
- Sin firma digital
- Proceso sin parent esperado
```

### Ejercicio 3.2: Verificar proceso

```
En Process Explorer:
1. Click derecho → Properties
2. Revisar:
   - Path (ubicacion correcta?)
   - Parent (proceso padre esperado?)
   - Company Name (Microsoft?)
   - Verified Signer (firma valida?)
```

### Tarea

1. Verifica que svchost.exe este en System32
2. Verifica que lsass.exe tenga firma de Microsoft
3. Encuentra un proceso sin firma digital

---

## Parte 4: PowerShell para Procesos

### Ejercicio 4.1: Comandos basicos

```powershell
# Listar procesos
Get-Process

# Proceso especifico
Get-Process -Name explorer

# Con mas detalle
Get-Process | Select-Object Name, Id, Path, Company

# Filtrar por nombre
Get-Process | Where-Object {$_.Name -like "*svc*"}
```

### Ejercicio 4.2: Informacion detallada

```powershell
# Proceso con command line
Get-CimInstance Win32_Process | Select-Object Name, ProcessId, ParentProcessId, CommandLine

# Proceso especifico
Get-CimInstance Win32_Process | Where-Object {$_.Name -eq "svchost.exe"} | Select-Object Name, ProcessId, CommandLine

# Exportar a CSV
Get-CimInstance Win32_Process | Export-Csv -Path processes.csv
```

### Tarea

1. Lista todos los procesos con su path
2. Encuentra procesos corriendo como SYSTEM
3. Exporta lista de procesos a CSV

---

## Parte 5: Conexiones de Red por Proceso

### Ejercicio 5.1: netstat

```cmd
# Conexiones con proceso
netstat -ano

# Solo ESTABLISHED
netstat -ano | findstr ESTABLISHED

# Filtrar por puerto
netstat -ano | findstr :443
```

### Ejercicio 5.2: PowerShell

```powershell
# Conexiones TCP
Get-NetTCPConnection

# Con proceso asociado
Get-NetTCPConnection | Select-Object LocalPort, RemoteAddress, RemotePort, State, OwningProcess

# Solo conexiones establecidas
Get-NetTCPConnection | Where-Object {$_.State -eq "Established"} | Select-Object LocalPort, RemoteAddress, OwningProcess
```

### Ejercicio 5.3: Correlacionar proceso y conexion

```powershell
# Ver que proceso tiene la conexion
$conn = Get-NetTCPConnection | Where-Object {$_.RemoteAddress -ne "0.0.0.0" -and $_.RemoteAddress -ne "::"}
foreach ($c in $conn) {
    $proc = Get-Process -Id $c.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Process = $proc.Name
        PID = $c.OwningProcess
        Remote = "$($c.RemoteAddress):$($c.RemotePort)"
        State = $c.State
    }
}
```

### Tarea

1. Lista todas las conexiones ESTABLISHED
2. Encuentra que proceso se conecta a puerto 443
3. Hay conexiones a IPs sospechosas?

---

## Parte 6: DLLs Cargadas

### Ejercicio 6.1: Ver DLLs de un proceso

```
En Process Explorer:
1. Seleccionar proceso
2. View → Lower Pane View → DLLs
3. Ver lista de DLLs cargadas
```

### Ejercicio 6.2: PowerShell

```powershell
# DLLs de un proceso
Get-Process -Name notepad | Select-Object -ExpandProperty Modules

# Con path
(Get-Process -Name explorer).Modules | Select-Object ModuleName, FileName
```

### Tarea

1. Lista DLLs cargadas por explorer.exe
2. Busca DLLs que no esten en System32
3. Hay alguna DLL sin firma?

---

## Parte 7: Detectar Procesos Sospechosos

### Ejercicio 7.1: Indicators of Compromise

```
Buscar:

1. Nombres inusuales:
   - Nombres de sistema con typos
   - Nombres aleatorios
   - Extensiones ocultas

2. Paths incorrectos:
   - svchost.exe fuera de System32
   - lsass.exe en AppData
   - Ejecutables en Temp

3. Parentesco incorrecto:
   - cmd.exe hijo de Excel
   - PowerShell hijo de Word
   - svchost sin services.exe

4. Conexiones sospechosas:
   - Proceso de oficina con conexiones
   - Conexiones a IPs inusuales
   - Beaconing periodico
```

### Ejercicio 7.2: Busqueda activa

```powershell
# Procesos en paths inusuales
Get-CimInstance Win32_Process | Where-Object {
    $_.ExecutablePath -like "*\Users\*" -or
    $_.ExecutablePath -like "*\Temp\*" -or
    $_.ExecutablePath -like "*\AppData\*"
} | Select-Object Name, ProcessId, ExecutablePath

# PowerShell con command line encoded
Get-CimInstance Win32_Process | Where-Object {
    $_.Name -eq "powershell.exe" -and
    $_.CommandLine -like "*-enc*"
} | Select-Object Name, ProcessId, CommandLine
```

### Tarea

1. Busca procesos ejecutandose desde Temp
2. Busca PowerShell con parametros sospechosos
3. Hay algun proceso con nombre similar a svchost?

---

## Ejercicio Final: Triaje de Proceso

### Scenario

Encontraste proceso sospechoso "svch0st.exe". Investiga:

```
Checklist:
□ Cual es el path completo?
□ Cual es el proceso padre?
□ Tiene conexiones de red?
□ Que DLLs tiene cargadas?
□ Tiene firma digital?
□ Que command line uso?
□ Cuando se inicio?
```

### Reporte

```markdown
# Process Investigation Report

## Process Info
- Name: [nombre]
- PID: [pid]
- Path: [path]
- Parent: [parent name] (PID: X)
- Command Line: [cmdline]

## Verification
- Digital Signature: [Yes/No/Invalid]
- Expected Location: [Yes/No]
- Expected Parent: [Yes/No]

## Network Activity
- Connections: [lista]

## Assessment
- [Legitimo/Sospechoso/Malicioso]
- Reason: [explicacion]

## Recommended Actions
- [acciones]
```

---

## Verificacion

Responde:
1. Donde deberia estar svchost.exe?
2. Que proceso padre deberia tener lsass.exe?
3. Como ves el command line de un proceso?
4. Por que es sospechoso cmd.exe hijo de Word?
