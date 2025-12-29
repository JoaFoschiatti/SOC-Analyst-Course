---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 9
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - siem
  - splunk
  - dashboards
  - alertas
---

# Dashboards y Alertas en Splunk

## Resumen

> [!abstract] En una frase
> Los dashboards de Splunk visualizan metricas de seguridad en tiempo real, mientras que las alertas notifican automaticamente cuando se detectan condiciones de amenaza.

---

## Dashboards

### Tipos de Visualizaciones

```
Charts:
- Line chart (tendencias en tiempo)
- Area chart
- Bar chart
- Pie chart
- Scatter plot

Tablas:
- Statistics table
- Events list

Indicadores:
- Single value (numero grande)
- Gauge (velocimetro)
- Radial gauge

Mapas:
- Choropleth (paises)
- Cluster map (ubicaciones)
```

### Crear Dashboard

```
1. Ejecutar busqueda
2. Save As → Dashboard Panel
3. New Dashboard o Existing
4. Elegir visualizacion
5. Configurar opciones
```

### Estructura de Dashboard

```xml
<dashboard>
  <label>Security Overview</label>
  <row>
    <panel>
      <title>Failed Logins</title>
      <chart>
        <search>
          <query>index=security EventCode=4625 | timechart count</query>
          <earliest>-24h</earliest>
        </search>
        <option name="charting.chart">line</option>
      </chart>
    </panel>
  </row>
</dashboard>
```

---

## Dashboard de Seguridad

### Security Overview

```xml
<dashboard>
  <label>SOC Dashboard</label>

  <!-- Fila 1: Metricas principales -->
  <row>
    <panel>
      <title>Failed Logins (24h)</title>
      <single>
        <search>
          <query>index=security EventCode=4625 earliest=-24h | stats count</query>
        </search>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x53a051","0xf8be34","0xdc4e41"]</option>
        <option name="rangeValues">[50,100]</option>
        <option name="useColors">1</option>
      </single>
    </panel>

    <panel>
      <title>Successful Logins (24h)</title>
      <single>
        <search>
          <query>index=security EventCode=4624 earliest=-24h | stats count</query>
        </search>
      </single>
    </panel>

    <panel>
      <title>Alerts Triggered</title>
      <single>
        <search>
          <query>index=_internal sourcetype=scheduler alert | stats count</query>
        </search>
      </single>
    </panel>
  </row>

  <!-- Fila 2: Tendencias -->
  <row>
    <panel>
      <title>Authentication Activity</title>
      <chart>
        <search>
          <query>
            index=security (EventCode=4624 OR EventCode=4625) earliest=-24h
            | timechart span=1h count by EventCode
          </query>
        </search>
        <option name="charting.chart">area</option>
        <option name="charting.chart.stackMode">stacked</option>
      </chart>
    </panel>
  </row>

  <!-- Fila 3: Top listas -->
  <row>
    <panel>
      <title>Top Failed Login Users</title>
      <table>
        <search>
          <query>
            index=security EventCode=4625 earliest=-24h
            | stats count by Account_Name
            | sort -count | head 10
          </query>
        </search>
      </table>
    </panel>

    <panel>
      <title>Top Source IPs</title>
      <table>
        <search>
          <query>
            index=security EventCode=4625 earliest=-24h
            | stats count by Source_Network_Address
            | sort -count | head 10
          </query>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

---

## Drilldowns

### Configurar Click

```xml
<chart>
  <search>
    <query>index=security | stats count by user</query>
  </search>
  <drilldown>
    <link target="_blank">
      /app/search/search?q=search index=security user=$click.value$
    </link>
  </drilldown>
</chart>
```

### Tokens

```xml
<!-- Input para filtrar -->
<input type="time" token="timerange">
  <label>Time Range</label>
  <default>
    <earliest>-24h</earliest>
    <latest>now</latest>
  </default>
</input>

<input type="dropdown" token="user_filter">
  <label>User</label>
  <choice value="*">All Users</choice>
  <search>
    <query>index=security | stats count by user | fields user</query>
  </search>
  <fieldForLabel>user</fieldForLabel>
  <fieldForValue>user</fieldForValue>
</input>

<!-- Uso en busqueda -->
<search>
  <query>
    index=security user=$user_filter$ earliest=$timerange.earliest$ latest=$timerange.latest$
  </query>
</search>
```

---

## Alertas

### Crear Alerta

```
1. Ejecutar busqueda que detecte condicion
2. Save As → Alert
3. Configurar:
   - Nombre
   - Permisos
   - Schedule
   - Trigger conditions
   - Actions
```

### Tipos de Schedule

```
Real-time:
- Ejecuta continuamente
- Mayor carga
- Menor latencia

Scheduled:
- Cron expression
- */5 * * * * (cada 5 min)
- 0 * * * * (cada hora)
- Menor carga
```

### Trigger Conditions

```
Number of Results:
- Greater than 0
- Greater than 10
- Less than 5

Custom:
- Usar campo numerico
- search count > 0
```

### Alert Actions

```
Built-in:
- Send email
- Log event
- Add to Triggered Alerts
- Run script
- Webhook

Enterprise Security:
- Create Notable Event
- Risk modification

Third-party:
- ServiceNow ticket
- Slack notification
- PagerDuty
```

---

## Ejemplos de Alertas

### Brute Force

```spl
# Busqueda
index=security EventCode=4625 earliest=-15m
| stats count by Account_Name, Source_Network_Address
| where count > 10

# Configuracion:
Schedule: */15 * * * * (cada 15 min)
Trigger: Number of results > 0
Action: Email + Create Notable
```

### Login desde Pais Anomalo

```spl
index=security EventCode=4624 earliest=-1h
| iplocation Source_Network_Address
| search Country!="United States" Country!="Canada"
| table _time, Account_Name, Source_Network_Address, Country

# Trigger: Results > 0
# Action: Create Notable + Email SOC
```

### Nuevo Admin Creado

```spl
index=security EventCode=4720 OR EventCode=4728 earliest=-15m
| eval action = case(
    EventCode=4720, "User Created",
    EventCode=4728, "Added to Admin Group"
)
| table _time, Account_Name, action, SubjectUserName

# Trigger: Results > 0
# Priority: Critical
```

### Process Execution Anomaly

```spl
index=sysmon EventCode=1 earliest=-1h
| stats count by Image
| lookup baseline_processes.csv Image OUTPUT baseline_count
| where isnull(baseline_count) OR count > baseline_count * 10

# Trigger: Results > 0
# Action: Email + Risk modification
```

---

## Throttling y Supresion

### Por Campo

```
Settings → Throttle:
- Suppress for 1 hour
- Per result: Account_Name

Evita alertas repetidas del mismo usuario
```

### Por Ventana

```
Trigger if:
- More than 3 results within 1 hour

Reduce ruido de alertas
```

---

## Notable Events (ES)

### Crear Notable

```spl
index=security EventCode=4625 earliest=-15m
| stats count by Account_Name
| where count > 10
| eval severity = if(count > 50, "critical", "high")
| sendalert notable_event
    param.rule_name="Brute Force Detected"
    param.severity=$severity$
    param.security_domain="access"
```

### Adaptive Response

```
Configurar en Splunk ES:
1. Configure → Adaptive Response Actions
2. Crear nueva accion
3. Asociar con regla de correlacion
4. Acciones: Block IP, Disable User, etc.
```

---

## Best Practices

### Dashboards

```
✓ Usar tiempos relativos (earliest=-24h)
✓ Limitar datos (head 100)
✓ Colores con significado (rojo=malo)
✓ Drilldowns para investigacion
✓ Refrescar apropiadamente

✗ Evitar:
- Demasiados paneles
- Queries lentos
- Auto-refresh muy frecuente
```

### Alertas

```
✓ Threshold apropiados (evitar FPs)
✓ Throttling configurado
✓ Acciones utiles (no spam)
✓ Documentar que hacer
✓ Review periodico

✗ Evitar:
- Alertas sin accion definida
- Threshold muy bajo (muchos FPs)
- Sin throttling (flood)
```

---

## Preguntas de Repaso

1. **Como creas un drilldown en un panel de dashboard?**
2. **Que diferencia hay entre alertas real-time y scheduled?**
3. **Como configuras throttling para evitar alertas duplicadas?**

