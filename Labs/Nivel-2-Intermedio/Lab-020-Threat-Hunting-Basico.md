---
created: 2025-01-01
type: lab
level: 2
lab-number: 20
estimated-time: 60min
status: not-started
tags:
  - lab
  - threat-hunting
  - siem
  - proactivo
---

# Lab 020: Threat Hunting Basico

## Objetivo

Practicar metodologia de threat hunting desarrollando hipotesis y buscando evidencia en logs.

---

## Prerequisitos

- Acceso a SIEM con datos
- O dataset de practica (BOTSv1, Security Onion)

---

## Parte 1: Desarrollar Hipotesis

### Metodologia

```
"Si [amenaza] estuviera en nuestra red,
veriamos [comportamiento observable]
en [fuente de datos]."
```

### Hipotesis para este lab

```
Hipotesis 1:
"Si hay un atacante haciendo reconnaissance,
veriamos multiples hosts siendo escaneados
desde una misma IP interna."

Hipotesis 2:
"Si hay PowerShell malicioso ejecutandose,
veriamos comandos encoded (-enc) o
conexiones web (DownloadString)."

Hipotesis 3:
"Si hay lateral movement via RDP,
veriamos Logon Type 10 entre workstations
(no servidores)."
```

---

## Parte 2: Hunt 1 - Reconnaissance

### Query Splunk

```spl
# Buscar host interno escaneando multiples destinos
index=firewall action=allowed
| stats dc(dest_ip) as unique_dests by src_ip
| where unique_dests > 50
| sort -unique_dests
```

### Query Elastic

```
# Conexiones a muchos destinos
source.ip: 10.* AND event.action: "allowed"
| stats cardinality(destination.ip) by source.ip
```

### Analizar Resultados

```
Preguntas:
1. Cuantos destinos unicos contacta cada IP?
2. Alguno contacta cantidad inusual?
3. Son conexiones a puertos especificos (22, 445, 3389)?
```

### Tarea

1. Ejecuta la query en tu SIEM
2. Identifica IPs que contactan >50 destinos
3. Investiga una de las IPs sospechosas
4. Determina si es escaneo malicioso o legitimo

---

## Parte 3: Hunt 2 - PowerShell Malicioso

### Query Splunk

```spl
# PowerShell con indicadores sospechosos
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)(-enc|-nop|-w\s*h|bypass|hidden|downloadstring|iex|invoke-)"
| table _time, ComputerName, User, CommandLine
```

### Indicadores Sospechosos

```
Flags:
- -enc (encoded command)
- -nop (no profile)
- -w hidden (hidden window)
- -ep bypass (execution policy bypass)

Comandos:
- DownloadString
- Invoke-Expression / IEX
- Invoke-WebRequest
- Net.WebClient
```

### Analizar Resultados

```
Para cada match:
1. Quien ejecuto? (User)
2. Donde? (ComputerName)
3. Que hace el comando?
4. Es legitimo (IT script) o malicioso?
```

### Tarea

1. Busca PowerShell con los indicadores
2. Decodifica cualquier Base64 encontrado
3. Determina si es actividad legitima o sospechosa
4. Documenta hallazgos

---

## Parte 4: Hunt 3 - Lateral Movement RDP

### Query Splunk

```spl
# RDP entre workstations
index=security EventCode=4624 Logon_Type=10
| eval dest_type=if(match(host,"WS-"),"workstation","server")
| eval src_type=if(match(Source_Network_Address,"10.0.1."),"workstation","other")
| where dest_type="workstation" AND src_type="workstation"
| table _time, Account_Name, Source_Network_Address, host
| sort _time
```

### Por que es sospechoso

```
Normal:
- Admin RDP a servidor
- IT RDP a workstation

Sospechoso:
- Workstation RDP a workstation
- Usuario normal iniciando RDP
- Fuera de horario laboral
```

### Tarea

1. Busca RDP (Logon Type 10) entre workstations
2. Identifica usuarios que hacen RDP lateral
3. Verifica si es comportamiento normal
4. Documenta anomalias

---

## Parte 5: Documentar Hunt

### Template de Reporte

```markdown
# Threat Hunt Report

## Metadata
- Date: [fecha]
- Hunter: [nombre]
- Duration: [tiempo]

## Hypothesis
[Tu hipotesis]

## Data Sources
- [lista de logs usados]

## Methodology
[Queries ejecutadas]

## Findings

### Finding 1
- Descripcion: [que encontraste]
- Evidence: [query result]
- Assessment: [malicioso/legitimo/inconcluso]

### Finding 2
...

## IOCs Discovered
- [lista si aplica]

## Recommendations
- [detecciones nuevas a crear]
- [controles a implementar]
- [investigacion adicional]

## Conclusion
[Resumen de resultados]
```

---

## Parte 6: Crear Deteccion

### Basado en Hallazgos

```
Si encontraste algo:
1. Convertir query de hunting a alerta
2. Definir threshold
3. Probar con datos historicos
4. Implementar en SIEM
```

### Ejemplo

```spl
# Alerta: PowerShell Encoded
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)-enc"
| stats count by host
| where count > 0
```

---

## Verificacion

Responde:
1. Que es una hipotesis de hunting?
2. Como diferencias actividad legitima de maliciosa?
3. Que haces cuando un hunt no encuentra nada?
4. Por que documentar hunts aunque no encuentren nada?

---

## Proximos Hunts

Ideas para practicar:
- Buscar scheduled tasks creadas recientemente
- Detectar servicios nuevos instalados
- Identificar procesos con nombres de sistema pero paths incorrectos
- Buscar DNS tunneling (queries TXT largas)
