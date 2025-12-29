---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 10
status: not-started
difficulty: beginner
tags:
  - herramienta
  - siem
  - elastic
  - elk
---

# ELK Stack Introduccion

## Resumen

> [!abstract] En una frase
> ELK Stack (Elasticsearch, Logstash, Kibana) es una plataforma open source para busqueda, analisis y visualizacion de logs, ampliamente usada como SIEM alternativo.

---

## Componentes del Stack

```
┌─────────────────────────────────────────────────────┐
│                    KIBANA                            │
│           (Visualizacion y UI)                       │
│              Puerto 5601                             │
├─────────────────────────────────────────────────────┤
│                                                      │
│                  ELASTICSEARCH                       │
│           (Almacenamiento y Busqueda)               │
│              Puerto 9200/9300                        │
│                                                      │
├─────────────────────────────────────────────────────┤
│                                                      │
│   ┌────────────┐    ┌────────────┐    ┌──────────┐ │
│   │  LOGSTASH  │    │   BEATS    │    │  AGENTS  │ │
│   │  (Parse)   │    │ (Collect)  │    │          │ │
│   │ Puerto 5044│    │            │    │          │ │
│   └────────────┘    └────────────┘    └──────────┘ │
│                                                      │
└─────────────────────────────────────────────────────┘
```

---

## Elasticsearch

### Que es

```
Motor de busqueda y analytics:
- Almacena documentos JSON
- Indexa para busqueda rapida
- Distribuido y escalable
- RESTful API
```

### Conceptos Basicos

```
Index:
- Coleccion de documentos
- Similar a "database" en SQL
- Ejemplo: logs-security-2025.01

Document:
- Unidad de datos (JSON)
- Similar a "row" en SQL

Shard:
- Particion de un index
- Permite distribuir datos

Replica:
- Copia de un shard
- Alta disponibilidad
```

### Estructura de Documento

```json
{
  "@timestamp": "2025-01-15T10:30:45.000Z",
  "host": {
    "name": "server1",
    "ip": "192.168.1.100"
  },
  "event": {
    "code": 4625,
    "action": "logon-failed"
  },
  "user": {
    "name": "admin"
  },
  "source": {
    "ip": "10.0.0.50"
  }
}
```

---

## Logstash

### Que es

```
Pipeline de procesamiento de datos:
- INPUT: Recibe datos
- FILTER: Transforma/enriquece
- OUTPUT: Envia a destino
```

### Pipeline Basico

```ruby
# /etc/logstash/conf.d/syslog.conf

input {
  syslog {
    port => 5514
    type => "syslog"
  }
}

filter {
  if [type] == "syslog" {
    grok {
      match => { "message" => "%{SYSLOGTIMESTAMP:timestamp} %{HOSTNAME:host} %{DATA:program}: %{GREEDYDATA:message}" }
    }
    date {
      match => [ "timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
    }
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "syslog-%{+YYYY.MM.dd}"
  }
}
```

---

## Beats

### Tipos de Beats

```
Filebeat:
- Log files
- Mas comun
- Ligero

Winlogbeat:
- Windows Event Logs
- Sysmon
- PowerShell logs

Packetbeat:
- Network traffic
- Protocolos (HTTP, DNS, etc)

Metricbeat:
- System metrics
- CPU, memoria, disco

Auditbeat:
- Audit events
- File integrity
```

### Filebeat Config

```yaml
# /etc/filebeat/filebeat.yml

filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/auth.log
    - /var/log/syslog
  fields:
    log_type: syslog

output.elasticsearch:
  hosts: ["localhost:9200"]
  index: "filebeat-%{+yyyy.MM.dd}"

# O enviar a Logstash
output.logstash:
  hosts: ["localhost:5044"]
```

### Winlogbeat Config

```yaml
winlogbeat.event_logs:
  - name: Security
    event_id: 4624, 4625, 4648, 4720, 4726
  - name: Microsoft-Windows-Sysmon/Operational
  - name: Microsoft-Windows-PowerShell/Operational

output.elasticsearch:
  hosts: ["elk-server:9200"]
```

---

## Kibana

### Funcionalidades

```
Discover:
- Buscar y explorar datos
- Filtros interactivos
- Ver documentos raw

Dashboards:
- Visualizaciones
- Graficos y tablas
- Drill-down

SIEM App:
- Timelines
- Detections
- Cases
- Hosts/Network views

Dev Tools:
- Console para API
- Ejecutar queries directas
```

---

## Elastic Security (SIEM)

### Caracteristicas

```
Detections:
- Reglas de deteccion
- Machine Learning jobs
- Alertas

Timeline:
- Investigacion de eventos
- Drag-and-drop
- Guardar timelines

Cases:
- Gestion de incidentes
- Integracion con third-party

Endpoint:
- Elastic Agent
- EDR capabilities
- Response actions
```

---

## Instalacion Rapida

### Docker Compose

```yaml
version: '3'
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"

  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch

  logstash:
    image: docker.elastic.co/logstash/logstash:8.11.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    ports:
      - "5044:5044"
    depends_on:
      - elasticsearch
```

### Verificar Instalacion

```bash
# Elasticsearch
curl http://localhost:9200

# Kibana
# Acceder a http://localhost:5601
```

---

## Index Patterns

### Crear Index Pattern

```
1. Kibana → Stack Management
2. Index Patterns → Create
3. Nombre: logs-* o filebeat-*
4. Timestamp field: @timestamp
5. Create
```

### Index Lifecycle

```
Hot → Warm → Cold → Delete

Configurar en Index Lifecycle Policies:
- Hot: 7 dias (SSD)
- Warm: 30 dias (HDD)
- Cold: 90 dias (archive)
- Delete: 1 año
```

---

## Elastic vs Splunk

```
┌────────────────┬────────────────┬───────────────────┐
│ Aspecto        │ Elastic        │ Splunk            │
├────────────────┼────────────────┼───────────────────┤
│ Licencia       │ Open Source +  │ Commercial        │
│                │ Commercial     │                   │
├────────────────┼────────────────┼───────────────────┤
│ Query Language │ KQL/Lucene     │ SPL               │
├────────────────┼────────────────┼───────────────────┤
│ Costo          │ Menor          │ Mayor             │
├────────────────┼────────────────┼───────────────────┤
│ Facilidad      │ Mas complejo   │ Mas facil         │
├────────────────┼────────────────┼───────────────────┤
│ Escalabilidad  │ Excelente      │ Excelente         │
├────────────────┼────────────────┼───────────────────┤
│ Community      │ Grande         │ Grande            │
└────────────────┴────────────────┴───────────────────┘
```

---

## Recursos

```
Documentacion:
- elastic.co/guide

Training:
- elastic.co/training

Labs:
- Security Onion (ELK-based)
- Detection Lab
- TryHackMe ELK rooms
```

---

## Preguntas de Repaso

1. **Cuales son los tres componentes principales de ELK?**
2. **Cual es la diferencia entre Logstash y Beats?**
3. **Que es un index en Elasticsearch?**

