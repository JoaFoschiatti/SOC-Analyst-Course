---
created: 2025-01-01
type: lab
level: 3
lab-number: 31
estimated-time: 90min
status: not-started
tags:
  - lab
  - correlation
  - siem
  - avanzado
---

# Lab 031: Correlacion Avanzada de Logs

## Objetivo

Desarrollar tecnicas avanzadas de correlacion para detectar ataques multi-etapa.

---

## Prerequisitos

- SIEM con multiples fuentes de datos
- Conocimiento avanzado de SPL/KQL
- Entendimiento de attack chains

---

## Parte 1: Fundamentos de Correlacion

### Tipos de Correlacion

```
1. TEMPORAL
   - Eventos en secuencia temporal
   - Mismo host/user en ventana de tiempo

2. CAUSAL
   - Evento A causa Evento B
   - Parent-child relationships

3. BEHAVIORAL
   - Patron de actividad anomala
   - Desviacion de baseline

4. CROSS-SOURCE
   - Correlacionar diferentes logs
   - Network + Endpoint + Auth
```

---

## Parte 2: Correlacion Temporal

### Ejercicio 2.1: Failed Login seguido de Success

```spl
# Brute force exitoso
index=security (EventCode=4625 OR EventCode=4624)
| transaction Source_Network_Address Account_Name maxspan=30m
| where eventcount > 5
| search EventCode=4624
| eval attack_type=if(mvcount(split(_raw,"4625"))>5,"brute_force_success","normal")
| where attack_type="brute_force_success"
| table _time, Source_Network_Address, Account_Name, eventcount
```

### Ejercicio 2.2: Recon seguido de Lateral Movement

```spl
# Discovery commands seguidos de movimiento
index=sysmon EventCode=1
| eval phase=case(
    match(CommandLine, "(?i)(whoami|net user|net group|ipconfig|systeminfo)"), "discovery",
    match(CommandLine, "(?i)(psexec|wmic|winrm|enter-pssession)"), "lateral",
    true(), "other"
)
| where phase IN ("discovery", "lateral")
| transaction host maxspan=1h
| where match(_raw, "discovery") AND match(_raw, "lateral")
| table _time, host, User, phase
```

### Tarea

1. Detecta brute force seguido de exito
2. Correlaciona discovery con lateral movement
3. Define ventanas de tiempo apropiadas

---

## Parte 3: Correlacion Cross-Source

### Ejercicio 3.1: Email + Endpoint + Network

```spl
# Phishing chain: email → endpoint → C2

# Paso 1: Emails con attachments
index=email attachment_type IN ("doc","docm","xls","xlsm")
| rename recipient as user
| table _time, user, sender, attachment_name, attachment_hash

# Paso 2: Join con ejecucion
| join user [
    search index=sysmon EventCode=1
    | where match(ParentImage, "(?i)(outlook|word|excel)")
    | rename User as user
    | table _time, host, user, Image, CommandLine
]

# Paso 3: Join con conexiones
| join host [
    search index=firewall action=allowed direction=outbound
    | table _time, src_ip, dest_ip, dest_port
    | rename src_ip as host
]
```

### Ejercicio 3.2: Auth + Endpoint + Exfil

```spl
# Compromiso de cuenta → acceso → exfiltracion

# Base: logon anomalo
index=security EventCode=4624 Logon_Type=10
| iplocation Source_Network_Address
| where Country != "Expected_Country"
| rename host as target_host, Account_Name as compromised_user

# Enrich con file access
| join target_host [
    search index=sysmon EventCode=11
    | stats count dc(TargetFilename) as files_accessed by host
    | rename host as target_host
]

# Enrich con data transfer
| join target_host [
    search index=firewall direction=outbound
    | stats sum(bytes_out) as data_out by src_ip
    | rename src_ip as target_host
]

| where files_accessed > 100 OR data_out > 100000000
| table compromised_user, target_host, Source_Network_Address, Country, files_accessed, data_out
```

### Tarea

1. Correlaciona phishing con endpoint
2. Une auth anomalo con exfiltracion
3. Crea alert multi-source

---

## Parte 4: Correlacion Behavioral

### Ejercicio 4.1: Baseline de Usuario

```spl
# Crear baseline de login times
index=security EventCode=4624 Account_Name="[USER]" earliest=-30d
| eval hour=strftime(_time, "%H")
| stats count by hour
| eventstats sum(count) as total
| eval percentage = round((count/total)*100, 2)
| sort hour
```

### Ejercicio 4.2: Detectar Anomalia

```spl
# Login fuera de patron normal
index=security EventCode=4624 earliest=-1d
| eval hour=strftime(_time, "%H")
| lookup user_baseline.csv Account_Name, hour OUTPUT normal_percentage
| where normal_percentage < 5 OR isnull(normal_percentage)
| table _time, Account_Name, Source_Network_Address, hour, normal_percentage
```

### Ejercicio 4.3: Anomalia de Volumen

```spl
# Actividad fuera de lo normal
index=* earliest=-1d
| bucket _time span=1h
| stats count by host, _time
| eventstats avg(count) as avg_count, stdev(count) as stdev_count by host
| eval zscore = (count - avg_count) / stdev_count
| where zscore > 3 OR zscore < -3
| table _time, host, count, avg_count, zscore
```

### Tarea

1. Crea baseline para un usuario
2. Detecta logins fuera de patron
3. Identifica anomalias de volumen

---

## Parte 5: Attack Chain Detection

### Ejercicio 5.1: Kill Chain Completa

```spl
# Detectar kill chain: phishing → execution → persistence → C2

index=* earliest=-24h (
    # Initial Access (Email)
    (sourcetype=email AND attachment_type IN ("doc*","xls*")) OR

    # Execution (Office spawning)
    (sourcetype=sysmon AND EventCode=1 AND
     match(ParentImage, "(?i)\\\\(outlook|winword|excel)\\.exe") AND
     match(Image, "(?i)\\\\(cmd|powershell|wscript)\\.exe")) OR

    # Persistence
    (sourcetype=sysmon AND EventCode=13 AND
     match(TargetObject, "(?i)currentversion\\\\run")) OR

    # C2
    (sourcetype=firewall AND action=allowed AND
     NOT match(dest_ip, "^(10\\.|172\\.(1[6-9]|2[0-9]|3[01])\\.|192\\.168\\.)"))
)
| eval phase=case(
    sourcetype="email", "1_initial_access",
    EventCode=1, "2_execution",
    EventCode=13, "3_persistence",
    sourcetype="firewall", "4_c2",
    true(), "other"
)
| transaction host maxspan=2h
| where match(_raw, "1_initial_access") AND
       (match(_raw, "2_execution") OR match(_raw, "3_persistence") OR match(_raw, "4_c2"))
| table _time, host, phase
```

### Ejercicio 5.2: Credential Theft Chain

```spl
# Detectar: lsass access → credential use → lateral

index=sysmon earliest=-4h (
    # LSASS access
    (EventCode=10 AND TargetImage="*lsass.exe") OR

    # New logon with creds
    (EventCode=1 AND match(CommandLine, "(?i)(sekurlsa|mimikatz|pass)"))
)
| append [
    search index=security EventCode=4624 Logon_Type=9 earliest=-4h
]
| transaction host maxspan=1h
| where match(_raw, "lsass") AND match(_raw, "4624")
| table _time, host, eventcount
```

### Tarea

1. Implementa deteccion de kill chain
2. Detecta credential theft + use
3. Ajusta time windows

---

## Parte 6: Lookups para Enriquecimiento

### Ejercicio 6.1: Asset Lookup

```spl
# Crear lookup de assets
| inputlookup asset_inventory.csv

# Campos: ip, hostname, type, owner, criticality, location

# Usar en busquedas
index=firewall action=denied
| lookup asset_inventory.csv ip as src_ip OUTPUT type, owner, criticality
| where criticality="high"
| table _time, src_ip, owner, criticality, dest_ip
```

### Ejercicio 6.2: Threat Intel Lookup

```spl
# IOC lookup
| inputlookup threat_intel.csv

# Campos: indicator, type, source, severity, last_seen

# Correlacionar
index=firewall
| lookup threat_intel.csv indicator as dest_ip OUTPUT type as threat_type, severity
| where isnotnull(threat_type)
| table _time, src_ip, dest_ip, threat_type, severity
```

### Ejercicio 6.3: User Context

```spl
# User lookup
| inputlookup user_directory.csv

# Campos: username, department, manager, vip_status, location

# Enriquecer alertas
index=security EventCode=4625
| lookup user_directory.csv username as Account_Name OUTPUT department, vip_status
| where vip_status="yes"
| table _time, Account_Name, department, Source_Network_Address
```

### Tarea

1. Crea lookup de assets criticos
2. Implementa threat intel lookup
3. Enriquece alertas con contexto

---

## Parte 7: Correlation Rules

### Ejercicio 7.1: Regla de Correlacion Avanzada

```spl
# Regla: Insider Threat Indicators
# Combina: after-hours access + bulk download + external transfer

index=* earliest=-24h
| eval indicator=case(
    # After hours access
    sourcetype="security" AND EventCode=4624 AND
    (tonumber(strftime(_time,"%H")) < 6 OR tonumber(strftime(_time,"%H")) > 22),
    "after_hours",

    # Bulk file access
    sourcetype="sysmon" AND EventCode=11 AND
    match(TargetFilename, "(?i)\\.(pdf|doc|xls|ppt)"),
    "file_access",

    # External transfer
    sourcetype="firewall" AND direction="outbound" AND bytes_out > 10000000,
    "large_transfer",

    true(), "other"
)
| where indicator != "other"
| transaction host maxspan=4h
| where match(_raw, "after_hours") AND match(_raw, "file_access") AND match(_raw, "large_transfer")
| table _time, host, indicator
```

### Ejercicio 7.2: Risk Scoring

```spl
# Acumular risk score por entidad
index=* earliest=-24h
| eval risk_score=case(
    EventCode=4625, 1,
    EventCode=4648, 5,
    match(CommandLine, "(?i)mimikatz"), 50,
    match(CommandLine, "(?i)-enc"), 10,
    EventCode=10 AND TargetImage="*lsass*", 30,
    true(), 0
)
| stats sum(risk_score) as total_risk, values(EventCode) as events by host
| where total_risk > 50
| sort -total_risk
```

### Tarea

1. Crea regla de insider threat
2. Implementa risk scoring
3. Define thresholds apropiados

---

## Ejercicio Final: Detection Engineering

### Scenario

Crear suite de correlacion para detectar:

```
1. Phishing → Execution → Persistence (Kill Chain)
2. Credential Theft → Lateral Movement
3. Data Staging → Exfiltration
4. After-hours + VPN + Sensitive Access (Insider)
```

### Entregables

1. Query de correlacion para cada escenario
2. Lookups necesarios
3. Thresholds definidos
4. Documentacion de cada regla
5. False positive analysis

---

## Verificacion

Responde:
1. Que es correlacion cross-source?
2. Como defines time windows apropiados?
3. Que es risk scoring?
4. Por que usar lookups de enriquecimiento?
