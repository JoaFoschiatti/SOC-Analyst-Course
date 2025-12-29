---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 11
status: not-started
difficulty: intermediate
tags:
  - concepto
  - threat-hunting
  - proactivo
---

# Threat Hunting Introduccion

## Resumen

> [!abstract] En una frase
> Threat hunting es la busqueda proactiva de amenazas que han evadido las detecciones automaticas, asumiendo que el atacante ya esta presente en la red.

---

## Que es Threat Hunting

```
Threat Hunting ≠ Responder alertas

Diferencia:
- Alertas: Reactivo, esperar que algo dispare
- Hunting: Proactivo, buscar sin alertas

Mentalidad:
"Asumimos que el atacante ya esta adentro.
Vamos a buscarlo antes de que cause dano."
```

---

## Por Que Hunting

```
Las detecciones automaticas no son perfectas:

- Zero-days no detectados
- Tecnicas nuevas sin reglas
- Living-off-the-land attacks
- APTs sofisticados
- Falsos negativos del AV/EDR

Dwell time promedio: 200+ dias
Hunting reduce ese tiempo
```

---

## Tipos de Hunting

### Hypothesis-Driven

```
Basado en hipotesis:
1. Formar hipotesis sobre amenaza
2. Definir que buscarias
3. Buscar en datos
4. Validar o refutar

Ejemplo:
Hipotesis: "APT28 podria estar usando
PowerShell encoded commands para C2"
→ Buscar PowerShell -enc en logs
```

### Intelligence-Driven

```
Basado en threat intel:
1. Obtener intel sobre amenaza reciente
2. Extraer TTPs/IOCs
3. Buscar evidencia en red

Ejemplo:
Intel: "Nueva campana de Emotet usa
macros en Excel para dropper"
→ Buscar Excel spawning cmd/powershell
```

### Baseline/Anomaly

```
Basado en comportamiento normal:
1. Establecer baseline
2. Buscar desviaciones
3. Investigar anomalias

Ejemplo:
Baseline: "User X accede 10 archivos/dia"
Buscar: Usuarios accediendo 1000+ archivos
```

---

## Proceso de Hunting

```
┌─────────────────────────────────────────────────────────────┐
│                     HUNTING LOOP                            │
└─────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │ 1. HIPOTESIS│ ← Que buscamos y por que
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │ 2. DATOS    │ ← Que logs/datos necesitamos
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │ 3. ANALISIS │ ← Queries, investigacion
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │ 4. HALLAZGO │ ← Encontramos algo?
    └──────┬──────┘
           │
    ┌──────┴──────┐
    │             │
    ▼             ▼
┌───────┐    ┌───────┐
│  SI   │    │  NO   │
└───┬───┘    └───┬───┘
    │            │
    ▼            ▼
┌───────────┐ ┌───────────┐
│5. ESCALAR │ │5. MEJORAR │
│ Incidente │ │ Deteccion │
└───────────┘ └───────────┘
```

---

## Formular Hipotesis

### Estructura

```
"Si [amenaza/atacante] estuviera en nuestra red,
veriamos [comportamiento observable]
en [fuente de datos]."

Ejemplos:
"Si Emotet estuviera presente, veriamos
Excel spawning PowerShell en Sysmon logs."

"Si hubiera lateral movement, veriamos
Logon Type 10 entre workstations en Security logs."
```

### Fuentes de Hipotesis

```
1. Threat Intelligence
   - Campanas activas
   - Grupos que atacan tu sector

2. MITRE ATT&CK
   - Tecnicas no detectadas
   - Gaps en cobertura

3. Incidentes previos
   - Variantes de ataques conocidos
   - Recurrencia de amenazas

4. Red Team / Pen Test
   - Tecnicas que funcionaron
   - Brechas encontradas

5. Intuicion / Experiencia
   - Comportamientos sospechosos
   - Anomalias observadas
```

---

## Hunting Queries

### Windows - PowerShell Sospechoso

```spl
# Splunk
index=sysmon EventCode=1 Image="*powershell.exe"
| regex CommandLine="(?i)(-enc|-nop|-w\s*h|bypass|hidden)"
| table _time, host, User, ParentImage, CommandLine

# KQL (Elastic)
event.code: 1 AND process.name: "powershell.exe" AND
process.command_line: (*-enc* OR *-nop* OR *hidden* OR *bypass*)
```

### Lateral Movement RDP

```spl
# Splunk
index=security EventCode=4624 Logon_Type=10
| stats count, values(Source_Network_Address) as src_ips
    by Account_Name, host
| where count > 5

# Buscar workstation-to-workstation
index=security EventCode=4624 Logon_Type=10
| lookup asset_type.csv host OUTPUT type as dest_type
| lookup asset_type.csv Source_Network_Address OUTPUT type as src_type
| where src_type="workstation" AND dest_type="workstation"
```

### LSASS Access

```spl
# Sysmon Event 10
index=sysmon EventCode=10 TargetImage="*lsass.exe"
| where NOT match(SourceImage, "(?i)(wmiprvse|svchost|csrss)")
| table _time, host, SourceImage, GrantedAccess
```

### Scheduled Tasks Sospechosas

```spl
# Nuevas scheduled tasks
index=sysmon EventCode=1 Image="*schtasks.exe"
| regex CommandLine="(?i)/create"
| table _time, host, User, ParentImage, CommandLine
```

---

## Documentacion de Hunt

### Template

```markdown
# Hunt Report: [Nombre]

## Hipotesis
[Que buscabas y por que]

## Fuentes de Datos
- Sysmon Events
- Security Logs
- Network Logs

## Queries Ejecutadas
```
[queries usadas]
```

## Resultados
- Total eventos revisados: X
- Anomalias encontradas: Y
- Falsos positivos: Z

## Hallazgos
[Si encontraste algo]

## Recomendaciones
- Nueva regla de deteccion
- Mejora en logging
- Investigacion adicional

## Tiempo Invertido
[X horas]
```

---

## Metricas de Hunting

```
1. Numero de hunts realizados
2. Incidentes descubiertos via hunting
3. Nuevas detecciones creadas
4. Cobertura ATT&CK mejorada
5. Tiempo promedio por hunt
6. Ratio hallazgo/hunt
```

---

## Madurando el Programa

### Nivel 1 - Ad-hoc

```
- Hunting ocasional
- Sin proceso formal
- Depende del analista
- Sin metricas
```

### Nivel 2 - Definido

```
- Proceso documentado
- Hunts regulares (semanal)
- Hipotesis basadas en intel
- Documentacion de hunts
```

### Nivel 3 - Repetible

```
- Hunting automatizado parcialmente
- Playbooks de hunting
- Metricas establecidas
- Integracion con detection engineering
```

### Nivel 4 - Optimizado

```
- ML para anomaly detection
- Hunting continuo automatizado
- Mejora continua basada en datos
- Threat intel integration profunda
```

---

## Herramientas

```
SIEM/Data Lake:
- Splunk
- Elastic
- Microsoft Sentinel

EDR:
- CrowdStrike
- Carbon Black
- Defender for Endpoint

Especializadas:
- HELK (Hunting ELK)
- Velociraptor
- OSQuery
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre hunting y responder alertas?**
2. **Como formulas una hipotesis de hunting?**
3. **Que haces si un hunt no encuentra nada?**

