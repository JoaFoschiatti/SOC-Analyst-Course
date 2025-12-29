---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 5
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - windows
  - event-logs
---

# Estructura de Event Logs de Windows

## Resumen

> [!abstract] En una frase
> Windows Event Logs es el sistema centralizado de logging que registra eventos del sistema, aplicaciones y seguridad en formato estructurado con Event IDs unicos.

---

## Ubicacion de Logs

```
Logs principales:
%SystemRoot%\System32\winevt\Logs\

Archivos .evtx:
- Security.evtx
- System.evtx
- Application.evtx
- Microsoft-Windows-PowerShell%4Operational.evtx
- etc.
```

---

## Logs Principales

### Windows Logs

| Log | Contenido | Importancia SOC |
|-----|-----------|-----------------|
| **Security** | Logins, accesos, auditorias | Critico |
| **System** | Eventos del SO, drivers | Alto |
| **Application** | Eventos de aplicaciones | Medio |
| **Setup** | Instalacion de Windows | Bajo |
| **Forwarded Events** | Eventos de otros equipos | Alto |

### Applications and Services Logs

```
Microsoft/
├── Windows/
│   ├── PowerShell/
│   │   └── Operational         # Comandos PS
│   ├── Sysmon/
│   │   └── Operational         # Si Sysmon instalado
│   ├── Windows Defender/
│   │   └── Operational         # Detecciones AV
│   ├── TaskScheduler/
│   │   └── Operational         # Tareas programadas
│   ├── TerminalServices-LocalSessionManager/
│   │   └── Operational         # Sesiones RDP
│   └── Windows Firewall With Advanced Security/
│       └── Firewall            # Eventos de firewall
```

---

## Anatomia de un Evento

```
┌─────────────────────────────────────────────────────────┐
│ Log Name:        Security                               │
│ Source:          Microsoft-Windows-Security-Auditing    │
│ Date:            1/15/2025 10:30:45 AM                  │
│ Event ID:        4624                                   │
│ Task Category:   Logon                                  │
│ Level:           Information                            │
│ Keywords:        Audit Success                          │
│ User:            N/A                                    │
│ Computer:        WORKSTATION01                          │
│ OpCode:          Info                                   │
├─────────────────────────────────────────────────────────┤
│ Description:                                            │
│ An account was successfully logged on.                  │
│                                                         │
│ Subject:                                                │
│   Security ID:       S-1-5-18                          │
│   Account Name:      WORKSTATION01$                     │
│   Account Domain:    CORP                               │
│   Logon ID:          0x3E7                             │
│                                                         │
│ Logon Information:                                      │
│   Logon Type:        10                                │
│   ...                                                   │
├─────────────────────────────────────────────────────────┤
│ Event Data (XML):                                       │
│ <EventData>                                             │
│   <Data Name="SubjectUserSid">S-1-5-18</Data>          │
│   <Data Name="SubjectUserName">WORKSTATION01$</Data>   │
│   <Data Name="LogonType">10</Data>                     │
│   ...                                                   │
│ </EventData>                                            │
└─────────────────────────────────────────────────────────┘
```

---

## Niveles de Evento

| Nivel | Icono | Descripcion |
|-------|-------|-------------|
| Information | ℹ️ | Operacion exitosa |
| Warning | ⚠️ | Posible problema |
| Error | ❌ | Error significativo |
| Critical | 🔴 | Falla critica |
| Verbose | 📝 | Detallado (debug) |

---

## Keywords

```
Security Log Keywords:
- Audit Success: Evento exitoso
- Audit Failure: Evento fallido

Otros logs:
- Classic
- Diagnostic
- Performance
- Response Time
```

---

## Acceso a Event Viewer

### GUI

```
1. Windows + R → eventvwr.msc
2. O buscar "Event Viewer" en Start
3. Panel izquierdo: navegar logs
4. Panel central: lista de eventos
5. Panel derecho: acciones
```

### PowerShell

```powershell
# Listar logs disponibles
Get-WinEvent -ListLog *

# Ver logs de Security
Get-WinEvent -LogName Security -MaxEvents 10

# Con filtro
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 10

# Por tiempo
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    StartTime = (Get-Date).AddDays(-1)
}
```

### wevtutil (CMD)

```cmd
:: Listar logs
wevtutil el

:: Exportar log
wevtutil epl Security C:\logs\security.evtx

:: Query log
wevtutil qe Security /c:10 /f:text
```

---

## Filtrado en Event Viewer

### Crear Filtro

```
1. Click derecho en log → "Filter Current Log"
2. Opciones:
   - Event level (Information, Warning, etc.)
   - Event IDs (separados por coma)
   - Keywords
   - Users
   - Computers
   - Time range
```

### XML Query

```xml
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">
      *[System[(EventID=4624 or EventID=4625)]]
      and
      *[EventData[Data[@Name='LogonType']='10']]
      and
      *[System[TimeCreated[@SystemTime>='2025-01-15T00:00:00']]]
    </Select>
  </Query>
</QueryList>
```

---

## Custom Views

```
Crear vistas personalizadas:
1. Event Viewer → Custom Views
2. Click derecho → Create Custom View
3. Definir filtros
4. Guardar con nombre

Views utiles:
- Failed Logins (4625)
- Account Lockouts (4740)
- Service Installations (7045)
- Process Creation (4688)
```

---

## Forwarding de Eventos

### Windows Event Forwarding (WEF)

```
Centralizar eventos de multiples sistemas:

Collector:
- Recibe eventos de subscriptions
- Los guarda en Forwarded Events

Source:
- Envia eventos al collector
- Configurado via GPO o local
```

### Configurar Collector

```powershell
# Habilitar servicio collector
wecutil qc

# Crear subscription
# En Event Viewer → Subscriptions → Create
```

---

## Relevancia SOC

### Logs Criticos a Monitorear

```
Security:
- 4624, 4625 (Logins)
- 4648 (Explicit credentials)
- 4672 (Special privileges)
- 4720, 4726 (User created/deleted)
- 4732 (User added to group)

System:
- 7045 (Service installed)
- 1074 (Shutdown)

PowerShell:
- 4104 (Script block)

Sysmon:
- 1 (Process creation)
- 3 (Network connection)
- 11 (File created)
```

### Queries para Investigacion

```powershell
# Logins RDP en ultima hora
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
    StartTime = (Get-Date).AddHours(-1)
} | Where-Object {$_.Properties[8].Value -eq 10}

# Servicios instalados
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Id = 7045
}
```

---

## Preguntas de Repaso

1. **Cuales son los 3 logs principales de Windows?**
2. **Donde se almacenan fisicamente los logs?**
3. **Que es Windows Event Forwarding?**

