---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - elastic
  - kql
  - siem
---

# Elastic/Kibana KQL Cheatsheet

## Sintaxis Basica

```kql
# Campo igual a valor
field: value

# Campo contiene
field: *value*

# Existe campo
field: *

# No existe
NOT field: *

# Valor exacto (con comillas)
field: "exact value"
```

## Operadores

```kql
# AND
field1: value1 AND field2: value2

# OR
field1: value1 OR field2: value2

# NOT
NOT field: value

# Parentesis
(field1: value1 OR field2: value2) AND field3: value3

# Rangos
field >= 100
field <= 200
field > 100 AND field < 200
```

## Wildcards

```kql
# Cualquier caracter(es)
field: admin*        # Empieza con
field: *admin        # Termina con
field: *admin*       # Contiene

# Caracter unico
field: te?t          # test, text, etc.
```

## Campos Comunes

```kql
# Host/Computer
host.name: "SERVER01"
agent.hostname: "workstation*"

# Source/Destination
source.ip: 192.168.1.100
destination.ip: 10.0.0.*
source.port: 443

# User
user.name: "admin"
user.domain: "CORP"

# Event
event.category: "authentication"
event.action: "logon-failed"
event.outcome: "failure"

# Process
process.name: "powershell.exe"
process.command_line: *-enc*
process.parent.name: "cmd.exe"
```

## Security Events

### Authentication

```kql
# Failed logins
event.category: authentication AND event.outcome: failure

# Successful logins
event.category: authentication AND event.outcome: success

# Login type (Windows)
winlog.event_data.LogonType: 10
```

### Process

```kql
# Process creation
event.category: process AND event.type: start

# PowerShell
process.name: "powershell.exe"

# Suspicious command line
process.command_line: (*-enc* OR *downloadstring* OR *invoke-expression*)
```

### Network

```kql
# Network connections
event.category: network_traffic

# Outbound
network.direction: outbound

# Specific port
destination.port: 443

# Specific IP
destination.ip: "1.2.3.4"
```

### File

```kql
# File creation
event.category: file AND event.type: creation

# Specific path
file.path: *\\Temp\\*

# Specific extension
file.extension: exe
```

## Indices Comunes

```kql
# Winlogbeat
winlogbeat-*

# Filebeat
filebeat-*

# Packetbeat
packetbeat-*

# Security Solution
.siem-signals-*
logs-*
```

## Queries de Seguridad

### Brute Force

```kql
event.category: authentication
AND event.outcome: failure
AND source.ip: *
```

### Lateral Movement

```kql
winlog.event_id: 4624
AND winlog.event_data.LogonType: 10
AND source.ip: 192.168.*
```

### PowerShell Sospechoso

```kql
process.name: "powershell.exe"
AND process.command_line: (*-enc* OR *-nop* OR *hidden*)
```

### Scheduled Task

```kql
winlog.event_id: 4698
OR process.name: "schtasks.exe" AND process.command_line: *create*
```

### Service Creation

```kql
winlog.event_id: 7045
```

### LSASS Access

```kql
event.category: process
AND winlog.event_id: 10
AND winlog.event_data.TargetImage: *lsass.exe*
```

### DNS Anomalo

```kql
dns.question.name: *
AND dns.question.type: TXT
```

## Agregaciones (en Discover)

```kql
# En barra de busqueda, luego usar:
- Visualize para graficos
- Aggregations panel
- Split by field
```

## Time Range

```kql
# En UI: Time picker
# Opciones:
- Last 15 minutes
- Last hour
- Last 24 hours
- Custom range
```

## Tips

```kql
# Case sensitivity
- KQL es case-insensitive por default
- Para case-sensitive: usar "" exacto

# Escapar caracteres
- Usar \ para caracteres especiales
- O usar comillas

# Performance
- Evitar leading wildcards cuando posible
- Usar campos indexed
- Limitar time range

# Guardar busquedas
- Save query en Discover
- Crear dashboard
```

## Detection Rules

```yaml
# Formato SIEM Rule
name: "PowerShell Encoded Command"
description: "Detects encoded PowerShell"
query: |
  process.name: "powershell.exe" AND
  process.command_line: *-enc*
severity: medium
risk_score: 50
```

## EQL (Event Query Language)

```eql
# Process con parent
process where process.name == "cmd.exe"
  and process.parent.name == "winword.exe"

# Sequence
sequence by host.name
  [process where process.name == "powershell.exe"]
  [network where destination.port == 443]

# Con tiempo
sequence with maxspan=5m
  [file where file.name == "*.exe"]
  [process where process.parent.name == "explorer.exe"]
```
