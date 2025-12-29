---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 5
status: not-started
difficulty: beginner
tags:
  - herramienta
  - siem
  - splunk
---

# Splunk Introduccion

## Resumen

> [!abstract] En una frase
> Splunk es la plataforma SIEM lider del mercado, conocida por su potente lenguaje de busqueda (SPL), escalabilidad y amplio ecosistema de aplicaciones.

---

## Que es Splunk

```
Splunk = "Google para logs"

Capacidades:
- Ingestion masiva de logs
- Busqueda en tiempo real
- Dashboards interactivos
- Alertas y reportes
- Machine learning
- Apps/integraciones

Productos:
- Splunk Enterprise (on-prem)
- Splunk Cloud
- Splunk Enterprise Security (SIEM)
- Splunk SOAR (automatizacion)
```

---

## Componentes Principales

```
┌────────────────────────────────────────────────────┐
│                  SPLUNK WEB                         │
│        (Interface grafica - puerto 8000)            │
├────────────────────────────────────────────────────┤
│                                                     │
│   ┌─────────────┐    ┌─────────────────────────┐   │
│   │   Search    │    │      Alerting           │   │
│   │    Head     │    │      Reporting          │   │
│   └──────┬──────┘    │      Dashboards         │   │
│          │           └─────────────────────────┘   │
│          ▼                                         │
│   ┌─────────────────────────────────────────┐     │
│   │              INDEXERS                    │     │
│   │    (Almacenan y buscan datos)           │     │
│   └─────────────┬───────────────────────────┘     │
│                 ▲                                   │
└─────────────────┼───────────────────────────────────┘
                  │
    ┌─────────────┴─────────────┐
    │                           │
┌───┴───┐                   ┌───┴───┐
│Heavy  │                   │  UF   │
│Forwarder│                 │(Agent)│
└───┬───┘                   └───┬───┘
    │                           │
┌───┴───┐                   ┌───┴───┐
│Network│                   │Servers│
│Devices│                   │  /PCs │
└───────┘                   └───────┘
```

### Forwarders

```
Universal Forwarder (UF):
- Agente ligero
- Solo envia datos
- No procesa
- Para endpoints/servidores

Heavy Forwarder:
- Puede parsear/filtrar
- Mas recursos
- Para aggregation points
```

### Indexers

```
- Almacenan datos
- Crean indices (busqueda rapida)
- Ejecutan busquedas
- Pueden ser multiples (cluster)
```

### Search Head

```
- Interface de usuario
- Ejecuta queries
- Crea dashboards
- Gestiona alertas
- Puede ser cluster (HA)
```

---

## Conceptos Clave

### Index

```
Contenedor de datos:

Indices comunes:
- main (default)
- security (eventos de seguridad)
- network (logs de red)
- _internal (logs de Splunk)

Cada index tiene:
- Buckets (archivos de datos)
- Hot → Warm → Cold → Frozen lifecycle
```

### Source Type

```
Tipo de dato (formato de log):

Ejemplos:
- syslog
- WinEventLog:Security
- access_combined (Apache)
- json_data

Define:
- Como parsear
- Que campos extraer
- Timestamp format
```

### Events

```
Unidad basica de datos:

Cada evento tiene:
- _time (timestamp)
- _raw (log original)
- host (origen)
- source (archivo/input)
- sourcetype (formato)
- index (donde se almacena)
- Campos extraidos
```

---

## Interface de Splunk Web

### Barra de Busqueda

```
┌─────────────────────────────────────────────────┐
│ Search & Reporting                               │
├─────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────┐ │
│ │ index=main sourcetype=syslog               │ │
│ └─────────────────────────────────────────────┘ │
│                                                  │
│ Time range: [Last 24 hours ▼]                   │
│                                                  │
│ [Search]                                         │
└─────────────────────────────────────────────────┘
```

### Resultados

```
Tabs:
- Events (lista de eventos)
- Patterns (patrones detectados)
- Statistics (tablas)
- Visualization (graficos)

Sidebar:
- Fields (campos disponibles)
- Selected fields
- Interesting fields
```

---

## Primera Busqueda

### Busqueda Basica

```spl
# Todos los eventos de las ultimas 24 horas
index=main

# Filtrar por source type
index=main sourcetype=syslog

# Buscar texto
index=main "failed login"

# Combinar filtros
index=main sourcetype=WinEventLog:Security "failed"
```

### Anatomia de Busqueda

```spl
index=security sourcetype=syslog host=server1 "error"
│              │                 │             │
│              │                 │             └── Texto libre
│              │                 └── Campo = valor
│              └── Source type
└── Index
```

---

## Tiempo en Splunk

### Selectores de Tiempo

```
Presets:
- Last 15 minutes
- Last 60 minutes
- Last 24 hours
- Last 7 days
- All time

Custom:
- Between specific dates
- Relative (last X hours/days)
```

### Modificadores de Tiempo

```spl
# Ultimas 24 horas
earliest=-24h latest=now

# Rango especifico
earliest="01/15/2025:00:00:00" latest="01/15/2025:23:59:59"

# Relativo
earliest=-7d@d latest=@d  # Ultimos 7 dias, alineado a medianoche
```

---

## Campos en Splunk

### Campos Automaticos

```
Siempre presentes:
- _time
- _raw
- host
- source
- sourcetype
- index
```

### Campos Extraidos

```
Dependiendo del sourcetype:

WinEventLog:
- EventCode
- Account_Name
- Source_Network_Address

Syslog:
- severity
- facility
- process

Apache:
- clientip
- method
- status
- uri
```

### Buscar por Campo

```spl
# Campo exacto
index=security EventCode=4625

# Campo contiene
index=security Account_Name="*admin*"

# Campo no igual
index=security EventCode!=4624

# Multiples valores
index=security (EventCode=4624 OR EventCode=4625)
```

---

## Apps de Splunk

### Splunk Enterprise Security

```
SIEM completo:
- Notable events (alertas)
- Risk scoring
- Asset/Identity management
- Dashboards de seguridad
- Threat intelligence
- Incident review
```

### Apps Comunes

```
Security:
- Splunk ES
- Splunk UBA (User Behavior)
- Palo Alto Add-on
- CrowdStrike Add-on

IT:
- IT Service Intelligence
- Infrastructure Monitoring

Free:
- Search & Reporting (default)
- Dashboard Examples
```

---

## Licenciamiento

### Modelos

```
Free:
- 500 MB/dia
- Sin alertas
- Sin autenticacion
- Para labs/personal

Enterprise:
- Por volumen (GB/dia)
- Features completos
- Soporte

Workload Pricing:
- Por compute
- Ingest ilimitado
- Para alto volumen
```

### Para Aprender

```
Opciones:
1. Splunk Free (500MB/dia)
2. Splunk Cloud trial
3. Boss of the SOC (BOTS) datasets
4. Splunk Education
```

---

## Primeros Pasos

```
1. INSTALAR
   - Descargar de splunk.com
   - Instalar en VM o Docker
   - Acceder a localhost:8000

2. AGREGAR DATOS
   - Settings → Data Inputs
   - Monitor file/folder
   - Receive syslog

3. BUSCAR
   - Search & Reporting
   - index=main
   - Explorar campos

4. APRENDER SPL
   - Documentacion
   - Tutoriales
   - Practica con datos
```

---

## Recursos

```
Documentacion:
- docs.splunk.com

Training:
- education.splunk.com (cursos gratis)
- Splunk Fundamentals 1 (gratis)

Practica:
- BOTS (Blue Team CTF)
- tryhackme.com (rooms de Splunk)
- cyberdefenders.org
```

---

## Preguntas de Repaso

1. **Cuales son los tres componentes principales de Splunk?**
2. **Que es un sourcetype y para que sirve?**
3. **Como realizas una busqueda basica en Splunk?**

