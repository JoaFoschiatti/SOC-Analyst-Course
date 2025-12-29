---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 11
status: not-started
difficulty: beginner
tags:
  - concepto
  - windows
  - powershell
---

# PowerShell Basico

## Resumen

> [!abstract] En una frase
> PowerShell es el shell moderno de Windows basado en objetos .NET, mucho mas poderoso que CMD y esencial para administracion y respuesta a incidentes.

---

## Por que PowerShell?

| CMD | PowerShell |
|-----|------------|
| Texto plano | Objetos .NET |
| Comandos limitados | Miles de cmdlets |
| Dificil de extender | Modulos extensibles |
| Scripts .bat | Scripts .ps1 |

---

## Abrir PowerShell

```
1. Windows + X → Windows PowerShell (Admin)
2. Buscar "PowerShell" en Start
3. Escribir "powershell" en CMD
```

### Versiones

```powershell
# Ver version
$PSVersionTable

# PowerShell 5.1 - Windows nativo
# PowerShell 7+ - Cross-platform (pwsh)
```

---

## Sintaxis Basica

### Cmdlets

Formato: **Verbo-Sustantivo**

```powershell
Get-Process        # Obtener procesos
Get-Service        # Obtener servicios
Get-ChildItem      # Listar archivos
Set-Location       # Cambiar directorio
New-Item           # Crear item
Remove-Item        # Eliminar item
```

### Aliases

Muchos comandos CMD funcionan como alias:

```powershell
dir    → Get-ChildItem
cd     → Set-Location
cls    → Clear-Host
copy   → Copy-Item
del    → Remove-Item
type   → Get-Content
```

---

## Ayuda

```powershell
# Ayuda de un cmdlet
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Full
Get-Help Get-Process -Online

# Buscar comandos
Get-Command *process*
Get-Command -Verb Get
Get-Command -Noun Service

# Actualizar ayuda
Update-Help
```

---

## Pipeline (Tuberia)

El poder de PowerShell esta en conectar comandos:

```powershell
# Filtrar
Get-Process | Where-Object {$_.CPU -gt 10}

# Seleccionar propiedades
Get-Process | Select-Object Name, CPU, Id

# Ordenar
Get-Process | Sort-Object CPU -Descending

# Contar
Get-Process | Measure-Object

# Primeros/Ultimos
Get-Process | Select-Object -First 5
Get-Process | Select-Object -Last 5

# Exportar
Get-Process | Export-Csv procesos.csv
Get-Process | ConvertTo-Json | Out-File procesos.json
```

---

## Variables

```powershell
# Crear variable
$nombre = "Alice"
$numero = 42
$lista = @(1, 2, 3, 4, 5)

# Variables automaticas
$_           # Objeto actual en pipeline
$PSVersionTable   # Version de PS
$env:USERNAME     # Variables de entorno
$env:COMPUTERNAME

# Ver todas las variables
Get-Variable
```

---

## Operadores

### Comparacion

```powershell
-eq    # Igual
-ne    # No igual
-gt    # Mayor que
-lt    # Menor que
-ge    # Mayor o igual
-le    # Menor o igual
-like  # Wildcard match
-match # Regex match
```

### Ejemplos

```powershell
# Procesos con mas de 100MB
Get-Process | Where-Object {$_.WorkingSet -gt 100MB}

# Servicios detenidos
Get-Service | Where-Object {$_.Status -eq "Stopped"}

# Archivos .exe
Get-ChildItem | Where-Object {$_.Name -like "*.exe"}
```

---

## Navegacion y Archivos

```powershell
# Directorio actual
Get-Location
pwd

# Cambiar directorio
Set-Location C:\Users
cd C:\Users

# Listar
Get-ChildItem
Get-ChildItem -Recurse
Get-ChildItem -Hidden
ls -la    # Alias estilo Linux

# Crear
New-Item archivo.txt -ItemType File
New-Item carpeta -ItemType Directory

# Copiar/Mover
Copy-Item origen destino
Move-Item origen destino

# Eliminar
Remove-Item archivo.txt
Remove-Item carpeta -Recurse -Force

# Leer archivo
Get-Content archivo.txt
Get-Content archivo.txt -Tail 10   # Ultimas 10 lineas
Get-Content archivo.txt -Wait      # Como tail -f
```

---

## Formatos de Salida

```powershell
# Tabla (default)
Get-Process | Format-Table

# Lista
Get-Process | Format-List

# Ancho automatico
Get-Process | Format-Table -AutoSize

# Propiedades especificas
Get-Process | Format-Table Name, CPU, Id
```

---

## Execution Policy

Controla que scripts pueden ejecutarse:

```powershell
# Ver politica actual
Get-ExecutionPolicy

# Politicas:
# Restricted - No scripts
# AllSigned - Solo firmados
# RemoteSigned - Remotos firmados
# Unrestricted - Todo

# Cambiar (requiere admin)
Set-ExecutionPolicy RemoteSigned

# Bypass temporal
powershell -ExecutionPolicy Bypass -File script.ps1
```

---

## Relevancia SOC

### Por que aprender PowerShell

1. **Investigacion** - Consultar sistema rapidamente
2. **Automatizacion** - Scripts de respuesta
3. **Logs** - PowerShell logging revela actividad maliciosa
4. **Threat hunting** - Buscar IOCs en multiples sistemas
5. **Atacantes lo usan** - Entender tecnicas de ataque

### Logs de PowerShell

```powershell
# Ver logs de PowerShell
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" |
    Select-Object -First 10

# Script Block Logging (Event ID 4104)
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4104
} | Select-Object -First 5
```

---

## Preguntas de Repaso

1. **Cual es el formato de los cmdlets de PowerShell?**
2. **Como filtras resultados en el pipeline?**
3. **Que hace $_ en PowerShell?**

