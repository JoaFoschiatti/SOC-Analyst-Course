---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - siem
  - fundamentos
---

# Que es un SIEM

## Resumen

> [!abstract] En una frase
> SIEM (Security Information and Event Management) es una plataforma centralizada que recopila, correlaciona y analiza logs de seguridad de toda la infraestructura para detectar amenazas y cumplir con regulaciones.

---

## Definicion

```
SIEM = Security Information and Event Management

Combina dos conceptos:
- SIM (Security Information Management)
  → Almacenamiento y analisis de logs
  → Reportes de compliance

- SEM (Security Event Management)
  → Monitoreo en tiempo real
  → Correlacion de eventos
  → Alertas
```

---

## Funciones Principales

### Recoleccion de Logs

```
Centralizar logs de:
- Firewalls
- Servidores (Windows, Linux)
- Endpoints (EDR, AV)
- Aplicaciones
- Bases de datos
- Cloud (AWS, Azure, GCP)
- Network devices
- Email gateways
- Proxies
```

### Normalizacion

```
Convertir formatos diferentes a formato comun:

Antes (diferentes formatos):
- Windows: XML con EventID
- Linux: Syslog con facility
- Firewall: CSV con campos propios

Despues (normalizado):
- src_ip: direccion origen
- dst_ip: direccion destino
- user: usuario
- action: permitido/denegado
```

### Correlacion

```
Relacionar eventos de diferentes fuentes:

Evento 1: Login fallido (AD)
Evento 2: Login fallido (VPN)
Evento 3: Login exitoso (AD)
Evento 4: Acceso a archivo sensible

Correlacion:
"Usuario tuvo multiples fallos seguidos de exito
y acceso a datos sensibles = posible compromiso"
```

### Alertas

```
Notificar cuando se detectan:
- Patrones de ataque conocidos
- Anomalias de comportamiento
- Violaciones de politicas
- IOCs detectados
- Umbrales superados
```

### Dashboards y Reportes

```
Visualizacion de:
- Estado de seguridad en tiempo real
- Tendencias historicas
- Metricas de cumplimiento
- Investigaciones
- KPIs del SOC
```

---

## Por Que Necesitas un SIEM

```
Sin SIEM:
✗ Logs dispersos en cada sistema
✗ Buscar manualmente en cada fuente
✗ Imposible correlacionar eventos
✗ Sin alertas en tiempo real
✗ Compliance dificil de demostrar

Con SIEM:
✓ Vista unificada de toda la organizacion
✓ Busquedas centralizadas
✓ Correlacion automatica
✓ Alertas proactivas
✓ Reportes de compliance automaticos
```

---

## Componentes del SIEM

```
┌─────────────────────────────────────────────────┐
│                    SIEM                          │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐               │
│  │  Collectors │  │  Parsers    │               │
│  │  (Ingestion)│→ │ (Normalize) │               │
│  └─────────────┘  └──────┬──────┘               │
│                          ▼                       │
│  ┌─────────────────────────────────┐            │
│  │      Indexer / Storage          │            │
│  │      (Busqueda rapida)          │            │
│  └──────────────┬──────────────────┘            │
│                 │                                │
│    ┌────────────┴────────────┐                  │
│    ▼                         ▼                  │
│  ┌─────────────┐  ┌─────────────────┐          │
│  │ Correlation │  │  Search Engine  │          │
│  │   Engine    │  │  (Queries)      │          │
│  └──────┬──────┘  └────────┬────────┘          │
│         │                  │                    │
│         ▼                  ▼                    │
│  ┌─────────────┐  ┌─────────────────┐          │
│  │   Alerts    │  │   Dashboards    │          │
│  └─────────────┘  └─────────────────┘          │
└─────────────────────────────────────────────────┘
```

---

## Productos SIEM Principales

### Enterprise (Commercial)

```
Splunk Enterprise Security
├── Lider del mercado
├── SPL query language (potente)
├── Ecosystem enorme
├── Muy caro (por volumen)
└── Curva de aprendizaje alta

IBM QRadar
├── Fuerte en correlacion
├── AQL query language
├── Offense-based detection
├── Bueno para compliance
└── Licenciamiento por EPS

Microsoft Sentinel
├── Cloud-native (Azure)
├── KQL query language
├── Integracion Microsoft nativa
├── Pay-per-use
└── Creciendo rapidamente

Elastic Security
├── Base open source (ELK)
├── KQL/Lucene queries
├── SIEM features en licencia
├── Flexible deployment
└── Comunidad activa
```

### Open Source / Free Tier

```
Wazuh
├── Basado en OSSEC
├── SIEM + XDR capabilities
├── Muy completo para gratis
├── Buena documentacion
└── Cloud option available

Security Onion
├── Suite completa de seguridad
├── Network monitoring incluido
├── ELK + Suricata + Zeek
├── Ideal para labs
└── Enterprise support disponible

Graylog
├── Log management focused
├── Open source core
├── Buena escalabilidad
└── SIEM features limitados
```

---

## Casos de Uso

### Deteccion de Amenazas

```
- Brute force attacks
- Malware execution
- Lateral movement
- Data exfiltration
- C2 communication
- Insider threats
- Account compromise
```

### Compliance

```
Regulaciones que requieren logging:
- PCI DSS (retail, pagos)
- HIPAA (healthcare)
- SOX (financiero)
- GDPR (privacidad)
- ISO 27001

SIEM provee:
- Retencion de logs
- Reportes automaticos
- Audit trails
- Evidence de controles
```

### Incident Response

```
Capacidades IR:
- Investigar alertas
- Timeline de eventos
- Buscar IOCs
- Determinar alcance
- Preservar evidencia
```

### Threat Hunting

```
Busqueda proactiva de:
- Anomalias no alertadas
- Nuevas tecnicas de ataque
- Atacantes ya presentes
- Debilidades en detecciones
```

---

## Consideraciones de Implementacion

### Volumen de Datos

```
EPS = Events Per Second

Factores que afectan:
- Numero de log sources
- Verbosidad de logs
- Retencion requerida
- Costo de almacenamiento

Ejemplo:
- 10,000 endpoints × 100 EPS = 1M EPS
- 1M EPS × 86,400 seg/dia = 86.4B eventos/dia
- A 1KB/evento = 86 TB/dia
```

### Arquitectura

```
Opciones:
1. On-premise (servidores locales)
2. Cloud (SaaS)
3. Hibrido

Considerar:
- Latencia de ingestion
- Regulaciones de datos
- Costo
- Escalabilidad
```

### Staffing

```
Requiere personal para:
- Administracion del SIEM
- Desarrollo de reglas
- Tuning de alertas
- Investigacion de alertas
- Threat hunting
- Reportes
```

---

## SIEM vs Otras Herramientas

```
SIEM vs Log Management:
- Log management = almacenar y buscar
- SIEM = + correlacion, alertas, analytics

SIEM vs EDR:
- EDR = enfocado en endpoints
- SIEM = vista holistica (network + endpoint + cloud)

SIEM vs SOAR:
- SIEM = detectar
- SOAR = responder automaticamente

En practica:
SIEM + EDR + SOAR = Stack moderno de SOC
```

---

## Primeros Pasos

```
Para aprender:
1. Instalar Wazuh o Security Onion en lab
2. Agregar log sources basicos
3. Aprender query language
4. Crear alertas simples
5. Practicar investigaciones

Recursos:
- Splunk free tier (500MB/dia)
- Elastic Cloud free trial
- Wazuh Cloud free
- Security Onion ISO
```

---

## Preguntas de Repaso

1. **Que significa SIEM y cuales son sus funciones principales?**
2. **Por que es importante la normalizacion de logs?**
3. **Cual es la diferencia entre SIEM y log management?**

