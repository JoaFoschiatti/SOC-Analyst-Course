---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 13
status: not-started
difficulty: beginner
tags:
  - concepto
  - windows
  - registry
  - persistencia
---

# Registry de Windows

## Resumen

> [!abstract] En una frase
> El Registry es la base de datos jerarquica de Windows que almacena configuraciones del sistema y aplicaciones, y es un lugar critico para buscar persistencia de malware.

---

## Estructura del Registry

```
HKEY_LOCAL_MACHINE (HKLM)     # Configuracion del sistema
├── SOFTWARE                   # Aplicaciones instaladas
├── SYSTEM                     # Hardware y servicios
├── SAM                        # Security Account Manager
├── SECURITY                   # Politicas de seguridad
└── HARDWARE                   # Hardware detectado

HKEY_CURRENT_USER (HKCU)      # Usuario actual
├── SOFTWARE                   # Preferencias de apps
├── Environment               # Variables de entorno
└── Control Panel             # Configuracion personal

HKEY_USERS (HKU)              # Todos los perfiles
HKEY_CLASSES_ROOT (HKCR)      # Asociaciones de archivos
HKEY_CURRENT_CONFIG (HKCC)    # Config hardware actual
```

---

## Acceder al Registry

### Regedit (GUI)

```
1. Windows + R
2. Escribir "regedit"
3. Enter
```

### CMD

```cmd
:: Ver clave
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"

:: Agregar valor
reg add "HKCU\SOFTWARE\Test" /v NombreValor /t REG_SZ /d "datos"

:: Eliminar valor
reg delete "HKCU\SOFTWARE\Test" /v NombreValor

:: Exportar
reg export "HKLM\SOFTWARE\Microsoft" backup.reg

:: Importar
reg import backup.reg
```

### PowerShell

```powershell
# Navegar como sistema de archivos
cd HKLM:\SOFTWARE
dir

# Ver valores de una clave
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"

# Buscar en registry
Get-ChildItem -Path HKLM:\SOFTWARE -Recurse -ErrorAction SilentlyContinue |
    Where-Object {$_.Name -like "*keyword*"}

# Crear valor
New-ItemProperty -Path "HKCU:\SOFTWARE" -Name "Test" -Value "data" -PropertyType String

# Eliminar valor
Remove-ItemProperty -Path "HKCU:\SOFTWARE" -Name "Test"
```

---

## Tipos de Datos

| Tipo | Descripcion | Ejemplo |
|------|-------------|---------|
| REG_SZ | String | "C:\Program Files\app.exe" |
| REG_DWORD | Numero 32-bit | 0x00000001 |
| REG_QWORD | Numero 64-bit | Valores grandes |
| REG_BINARY | Datos binarios | Configuracion binaria |
| REG_MULTI_SZ | Multi-string | Lista de strings |
| REG_EXPAND_SZ | String expandible | "%SYSTEMROOT%\file.exe" |

---

## Claves Criticas para SOC

### Persistencia (AutoRun)

```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnceEx
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce

# 32-bit en 64-bit
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run
```

### Servicios

```
HKLM\SYSTEM\CurrentControlSet\Services
# ImagePath = ejecutable del servicio
# Start = tipo de inicio (2=auto, 3=manual, 4=disabled)
```

### Tareas Programadas

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tasks
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tree
```

### Shell Extensions

```
HKLM\SOFTWARE\Classes\*\shellex\ContextMenuHandlers
HKLM\SOFTWARE\Classes\Directory\shellex\ContextMenuHandlers
HKCR\*\shell
```

### Browser Helper Objects

```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Browser Helper Objects
```

### AppInit DLLs

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\AppInit_DLLs
```

### Winlogon

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
# Shell = explorer.exe (normal)
# Userinit = userinit.exe (normal)
```

### Image File Execution Options (Hijacking)

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options
# Debugger = redirige ejecucion
```

---

## Informacion Forense

### Usuarios

```
HKLM\SAM\SAM\Domains\Account\Users
# Requiere SYSTEM privileges
```

### USB History

```
HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR
HKLM\SYSTEM\CurrentControlSet\Enum\USB
```

### Network History

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Signatures
```

### Recent Files

```
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ComDlg32\OpenSavePidlMRU
```

### UserAssist (Programas ejecutados)

```
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
# Datos en ROT13
```

### Shellbags (Navegacion de carpetas)

```
HKCU\SOFTWARE\Microsoft\Windows\Shell\BagMRU
HKCU\SOFTWARE\Microsoft\Windows\Shell\Bags
```

---

## Tecnicas de Ataque Comunes

### RunKey Persistence

```
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v Malware /t REG_SZ /d "C:\malware.exe"
```

### Service Creation

```
reg add "HKLM\SYSTEM\CurrentControlSet\Services\BadService" /v ImagePath /t REG_SZ /d "C:\bad.exe"
reg add "HKLM\SYSTEM\CurrentControlSet\Services\BadService" /v Start /t REG_DWORD /d 2
```

### Image Hijacking

```
reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\notepad.exe" /v Debugger /t REG_SZ /d "C:\malware.exe"
```

---

## Relevancia SOC

### Buscar Persistencia

```powershell
# Run keys
$runKeys = @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce",
    "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
    "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"
)

foreach ($key in $runKeys) {
    Write-Host "`n=== $key ===" -ForegroundColor Green
    Get-ItemProperty $key -ErrorAction SilentlyContinue
}

# Servicios sospechosos
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\*" |
    Where-Object {$_.ImagePath -like "*temp*" -or $_.ImagePath -like "*appdata*"} |
    Select-Object PSChildName, ImagePath

# Image File Execution Options
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options" |
    ForEach-Object {
        $debugger = (Get-ItemProperty $_.PSPath).Debugger
        if ($debugger) { Write-Host "$($_.PSChildName): $debugger" }
    }
```

### Indicadores de Compromiso

```
✓ Entradas Run apuntando a temp/appdata
✓ Servicios con paths sospechosos
✓ Image File Execution Options con Debugger
✓ AppInit_DLLs no vacio
✓ Winlogon Shell/Userinit modificados
✓ Browser Helper Objects desconocidos
```

### Herramientas

- **Autoruns** (Sysinternals) - Vista completa de persistencia
- **RegRipper** - Analisis forense de registry
- **Registry Explorer** - Browser forense

---

## Preguntas de Repaso

1. **Donde busca malware las Run keys?**
2. **Que es Image File Execution Options y como se abusa?**
3. **Que clave contiene historial de USB?**

