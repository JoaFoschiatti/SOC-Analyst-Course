---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - splunk
  - spl
  - siem
---

# Splunk SPL Cheatsheet

## Busqueda Basica

```spl
index=main                          # Todo en index
index=main keyword                  # Con keyword
index=main "exact phrase"           # Frase exacta
index=main field=value              # Campo especifico
index=main field!=value             # No igual
index=main field=*                  # Campo existe

# Time
earliest=-1h                        # Ultima hora
earliest=-24h latest=now
earliest=01/01/2024:00:00:00
```

## Operadores

```spl
# AND (implicito)
index=main status=404 src_ip=192.168.1.100

# OR
index=main (status=404 OR status=500)

# NOT
index=main NOT status=200
index=main status!=200

# Wildcards
index=main user=admin*
index=main src_ip=192.168.1.*
```

## Comandos Estadisticos

```spl
# stats
| stats count                           # Contar eventos
| stats count by field                  # Agrupar
| stats count, avg(bytes), sum(bytes)   # Multiple
| stats dc(field) as unique_values      # Distinct count
| stats values(field)                   # Valores unicos

# top/rare
| top 10 src_ip                         # Top 10
| rare user                             # Menos comunes

# timechart
| timechart count                       # Por tiempo
| timechart span=1h count by status     # Por hora y campo
```

## Transformacion

```spl
# table
| table _time, src_ip, dest_ip, action

# fields
| fields src_ip, dest_ip               # Solo estos campos
| fields - _raw                        # Excluir campo

# rename
| rename src_ip as "Source IP"

# sort
| sort -count                          # Descendente
| sort +_time                          # Ascendente

# head/tail
| head 10                              # Primeros 10
| tail 10                              # Ultimos 10

# dedup
| dedup src_ip                         # Eliminar duplicados
```

## Filtros

```spl
# where
| where count > 10
| where status >= 400 AND status < 500
| where isnotnull(field)
| where match(field, "regex")
| where like(user, "admin%")

# search
| search status=404
| search src_ip="192.168.*"

# regex
| regex field="pattern"
| regex CommandLine="(?i)-enc"
```

## Eval

```spl
# Crear campos
| eval new_field = old_field * 2
| eval status_text = if(status=200, "OK", "Error")
| eval size_mb = bytes / 1048576

# Case
| eval severity = case(
    count > 100, "critical",
    count > 50, "high",
    count > 10, "medium",
    true(), "low"
)

# Tiempo
| eval hour = strftime(_time, "%H")
| eval date = strftime(_time, "%Y-%m-%d")

# String
| eval lower_user = lower(user)
| eval combined = src_ip . ":" . src_port
```

## Lookup

```spl
# Usar lookup
| lookup threat_intel.csv ip as src_ip OUTPUT threat_type

# Input lookup
| inputlookup users.csv

# Output lookup
| outputlookup results.csv
```

## Subsearch

```spl
# IPs que fallaron y luego tuvieron exito
index=security EventCode=4624
    [search index=security EventCode=4625
    | stats count by Source_Network_Address
    | where count > 10
    | fields Source_Network_Address]
```

## Transaction

```spl
# Agrupar eventos relacionados
| transaction src_ip maxspan=30m
| where eventcount > 5
```

## Join

```spl
# Join de busquedas
| join type=inner src_ip [search index=threat_intel | fields src_ip, threat_type]
```

## Security Queries

```spl
# Failed Logins
index=security EventCode=4625
| stats count by Account_Name, Source_Network_Address
| where count > 10

# Successful after Failed
index=security (EventCode=4625 OR EventCode=4624)
| transaction Source_Network_Address maxspan=30m
| where match(_raw, "4625") AND match(_raw, "4624")

# PowerShell Encoded
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)-enc"

# Lateral Movement
index=security EventCode=4624 Logon_Type=10
| stats count by Source_Network_Address, Account_Name, host

# Process from Temp
index=sysmon EventCode=1
| where match(Image, "(?i)\\\\temp\\\\")
| table _time, host, User, Image, CommandLine
```

## Alertas

```spl
# Brute Force Alert
index=security EventCode=4625 earliest=-15m
| stats count by Source_Network_Address
| where count > 20

# Large Data Transfer
index=firewall direction=outbound
| stats sum(bytes) as total by src_ip
| where total > 1000000000
| eval GB = round(total/1073741824, 2)
```

## Tips

```spl
# Optimizacion
- Usar index= siempre
- Filtrar early en la query
- Usar campos indexed cuando posible
- Limitar tiempo buscado

# Debug
| fieldsummary          # Ver campos disponibles
| stats count by sourcetype  # Ver sourcetypes
```
