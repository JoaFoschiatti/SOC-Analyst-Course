---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 11
status: not-started
difficulty: beginner
tags:
  - herramienta
  - siem
  - elastic
  - kibana
---

# Kibana Basics

## Resumen

> [!abstract] En una frase
> Kibana es la interfaz de visualizacion del stack Elastic, permitiendo explorar datos, crear dashboards y gestionar seguridad a traves de una UI intuitiva.

---

## Navegacion Principal

```
┌─────────────────────────────────────────────────────┐
│  ☰  Kibana                          [Search...]     │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Analytics                                          │
│  ├── Discover                                       │
│  ├── Dashboard                                      │
│  ├── Canvas                                         │
│  └── Maps                                           │
│                                                      │
│  Security                                           │
│  ├── Overview                                       │
│  ├── Alerts                                         │
│  ├── Timelines                                      │
│  ├── Cases                                          │
│  ├── Hosts                                          │
│  └── Network                                        │
│                                                      │
│  Management                                         │
│  ├── Stack Management                               │
│  └── Dev Tools                                      │
│                                                      │
└─────────────────────────────────────────────────────┘
```

---

## Discover

### Interface

```
┌─────────────────────────────────────────────────────┐
│  Index Pattern: [logs-* ▼]    Time: [Last 24h ▼]   │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Search: [                                    🔍]   │
│                                                      │
│  + Add filter                                        │
│                                                      │
├──────────────────┬──────────────────────────────────┤
│  Available       │                                  │
│  Fields          │  Histogram de eventos            │
│  ─────────────   │  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓          │
│  □ @timestamp    │                                  │
│  □ host.name     ├──────────────────────────────────┤
│  □ event.code    │                                  │
│  □ user.name     │  Documento 1                     │
│  □ source.ip     │  @timestamp: 2025-01-15...       │
│  ...             │  host.name: server1              │
│                  │  event.code: 4625                │
│  Selected        │                                  │
│  Fields          │  Documento 2                     │
│  ─────────────   │  ...                             │
│  ☑ @timestamp    │                                  │
│  ☑ host.name     │                                  │
└──────────────────┴──────────────────────────────────┘
```

### Busqueda Basica

```
Buscar texto:
failed password

Buscar en campo especifico:
event.code: 4625

Multiples condiciones:
event.code: 4625 AND user.name: admin

OR:
event.code: 4625 OR event.code: 4624

NOT:
NOT event.code: 4624
```

### Filtros

```
Agregar filtro:
1. Click "+ Add filter"
2. Seleccionar campo
3. Seleccionar operador (is, is not, exists, etc)
4. Ingresar valor
5. Save

Operadores:
- is / is not
- is one of / is not one of
- exists / does not exist
- is between
```

### Guardar Busqueda

```
1. Ejecutar busqueda
2. Click "Save"
3. Nombrar busqueda
4. Guardar

Usar despues:
- Open saved search
- Usar en dashboards
- Referencia para alertas
```

---

## Dashboards

### Crear Dashboard

```
1. Dashboards → Create new
2. Add visualization
3. Elegir tipo o crear nuevo
4. Configurar
5. Save dashboard
```

### Tipos de Visualizaciones

```
Lens (recomendado):
- Drag and drop
- Sugerencias automaticas
- Flexible

Aggregation-based:
- Area chart
- Bar chart
- Line chart
- Pie chart
- Metric
- Data table
- Tag cloud
- Heat map
- Gauge
```

### Lens Ejemplo

```
Crear line chart de eventos por hora:

1. Create visualization → Lens
2. Drag @timestamp al eje X
3. Drag "Count" al eje Y
4. Breakdown by: event.code
5. Ajustar time range
6. Save
```

### Dashboard de Seguridad

```
Panel 1: Total Events (Metric)
- Aggregation: Count
- Time: Last 24h

Panel 2: Events Over Time (Line)
- X-axis: @timestamp
- Y-axis: Count
- Split by: event.code

Panel 3: Top Users (Bar)
- Aggregation: Count
- Group by: user.name
- Order: Descending

Panel 4: Failed Logins by IP (Table)
- Filter: event.code: 4625
- Columns: source.ip, count
- Sort: count desc
```

---

## Security App

### Overview

```
Dashboard preconfigurado:
- Host events
- Network events
- Authentication
- Anomalies
- Threat intel matches
```

### Timelines

```
Para investigacion:

1. Security → Timelines → Create new
2. Agregar eventos con drag-and-drop
3. Agregar notas
4. Filtrar por campos
5. Guardar timeline

Uso:
- Investigar incidentes
- Documentar hallazgos
- Compartir con equipo
```

### Detections

```
Ver y gestionar alertas:

1. Security → Alerts
2. Ver alertas activas
3. Filtrar por severidad/tipo
4. Investigar
5. Marcar como closed/acknowledged
```

### Cases

```
Gestion de incidentes:

1. Security → Cases → Create case
2. Titulo y descripcion
3. Asignar
4. Agregar evidencia/timelines
5. Actualizar status
```

---

## Dev Tools

### Console

```
Ejecutar queries directas a Elasticsearch:

# Ver indices
GET _cat/indices?v

# Buscar en index
GET logs-*/_search
{
  "query": {
    "match": {
      "event.code": "4625"
    }
  }
}

# Contar documentos
GET logs-*/_count
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-24h"
      }
    }
  }
}
```

---

## Stack Management

### Index Patterns

```
Definir que indices usar en Kibana:

1. Stack Management → Index Patterns
2. Create index pattern
3. Pattern: logs-* o filebeat-*
4. Time field: @timestamp
5. Create

Multiples patterns para diferentes datos:
- logs-security-*
- logs-network-*
- winlogbeat-*
```

### Saved Objects

```
Exportar/Importar:
- Dashboards
- Visualizations
- Saved searches
- Index patterns

Util para:
- Backup
- Compartir entre ambientes
- Version control
```

---

## Tips de Uso

### Performance

```
✓ Usar time range apropiado
✓ Limitar campos seleccionados
✓ Usar filtros en vez de queries cuando posible
✓ Evitar wildcards al inicio de busqueda

✗ Evitar:
- "All time" sin filtros
- Queries muy amplias
- Demasiadas visualizaciones en un dashboard
```

### Investigacion

```
1. Empezar en Discover
2. Filtrar por tiempo
3. Agregar filtros de campos
4. Seleccionar campos relevantes
5. Guardar busqueda si es util
6. Crear timeline si es incidente
```

---

## Preguntas de Repaso

1. **Como creas un filtro en Discover?**
2. **Que es Lens y para que sirve?**
3. **Como usas Timelines para investigar un incidente?**

