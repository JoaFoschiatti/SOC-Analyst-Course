---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - siem
  - arquitectura
---

# Arquitectura SIEM

## Resumen

> [!abstract] En una frase
> La arquitectura SIEM define como los logs fluyen desde las fuentes, a traves de la ingestion, parsing, almacenamiento, hasta su analisis y presentacion para deteccion de amenazas.

---

## Vista General

```
                    ┌─────────────────────────────────────┐
                    │            USUARIOS                  │
                    │  (Analistas, Hunters, Management)    │
                    └──────────────┬──────────────────────┘
                                   │
                    ┌──────────────▼──────────────────────┐
                    │          WEB INTERFACE              │
                    │    (Dashboards, Search, Alerts)     │
                    └──────────────┬──────────────────────┘
                                   │
    ┌──────────────────────────────┼──────────────────────────────┐
    │                              │           SIEM CORE          │
    │    ┌─────────────────────────┼─────────────────────────┐    │
    │    │                         ▼                         │    │
    │    │  ┌─────────────┐  ┌──────────────┐  ┌──────────┐ │    │
    │    │  │ Correlation │  │    Search    │  │ Alerting │ │    │
    │    │  │   Engine    │  │   Engine     │  │  Engine  │ │    │
    │    │  └──────┬──────┘  └──────┬───────┘  └────┬─────┘ │    │
    │    │         └────────────────┼───────────────┘       │    │
    │    │                          ▼                       │    │
    │    │         ┌────────────────────────────────┐       │    │
    │    │         │       STORAGE / INDEX          │       │    │
    │    │         │      (Hot/Warm/Cold)           │       │    │
    │    │         └────────────────┬───────────────┘       │    │
    │    │                          ▲                       │    │
    │    │         ┌────────────────┴───────────────┐       │    │
    │    │         │    PARSING / NORMALIZATION     │       │    │
    │    │         └────────────────┬───────────────┘       │    │
    │    │                          ▲                       │    │
    │    │         ┌────────────────┴───────────────┐       │    │
    │    │         │    COLLECTION / INGESTION      │       │    │
    │    │         └────────────────┬───────────────┘       │    │
    │    └──────────────────────────┼───────────────────────┘    │
    └──────────────────────────────┬┼───────────────────────────┘
                                   │
         ┌───────────┬─────────────┼───────────┬────────────┐
         ▼           ▼             ▼           ▼            ▼
    ┌─────────┐ ┌─────────┐ ┌──────────┐ ┌─────────┐ ┌──────────┐
    │Firewalls│ │ Servers │ │Endpoints │ │  Cloud  │ │   Apps   │
    └─────────┘ └─────────┘ └──────────┘ └─────────┘ └──────────┘
```

---

## Capa de Recoleccion

### Metodos de Ingestion

```
PUSH (Fuente envia):
- Syslog (UDP/TCP port 514)
- Syslog-TLS (port 6514)
- HTTP/HTTPS webhook
- Agent instalado

PULL (SIEM consulta):
- API polling
- WMI (Windows)
- SNMP
- Database queries

Archivo:
- Log files via agent
- S3/Blob storage
- Kafka/Message queue
```

### Componentes

```
Collectors/Receivers:
- Reciben logs de fuentes
- Multiples protocolos
- Balanceo de carga
- Buffer inicial

Forwarders/Agents:
- Instalados en fuentes
- Comprimen y encriptan
- Failover si SIEM no disponible
- Pre-filtrado opcional

Ejemplo Splunk:
- Universal Forwarder (ligero)
- Heavy Forwarder (pre-proceso)
- HTTP Event Collector (API)
```

---

## Capa de Parsing

### Proceso

```
Raw Log:
"Jan 15 10:30:45 server1 sshd[1234]: Failed password for root from 192.168.1.100"

Parsing:
1. Identificar formato (syslog)
2. Extraer timestamp: "Jan 15 10:30:45"
3. Extraer host: "server1"
4. Extraer proceso: "sshd[1234]"
5. Extraer mensaje: "Failed password..."
6. Extraer campos del mensaje:
   - action: "Failed password"
   - user: "root"
   - src_ip: "192.168.1.100"

Resultado Estructurado:
{
  "timestamp": "2025-01-15T10:30:45Z",
  "host": "server1",
  "process": "sshd",
  "pid": 1234,
  "action": "auth_failure",
  "user": "root",
  "src_ip": "192.168.1.100"
}
```

### Herramientas de Parsing

```
Expresiones Regulares:
- Flexible pero complejo
- Performance variable

Grok Patterns:
- Pre-definidos para formatos comunes
- %{IP:src_ip} %{WORD:action}

JSON/XML Native:
- Si el log ya es estructurado
- Mas facil de procesar

Field Extraction:
- Basado en delimitadores
- key=value pairs
```

---

## Capa de Almacenamiento

### Tipos de Storage

```
Hot Storage:
- Datos recientes (1-7 dias)
- SSD / RAM
- Busquedas rapidas
- Mas costoso

Warm Storage:
- Datos medios (7-30 dias)
- HDD
- Busquedas aceptables
- Costo medio

Cold Storage:
- Datos antiguos (30+ dias)
- Object storage (S3)
- Busquedas lentas
- Bajo costo

Frozen/Archive:
- Retencion a largo plazo
- Offline o near-line
- Solo para compliance/forense
```

### Indexacion

```
Indice invertido:
- Cada palabra → documentos que la contienen
- Busquedas de texto rapidas

Campos indexados:
- src_ip, user, action (busquedas frecuentes)
- No todo se indexa (costo de storage)

Ejemplo:
Buscar "src_ip=192.168.1.100"
→ Indice dice: eventos 1234, 5678, 9012
→ Recuperar esos eventos
→ Mucho mas rapido que scan completo
```

---

## Capa de Correlacion

### Motor de Correlacion

```
Evalua reglas contra eventos en tiempo real:

Regla Ejemplo:
"5+ login fallidos del mismo usuario en 5 minutos"

Motor:
1. Recibe evento de login fallido
2. Busca eventos previos del mismo usuario
3. Si count > 5 en ventana de 5 min
4. Genera alerta

Tipos de correlacion:
- Basada en reglas (if/then)
- Estadistica (anomalia)
- Machine Learning
- Threat intel (IOC match)
```

### Sliding Windows

```
Para correlacion temporal:

|------ 5 min ------|
[evento1][evento2][evento3][evento4][evento5]
                                    ↑ AHORA

Cuando llega evento6:
- Descartar evento1 (fuera de ventana)
- Evaluar eventos 2-6
- Threshold check
```

---

## Capa de Presentacion

### Dashboards

```
Componentes:
- Graficos de tendencias
- Tablas de datos
- Mapas geograficos
- Indicadores (gauges)
- Alertas activas

Actualizacion:
- Real-time (streaming)
- Periodica (cada N segundos)
- Bajo demanda
```

### Search Interface

```
Capacidades:
- Query language (SPL, KQL, etc)
- Filtros rapidos
- Drill-down
- Export de resultados
- Guardar busquedas
```

---

## Modelos de Deployment

### On-Premise

```
┌──────────────────────────────────────────┐
│           DATA CENTER LOCAL              │
│                                          │
│  ┌──────────────────────────────────┐   │
│  │        SIEM SERVERS              │   │
│  │  ┌────────┐  ┌────────┐         │   │
│  │  │Indexer │  │ Search │         │   │
│  │  │   1    │  │ Head   │         │   │
│  │  └────────┘  └────────┘         │   │
│  │  ┌────────┐  ┌────────┐         │   │
│  │  │Indexer │  │Forwarder│        │   │
│  │  │   2    │  │ Manager│         │   │
│  │  └────────┘  └────────┘         │   │
│  └──────────────────────────────────┘   │
│                                          │
│  ┌──────────────────────────────────┐   │
│  │       STORAGE                     │   │
│  │  Hot (SSD) │ Warm (HDD) │ Cold   │   │
│  └──────────────────────────────────┘   │
└──────────────────────────────────────────┘

Pros: Control total, datos internos
Cons: Costo de hardware, mantenimiento
```

### Cloud (SaaS)

```
┌────────────────────────────────────────────┐
│              CLOUD PROVIDER                 │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │         SIEM AS A SERVICE           │   │
│  │  (Splunk Cloud, Sentinel, etc)      │   │
│  └─────────────────────────────────────┘   │
│                    ▲                        │
└────────────────────┼────────────────────────┘
                     │ HTTPS
    ┌────────────────┼────────────────┐
    │                │                │
┌───▼───┐      ┌─────▼────┐     ┌─────▼────┐
│On-prem│      │ Cloud    │     │ Remote   │
│Servers│      │ Workloads│     │ Offices  │
└───────┘      └──────────┘     └──────────┘

Pros: Sin hardware, escalabilidad, updates automaticos
Cons: Dependencia de internet, datos fuera de premisas
```

### Hibrido

```
┌──────────────────────┐  ┌──────────────────────┐
│    ON-PREMISE        │  │      CLOUD           │
│                      │  │                      │
│  ┌────────────────┐  │  │  ┌────────────────┐ │
│  │  Heavy        │──┼──┼─→│  SIEM Cloud    │ │
│  │  Forwarder    │  │  │  │  (Analytics)   │ │
│  └────────────────┘  │  │  └────────────────┘ │
│                      │  │                      │
│  Datos sensibles     │  │  Cloud workloads    │
│  quedan on-prem      │  │  directo al SIEM    │
└──────────────────────┘  └──────────────────────┘

Pros: Flexibilidad, datos sensibles controlados
Cons: Complejidad de gestion
```

---

## Escalabilidad

### Horizontal

```
Agregar mas nodos:

Indexers:
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Index 1 │ │Index 2 │ │Index 3 │ │Index 4 │
└────────┘ └────────┘ └────────┘ └────────┘
     ↑         ↑          ↑          ↑
     └─────────┴──────────┴──────────┘
                    │
            Load Balancer
```

### Vertical

```
Agregar recursos a nodos existentes:

Antes:           Despues:
┌──────────┐     ┌──────────────┐
│ 4 CPU    │     │ 16 CPU       │
│ 16GB RAM │ →   │ 64GB RAM     │
│ 1TB SSD  │     │ 4TB SSD      │
└──────────┘     └──────────────┘
```

---

## Alta Disponibilidad

```
Componentes redundantes:

    ┌──────────────────────────────────┐
    │         LOAD BALANCER            │
    └──────────────────────────────────┘
                    │
         ┌──────────┴──────────┐
         ▼                     ▼
    ┌─────────┐           ┌─────────┐
    │ SIEM    │◄─────────►│ SIEM    │
    │ Node A  │ Replicat  │ Node B  │
    └─────────┘           └─────────┘
         │                     │
         ▼                     ▼
    ┌─────────┐           ┌─────────┐
    │Storage A│◄─────────►│Storage B│
    └─────────┘  Sync     └─────────┘
```

---

## Preguntas de Repaso

1. **Cuales son las capas principales de la arquitectura SIEM?**
2. **Cual es la diferencia entre Hot, Warm y Cold storage?**
3. **Que ventajas tiene el deployment en cloud vs on-premise?**

