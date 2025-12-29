---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 8
status: not-started
difficulty: advanced
tags:
  - herramienta
  - siem
  - splunk
  - spl
---

# SPL Avanzado

## Resumen

> [!abstract] En una frase
> SPL avanzado incluye tecnicas de deteccion de anomalias, machine learning, macros, y optimizacion para threat hunting y detecciones complejas.

---

## Deteccion de Anomalias

### Baseline y Desviacion

```spl
# Calcular baseline de login por usuario
index=security EventCode=4624 earliest=-30d latest=-1d
| stats count AS baseline_logins by Account_Name

# Comparar con hoy
| append
    [search index=security EventCode=4624 earliest=-1d
    | stats count AS today_logins by Account_Name]
| stats values(baseline_logins) AS baseline, values(today_logins) AS today by Account_Name
| eval baseline = coalesce(baseline, 0)
| eval today = coalesce(today, 0)
| eval deviation = round((today - baseline/30) / (baseline/30 + 1) * 100, 2)
| where deviation > 200
```

### anomalydetection

```spl
# Comando de ML para anomalias
index=network
| timechart span=1h sum(bytes) AS total_bytes
| anomalydetection total_bytes
| where isOutlier=1
```

### Z-Score Manual

```spl
index=network earliest=-7d
| bin _time span=1h
| stats sum(bytes) AS hourly_bytes by _time
| eventstats avg(hourly_bytes) AS mean, stdev(hourly_bytes) AS std
| eval zscore = (hourly_bytes - mean) / std
| where zscore > 3 OR zscore < -3
```

---

## Machine Learning Toolkit

### Predictive Analytics

```spl
# Fit modelo
index=network earliest=-30d
| timechart span=1h sum(bytes) AS bytes
| fit LinearRegression bytes from _time

# Predict
index=network earliest=-7d
| timechart span=1h sum(bytes) AS bytes
| apply LinearRegression
| eval anomaly = if(abs(bytes - predicted) > 2*stdev, 1, 0)
```

### Clustering

```spl
# Agrupar comportamientos similares
index=network earliest=-7d
| stats
    count AS total_conn,
    dc(dest_port) AS unique_ports,
    sum(bytes) AS total_bytes
    by src_ip
| fit KMeans total_conn unique_ports total_bytes k=3
| table src_ip, cluster, total_conn, unique_ports, total_bytes
```

---

## Macros

### Crear Macro

```
Settings → Advanced Search → Search Macros

Nombre: get_failed_logins(hours)
Definicion: index=security EventCode=4625 earliest=-$hours$h
Arguments: hours
```

### Usar Macro

```spl
# Sin argumentos
`my_macro`

# Con argumentos
`get_failed_logins(24)`
| stats count by Account_Name

# Macro con multiples args
`detect_brute_force(24, 10)`
```

### Macros de Seguridad Utiles

```spl
# Macro: windows_auth_events
index=security sourcetype=WinEventLog:Security
(EventCode=4624 OR EventCode=4625 OR EventCode=4648)

# Macro: rare_process(threshold)
index=sysmon EventCode=1 earliest=-7d
| stats count by Image
| where count < $threshold$

# Macro: high_entropy_dns
index=dns
| eval entropy = /* calculo de entropia */
| where entropy > 3.5
```

---

## Tstats (Performance)

### Busqueda Acelerada

```spl
# Mucho mas rapido que search normal
| tstats count WHERE index=security by _time, host span=1h

# Solo funciona con campos indexados
| tstats count WHERE index=security EventCode=4625
    by Account_Name

# Prefixed con: | tstats
# No requiere index= al inicio
```

### Datamodel Acceleration

```spl
# Usar datamodels acelerados
| tstats count FROM datamodel=Authentication
    WHERE Authentication.action=failure
    by Authentication.user
```

---

## Detecciones de Threat Hunting

### Lateral Movement Detection

```spl
# RDP/SMB entre workstations
index=security EventCode=4624 Logon_Type=10 earliest=-24h
| eval src = Source_Network_Address
| eval dest = host
| lookup asset_type.csv host AS src OUTPUT type AS src_type
| lookup asset_type.csv host AS dest OUTPUT type AS dest_type
| where src_type="workstation" AND dest_type="workstation"
| stats count, values(Account_Name) AS users by src, dest
| where count > 0
```

### C2 Beacon Detection

```spl
# Conexiones con intervalos regulares
index=network dest_port=443 earliest=-24h
| bin _time span=5m
| stats count by src_ip, dest_ip, _time
| streamstats current=f window=12 avg(count) AS avg_count by src_ip, dest_ip
| where count > 0 AND abs(count - avg_count) < 2
| stats count AS beacon_periods by src_ip, dest_ip
| where beacon_periods > 20
```

### Process Injection

```spl
# Sysmon Event 8 - CreateRemoteThread
index=sysmon EventCode=8 earliest=-24h
| stats count by SourceImage, TargetImage
| lookup known_injectors.csv SourceImage OUTPUT known
| where isnull(known)
| sort -count
```

### Encoded PowerShell

```spl
# PowerShell con -enc flag
index=sysmon EventCode=1 Image="*powershell*" earliest=-24h
| regex CommandLine="(?i)-e(nc|ncodedcommand)?\s+"
| table _time, User, ParentImage, CommandLine
```

---

## Multi-Search Correlation

### Append para Combinar

```spl
# Combinar multiples busquedas
index=security EventCode=4625 earliest=-1h
| stats count AS failed by Account_Name
| append
    [search index=security EventCode=4624 earliest=-1h
    | stats count AS success by Account_Name]
| stats sum(failed) AS failed, sum(success) AS success by Account_Name
| where failed > 5 AND success > 0
```

### Map para Iterar

```spl
# Ejecutar busqueda por cada resultado
index=security EventCode=4625 earliest=-1h
| stats count by Account_Name
| where count > 10
| map search="search index=security Account_Name=$Account_Name$ earliest=-24h | head 100"
```

---

## Alertas Avanzadas

### Throttling y Supresion

```spl
# En saved search, configurar:
# - Throttle: Suppress for 1 hour per Account_Name
# - Trigger: Once per result
```

### Alert con Contexto

```spl
# Incluir contexto en alerta
index=security EventCode=4625 earliest=-15m
| stats count, values(Source_Network_Address) AS src_ips by Account_Name
| where count > 10
| lookup user_info.csv user AS Account_Name OUTPUT department, manager
| eval alert_msg = "User " . Account_Name . " from " . department . " had " . count . " failed logins"
| table Account_Name, count, src_ips, department, manager, alert_msg
```

### Risk-Based Alerting

```spl
# Asignar riesgo por tipo de evento
index=security earliest=-1h
| eval risk_score = case(
    EventCode=4625 AND Account_Name="*admin*", 10,
    EventCode=4625, 5,
    EventCode=4648, 8,
    EventCode=4720, 15,
    true(), 1
)
| stats sum(risk_score) AS total_risk, values(EventCode) AS events by Account_Name
| where total_risk > 50
```

---

## Optimizacion Extrema

### Summary Indexing

```spl
# Crear summary index para reportes
index=security earliest=-1d latest=now
| sistats count by Account_Name, EventCode
| collect index=summary_security

# Luego buscar en summary
index=summary_security
| stats sum(count) by Account_Name
```

### Acceleration

```
Para busquedas recurrentes:
1. Guardar como Report
2. Acceleration → Enable
3. Elegir rango (7d, 30d, etc)
4. Splunk pre-computa resultados
```

### Tips Finales

```spl
# 1. Usar | fields temprano
index=security | fields _time, user, action | ...

# 2. Especificar index siempre
index=security NOT index=*

# 3. tstats cuando posible
| tstats count WHERE index=security

# 4. Limitar resultados
| head 10000

# 5. Evitar regex cuando posible
# Usar wildcards: user="admin*"
```

---

## Preguntas de Repaso

1. **Como detectas anomalias usando Z-score en SPL?**
2. **Que ventaja tiene tstats sobre search normal?**
3. **Como implementas risk-based alerting?**

