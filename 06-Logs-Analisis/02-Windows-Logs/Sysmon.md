---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 9
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - windows
  - sysmon
---

# Sysmon

## Resumen

> [!abstract] En una frase
> Sysmon (System Monitor) es una herramienta gratuita de Sysinternals que proporciona logging detallado de actividad del sistema, esencial para deteccion de amenazas y forense.

---

## Que es Sysmon

```
Sysmon registra:
✓ Creacion de procesos con command line y hashes
✓ Conexiones de red con proceso origen
✓ Cambios en el registro
✓ Creacion de archivos
✓ Carga de drivers y DLLs
✓ Acceso a procesos (injection)
✓ Queries DNS

Ventaja sobre logs nativos:
- Mucho mas detalle
- Hashes de ejecutables
- Parent process
- Linea de comandos completa
```

---

## Instalacion

```powershell
# Descargar de Microsoft
# https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon

# Instalar con config default
sysmon64.exe -i

# Instalar con config personalizada
sysmon64.exe -i config.xml

# Actualizar config
sysmon64.exe -c config.xml

# Ver config actual
sysmon64.exe -c

# Desinstalar
sysmon64.exe -u
```

---

## Event IDs de Sysmon

| Event ID | Descripcion |
|----------|-------------|
| **1** | Process creation |
| **2** | File creation time changed |
| **3** | Network connection |
| **4** | Sysmon service state changed |
| **5** | Process terminated |
| **6** | Driver loaded |
| **7** | Image loaded (DLL) |
| **8** | CreateRemoteThread |
| **9** | RawAccessRead |
| **10** | ProcessAccess |
| **11** | FileCreate |
| **12** | RegistryEvent (create/delete) |
| **13** | RegistryEvent (value set) |
| **14** | RegistryEvent (rename) |
| **15** | FileCreateStreamHash (ADS) |
| **17** | PipeEvent (created) |
| **18** | PipeEvent (connected) |
| **19** | WmiEvent (filter) |
| **20** | WmiEvent (consumer) |
| **21** | WmiEvent (consumer filter) |
| **22** | DNS query |
| **23** | FileDelete |
| **24** | ClipboardChange |
| **25** | ProcessTampering |
| **26** | FileDeleteDetected |

---

## Eventos Criticos para SOC

### Event 1: Process Creation

```xml
<Event>
  <System>
    <EventID>1</EventID>
    <TimeCreated SystemTime="2025-01-15T10:30:45"/>
  </System>
  <EventData>
    <Data Name="UtcTime">2025-01-15 10:30:45.123</Data>
    <Data Name="ProcessId">1234</Data>
    <Data Name="Image">C:\Windows\System32\cmd.exe</Data>
    <Data Name="CommandLine">cmd /c whoami</Data>
    <Data Name="User">CORP\alice</Data>
    <Data Name="ParentProcessId">5678</Data>
    <Data Name="ParentImage">C:\Windows\explorer.exe</Data>
    <Data Name="ParentCommandLine">"C:\Windows\explorer.exe"</Data>
    <Data Name="Hashes">SHA256=ABC123...</Data>
  </EventData>
</Event>
```

### Event 3: Network Connection

```xml
<EventData>
  <Data Name="Image">C:\malware\backdoor.exe</Data>
  <Data Name="User">CORP\alice</Data>
  <Data Name="Protocol">tcp</Data>
  <Data Name="SourceIp">192.168.1.100</Data>
  <Data Name="SourcePort">54321</Data>
  <Data Name="DestinationIp">10.0.0.1</Data>
  <Data Name="DestinationPort">4444</Data>
</EventData>
```

### Event 22: DNS Query

```xml
<EventData>
  <Data Name="Image">C:\malware\beacon.exe</Data>
  <Data Name="QueryName">evil-c2.com</Data>
  <Data Name="QueryResults">10.0.0.1</Data>
</EventData>
```

---

## Configuracion Recomendada

### Config de SwiftOnSecurity

```
https://github.com/SwiftOnSecurity/sysmon-config

Caracteristicas:
- Reglas curadas por comunidad
- Reduce ruido
- Cubre tecnicas comunes de ataque
- Actualizado regularmente
```

### Estructura de Config

```xml
<Sysmon schemaversion="4.90">
  <HashAlgorithms>SHA256,MD5</HashAlgorithms>
  <EventFiltering>
    <!-- Proceso creation -->
    <ProcessCreate onmatch="exclude">
      <Image condition="is">C:\Windows\System32\svchost.exe</Image>
    </ProcessCreate>

    <!-- Network connections -->
    <NetworkConnect onmatch="exclude">
      <DestinationPort condition="is">80</DestinationPort>
    </NetworkConnect>

    <!-- File creation -->
    <FileCreate onmatch="include">
      <TargetFilename condition="end with">.exe</TargetFilename>
    </FileCreate>
  </EventFiltering>
</Sysmon>
```

---

## Analisis con PowerShell

### Ver Procesos Creados

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 20 | ForEach-Object {
    [PSCustomObject]@{
        Time = $_.TimeCreated
        User = $_.Properties[12].Value
        Process = $_.Properties[4].Value
        CommandLine = $_.Properties[10].Value
        ParentProcess = $_.Properties[20].Value
    }
}
```

### Ver Conexiones de Red

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 3
} -MaxEvents 20 | ForEach-Object {
    [PSCustomObject]@{
        Time = $_.TimeCreated
        Process = $_.Properties[4].Value
        DestIP = $_.Properties[14].Value
        DestPort = $_.Properties[16].Value
    }
}
```

### Buscar por Hash

```powershell
$hash = "ABC123..."
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} | Where-Object {
    $_.Properties[17].Value -match $hash
}
```

---

## Deteccion de Tecnicas

### Mimikatz

```powershell
# Buscar acceso a LSASS (Event 10)
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 10
} | Where-Object {
    $_.Properties[8].Value -match "lsass.exe"
}
```

### Lateral Movement (PSExec)

```powershell
# Buscar servicios creados remotamente
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} | Where-Object {
    $_.Properties[4].Value -match "PSEXESVC"
}
```

### C2 Beacons

```powershell
# Conexiones salientes sospechosas
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 3
} | Where-Object {
    $destPort = $_.Properties[16].Value
    $destPort -eq 4444 -or $destPort -eq 5555 -or $destPort -eq 8080
}
```

### Process Injection

```powershell
# CreateRemoteThread (Event 8)
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 8
}
```

---

## SIEM Integration

### Splunk

```
index=windows sourcetype=XmlWinEventLog:Microsoft-Windows-Sysmon/Operational EventCode=1
| rex field=Image "(?<process>[^\\\\]+)$"
| stats count by process, CommandLine
```

### Elastic

```json
{
  "query": {
    "bool": {
      "must": [
        {"match": {"event.code": 1}},
        {"wildcard": {"process.command_line": "*powershell*"}}
      ]
    }
  }
}
```

---

## MITRE ATT&CK Mapping

| Sysmon Event | Tecnicas Detectables |
|--------------|---------------------|
| 1 | T1059 (Execution), T1569 (Services) |
| 3 | T1071 (C2), T1048 (Exfiltration) |
| 7 | T1055 (Process Injection), T1574 (DLL Hijack) |
| 8 | T1055.003 (Thread Injection) |
| 10 | T1003 (Credential Dumping) |
| 11 | T1105 (Tool Transfer) |
| 22 | T1071.004 (DNS C2) |

---

## Preguntas de Repaso

1. **Que informacion adicional provee Sysmon sobre creacion de procesos vs 4688 nativo?**
2. **Que Event ID usas para detectar conexiones de red?**
3. **Como detectas acceso a LSASS con Sysmon?**

