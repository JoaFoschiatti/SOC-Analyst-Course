---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 14
status: not-started
difficulty: beginner
tags:
  - concepto
  - windows
  - eventos
  - logs
  - investigacion
---

# Event Viewer (Visor de Eventos)

## Resumen

> [!abstract] En una frase
> El Event Viewer es el sistema centralizado de logs de Windows, donde los Event IDs de Security son cruciales para detectar actividad maliciosa.

---

## Acceder al Event Viewer

```
1. Windows + R → eventvwr.msc
2. Buscar "Event Viewer" en Start
3. Click derecho Start → Event Viewer
```

---

## Estructura de Logs

### Windows Logs (Principales)

| Log | Contenido |
|-----|-----------|
| **Application** | Eventos de aplicaciones |
| **Security** | Logins, accesos, auditorias |
| **System** | Eventos del sistema operativo |
| **Setup** | Instalaciones de Windows |
| **Forwarded Events** | Eventos de otros equipos |

### Applications and Services Logs

```
Microsoft/
├── Windows/
│   ├── PowerShell/           # Actividad PowerShell
│   ├── Sysmon/               # Si Sysmon instalado
│   ├── Windows Defender/     # Detecciones AV
│   ├── TaskScheduler/        # Tareas programadas
│   └── TerminalServices/     # Conexiones RDP
```

---

## Anatomia de un Evento

```
┌─────────────────────────────────────────────────┐
│ Log Name:      Security                         │
│ Source:        Microsoft-Windows-Security       │
│ Event ID:      4624                             │
│ Level:         Information                      │
│ Task Category: Logon                            │
│ Keywords:      Audit Success                    │
│ User:          SYSTEM                           │
│ Computer:      WORKSTATION01                    │
│ Time:          2025-01-15T10:30:00              │
├─────────────────────────────────────────────────┤
│ Description:                                    │
│ An account was successfully logged on.          │
│                                                 │
│ Subject:                                        │
│   Security ID: S-1-5-18                         │
│   Account Name: WORKSTATION01$                  │
│   ...                                           │
│                                                 │
│ Logon Information:                              │
│   Logon Type: 10 (RemoteInteractive)            │
│   ...                                           │
└─────────────────────────────────────────────────┘
```

---

## Event IDs Criticos - Security Log

### Autenticacion

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| **4624** | Login exitoso | Normal, verificar tipo |
| **4625** | Login fallido | Brute force detection |
| **4634** | Logoff | Duracion de sesion |
| **4648** | Login explicito (runas) | Escalacion |
| **4672** | Privilegios especiales | Admin login |

### Logon Types (en 4624/4625)

| Tipo | Nombre | Significado |
|------|--------|-------------|
| 2 | Interactive | Login local |
| 3 | Network | Acceso remoto (SMB) |
| 4 | Batch | Tarea programada |
| 5 | Service | Inicio de servicio |
| 7 | Unlock | Desbloqueo de sesion |
| 10 | RemoteInteractive | RDP |
| 11 | CachedInteractive | Login con cache |

### Gestion de Cuentas

| Event ID | Descripcion |
|----------|-------------|
| **4720** | Usuario creado |
| **4722** | Usuario habilitado |
| **4723** | Cambio de password (usuario) |
| **4724** | Reset de password (admin) |
| **4725** | Usuario deshabilitado |
| **4726** | Usuario eliminado |
| **4728** | Agregado a grupo global |
| **4732** | Agregado a grupo local |
| **4756** | Agregado a grupo universal |

### Procesos

| Event ID | Descripcion |
|----------|-------------|
| **4688** | Proceso creado |
| **4689** | Proceso terminado |

### Objetos y Accesos

| Event ID | Descripcion |
|----------|-------------|
| **4663** | Acceso a objeto |
| **4656** | Handle a objeto solicitado |
| **5140** | Acceso a share de red |
| **5145** | Acceso a archivo en share |

### Politicas y Sistema

| Event ID | Descripcion |
|----------|-------------|
| **1102** | Log de Security limpiado |
| **4719** | Politica de auditoria cambiada |
| **7045** | Servicio instalado (System log) |

---

## Filtrar Eventos

### En Event Viewer GUI

1. Click derecho en log → "Filter Current Log"
2. Especificar Event IDs, rango de tiempo, keywords
3. Aplicar filtro

### PowerShell

```powershell
# Logins exitosos ultimas 24h
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
    StartTime = (Get-Date).AddDays(-1)
}

# Logins fallidos
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 50

# Multiples Event IDs
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624,4625,4634
} -MaxEvents 100

# Buscar por mensaje
Get-WinEvent -LogName Security | Where-Object {
    $_.Message -like "*Administrator*"
} | Select-Object -First 10
```

### XML Query

```xml
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">
      *[System[(EventID=4624 or EventID=4625)]]
      and
      *[EventData[Data[@Name='LogonType']='10']]
    </Select>
  </Query>
</QueryList>
```

---

## PowerShell Logging

### Logs Importantes

```
Microsoft-Windows-PowerShell/Operational
Microsoft-Windows-PowerShell/Admin
```

### Event IDs de PowerShell

| Event ID | Descripcion |
|----------|-------------|
| **4103** | Module logging |
| **4104** | Script block logging |
| **4105** | Script start |
| **4106** | Script stop |

### Ver Script Blocks

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 10 | ForEach-Object {
    Write-Host "=== $($_.TimeCreated) ===" -ForegroundColor Green
    Write-Host $_.Properties[2].Value  # ScriptBlockText
}
```

---

## Relevancia SOC

### Investigacion de Login Sospechoso

```powershell
# Timeline de logins de un usuario
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
    Where-Object {$_.Properties[5].Value -eq "sospechoso"} |
    Select-Object TimeCreated, @{N='User';E={$_.Properties[5].Value}},
                  @{N='LogonType';E={$_.Properties[8].Value}},
                  @{N='SourceIP';E={$_.Properties[18].Value}}

# Logins fallidos por IP
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
    Group-Object {$_.Properties[19].Value} |
    Sort-Object Count -Descending |
    Select-Object Name, Count -First 10
```

### Detectar Brute Force

```powershell
# Mas de 5 logins fallidos en 5 minutos de misma IP
$events = Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
    StartTime = (Get-Date).AddMinutes(-5)
}

$events | Group-Object {$_.Properties[19].Value} |
    Where-Object {$_.Count -gt 5}
```

### Detectar Movimiento Lateral

```powershell
# Logins tipo 3 (network) de cuentas no-servicio
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
    Where-Object {
        $_.Properties[8].Value -eq 3 -and
        $_.Properties[5].Value -notlike "*$"
    } | Select-Object TimeCreated,
        @{N='User';E={$_.Properties[5].Value}},
        @{N='SourceIP';E={$_.Properties[18].Value}}
```

### Indicadores de Compromiso

```
✓ Event ID 1102 - Logs limpiados
✓ 4624 tipo 10 desde IP externa
✓ 4720/4732 - Creacion de usuario/agregado a admins
✓ 4688 - Procesos desde ubicaciones inusuales
✓ Muchos 4625 seguidos de 4624
✓ 7045 - Servicio instalado inesperado
```

---

## Preguntas de Repaso

1. **Que Event ID indica un login exitoso?**
2. **Que significa Logon Type 10?**
3. **Como detectas que alguien limpio los logs de Security?**

