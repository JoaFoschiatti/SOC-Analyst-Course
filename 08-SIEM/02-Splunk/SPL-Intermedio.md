---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 7
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - siem
  - splunk
  - spl
---

# SPL Intermedio

## Resumen

> [!abstract] En una frase
> SPL intermedio expande las capacidades de busqueda con comandos de transformacion, manipulacion de campos, funciones de tiempo y subconsultas.

---

## Manipulacion de Campos

### eval

```spl
# Crear campo nuevo
index=web
| eval response_sec = response_time / 1000

# Concatenar
index=security
| eval full_name = first_name . " " . last_name

# Condicional
index=web
| eval status_type = if(status >= 400, "error", "success")

# Case/switch
index=web
| eval category = case(
    status < 200, "info",
    status < 300, "success",
    status < 400, "redirect",
    status < 500, "client_error",
    true(), "server_error"
)
```

### Funciones de eval

```spl
# Matematicas
| eval pct = round((count/total)*100, 2)
| eval log_bytes = log(bytes, 10)
| eval abs_diff = abs(val1 - val2)

# Texto
| eval lower_user = lower(user)
| eval upper_user = upper(user)
| eval len = len(message)
| eval substr = substr(field, 0, 10)
| eval replaced = replace(url, "%20", " ")

# Conversion
| eval num = tonumber(string_field)
| eval str = tostring(numeric_field)
```

### rex (Expresiones Regulares)

```spl
# Extraer campo con regex
index=main
| rex field=_raw "user=(?<username>\w+)"

# Multiples capturas
index=web
| rex field=request "(?<method>\w+)\s+(?<uri>\S+)"

# Modo sed (reemplazar)
index=main
| rex mode=sed field=email "s/@.*//g"
```

---

## Comandos de Tiempo

### timechart

```spl
# Contar por tiempo
index=security EventCode=4625
| timechart count

# Con span especifico
index=security EventCode=4625
| timechart span=1h count

# Por campo
index=security EventCode=4625
| timechart span=1h count by Account_Name

# Limitar series
index=security
| timechart span=1h count by host limit=5
```

### bin

```spl
# Agrupar timestamps
index=security
| bin _time span=1h
| stats count by _time

# Agrupar numeros
index=web
| bin response_time span=100
| stats count by response_time
```

### Funciones de Tiempo

```spl
# Extraer partes
| eval hour = strftime(_time, "%H")
| eval day_of_week = strftime(_time, "%A")
| eval date = strftime(_time, "%Y-%m-%d")

# Calcular diferencia
| eval duration = _time - start_time

# Tiempo relativo
| eval time_ago = now() - _time
| eval hours_ago = round(time_ago/3600, 1)

# Convertir string a epoch
| eval epoch = strptime(date_string, "%Y-%m-%d %H:%M:%S")
```

---

## Subconsultas

### Subsearch

```spl
# Buscar IPs que tuvieron login fallido
# y luego ver toda su actividad
index=security EventCode=4624
    [search index=security EventCode=4625
    | top 1 Source_Network_Address
    | fields Source_Network_Address]

# El subsearch retorna:
# Source_Network_Address="192.168.1.100"
# Que se usa como filtro en busqueda principal
```

### Formato de Subsearch

```spl
# Default: formato OR de campos
[search index=security | top 5 user]
# Retorna: (user=alice) OR (user=bob) OR ...

# Controlar formato
[search index=security | top 5 user | format]

# Retornar valores especificos
[search index=security | top 1 user | return user]
```

### Ejemplo Practico

```spl
# Usuarios con login fallido que luego tuvieron exito
index=security EventCode=4624
    [search index=security EventCode=4625 earliest=-1h
    | stats count by Account_Name
    | where count > 5
    | fields Account_Name]
| stats count by Account_Name
```

---

## Join y Lookup

### join

```spl
# Unir dos busquedas
index=security EventCode=4624
| join Account_Name
    [search index=hr_data
    | table employee_id, Account_Name, department]

# Left join
index=security
| join type=left Account_Name
    [search index=assets | table Account_Name, asset_value]
```

### lookup

```spl
# Usar archivo CSV como lookup
index=security
| lookup user_info.csv user AS Account_Name
    OUTPUT department, manager

# Lookup con multiples campos
index=network
| lookup geo_ip.csv ip AS src_ip
    OUTPUT country, city, lat, lon
```

### Crear Lookup

```
1. Settings → Lookups → Lookup table files
2. Upload CSV
3. Settings → Lookups → Lookup definitions
4. Crear definicion
5. Usar en busqueda con comando lookup
```

---

## Transacciones

### transaction

```spl
# Agrupar eventos relacionados
index=web
| transaction session_id
| table session_id, duration, eventcount

# Con condiciones
index=security
| transaction Account_Name startswith="login" endswith="logout"
    maxspan=8h

# Campos utiles creados:
# - duration (duracion)
# - eventcount (numero de eventos)
# - closed_txn (transaccion cerrada)
```

### Alternativa con stats

```spl
# Generalmente mas eficiente que transaction
index=web
| stats
    min(_time) as start,
    max(_time) as end,
    count as events,
    values(action) as actions
    by session_id
| eval duration = end - start
```

---

## Comandos de Formato

### chart

```spl
# Similar a stats pero orientado a graficos
index=security
| chart count by Account_Name, EventCode

# Resultado: tabla donde filas=Account_Name, columnas=EventCode
```

### eventstats

```spl
# Agregar estadisticas sin reducir eventos
index=security
| eventstats count AS total
| eval pct = round(100 * 1/total, 2)

# Agrega campo a cada evento, no reduce filas
```

### streamstats

```spl
# Estadisticas acumulativas
index=security
| sort _time
| streamstats count AS running_count

# Calcular promedio movil
| streamstats avg(response_time) AS moving_avg window=10
```

---

## Ejemplos de Seguridad

### Detectar Brute Force

```spl
index=security EventCode=4625 earliest=-1h
| bin _time span=5m
| stats count by Account_Name, Source_Network_Address, _time
| where count > 5
| stats values(_time) as times, sum(count) as total by Account_Name, Source_Network_Address
| where total > 10
```

### Login Fuera de Horario

```spl
index=security EventCode=4624 earliest=-7d
| eval hour = strftime(_time, "%H")
| eval day = strftime(_time, "%u")
| where (hour < 7 OR hour > 19) OR day >= 6
| stats count by Account_Name, hour
| sort -count
```

### Detectar Lateral Movement

```spl
index=security EventCode=4624 Logon_Type=3 earliest=-24h
| stats dc(host) as target_count, values(host) as targets by Account_Name, Source_Network_Address
| where target_count > 3
| table Account_Name, Source_Network_Address, target_count, targets
```

### Actividad de Usuario Timeline

```spl
index=security Account_Name="jsmith" earliest=-24h
| eval action = case(
    EventCode=4624, "Login",
    EventCode=4625, "Failed Login",
    EventCode=4634, "Logout",
    EventCode=4648, "Explicit Credential",
    true(), "Other"
)
| table _time, host, action, EventCode
| sort _time
```

---

## Tips de Performance

```spl
# 1. Especificar index y sourcetype
index=security sourcetype=WinEventLog:Security

# 2. Filtrar temprano
index=security EventCode=4625
| stats count by user

# 3. Limitar campos
index=security
| fields _time, user, src_ip

# 4. Usar stats en lugar de transaction cuando posible

# 5. Evitar wildcards al inicio
# MALO: sourcetype=*Security
# BUENO: sourcetype=WinEventLog:Security
```

---

## Preguntas de Repaso

1. **Como creas un campo condicional con eval?**
2. **Cual es la diferencia entre stats y eventstats?**
3. **Como usas un subsearch para filtrar resultados?**

