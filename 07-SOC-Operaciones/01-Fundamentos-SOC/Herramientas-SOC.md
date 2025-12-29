---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - herramientas
  - tecnologia
---

# Herramientas del SOC

## Resumen

> [!abstract] En una frase
> El SOC utiliza un ecosistema de herramientas que incluye SIEM para correlacion, EDR para endpoints, SOAR para automatizacion, y multiples herramientas especializadas para investigacion y respuesta.

---

## Stack Tipico del SOC

```
┌─────────────────────────────────────────────────┐
│                   DASHBOARDS                     │
│            (Grafana, Power BI, SIEM)            │
├─────────────────────────────────────────────────┤
│                                                 │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    │
│   │  SIEM   │◄───│  SOAR   │───►│   TIP   │    │
│   └────┬────┘    └────┬────┘    └─────────┘    │
│        │              │                         │
├────────┴──────────────┴─────────────────────────┤
│                                                 │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────────┐  │
│  │ EDR │ │ NDR │ │ FW  │ │Email│ │ Proxy   │  │
│  └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘ └────┬────┘  │
│     │       │       │       │         │        │
├─────┴───────┴───────┴───────┴─────────┴────────┤
│           ENDPOINTS / NETWORK / CLOUD           │
└─────────────────────────────────────────────────┘
```

---

## SIEM

### Que es

```
Security Information and Event Management

Funciones:
- Recolectar logs de todas las fuentes
- Normalizar datos
- Correlacionar eventos
- Detectar anomalias
- Generar alertas
- Dashboards y reportes
```

### Productos Principales

```
Enterprise:
├── Splunk Enterprise Security
│   - Lider del mercado
│   - SPL query language
│   - Muy potente pero caro
│
├── IBM QRadar
│   - Fuerte en correlacion
│   - AQL query language
│   - Compliance built-in
│
├── Microsoft Sentinel
│   - Cloud-native (Azure)
│   - KQL query language
│   - Integracion Microsoft
│
└── Elastic Security
    - Open source base
    - ELK Stack
    - KQL/Lucene queries

Open Source:
├── Wazuh
│   - Basado en OSSEC
│   - Muy completo para gratis
│   - Buena documentacion
│
└── Security Onion
    - Suite completa
    - Network monitoring
    - Ideal para labs
```

### Uso Diario

```
1. Monitorear dashboards
   - Alertas activas
   - Tendencias
   - Salud del sistema

2. Investigar alertas
   - Drill-down en eventos
   - Buscar contexto
   - Correlacionar fuentes

3. Buscar amenazas
   - Queries ad-hoc
   - Threat hunting
   - Verificar IOCs
```

---

## EDR

### Que es

```
Endpoint Detection and Response

Funciones:
- Monitoreo continuo de endpoints
- Deteccion de malware/amenazas
- Investigacion de incidentes
- Respuesta remota
- Threat hunting en endpoints
```

### Productos Principales

```
Liders:
├── CrowdStrike Falcon
│   - Cloud-native
│   - Muy ligero
│   - Excelente deteccion
│
├── Microsoft Defender for Endpoint
│   - Integrado en Windows
│   - Parte de M365 E5
│   - Mejorando rapidamente
│
├── SentinelOne
│   - AI-based detection
│   - Autonomo
│   - Rollback capabilities
│
└── Carbon Black (VMware)
    - Fuerte en hunting
    - Buena visibilidad
    - Enterprise focused

Otros:
- Cortex XDR (Palo Alto)
- Trend Micro XDR
- Sophos Intercept X
```

### Capacidades Clave

```
Deteccion:
- Behavioral analysis
- Machine learning
- Known malware signatures
- MITRE ATT&CK mapping

Respuesta:
- Aislar endpoint
- Matar procesos
- Colectar forense
- Push scripts/remediation

Visibilidad:
- Process tree
- Network connections
- File modifications
- Registry changes
```

---

## SOAR

### Que es

```
Security Orchestration, Automation and Response

Funciones:
- Automatizar respuesta a alertas
- Orquestar multiples herramientas
- Playbooks para incidentes
- Case management
```

### Productos Principales

```
Enterprise:
├── Splunk SOAR (Phantom)
│   - Integrado con Splunk
│   - 300+ integraciones
│   - Visual playbook builder
│
├── Palo Alto XSOAR
│   - Antes Demisto
│   - Muy completo
│   - War room collaboration
│
├── IBM Resilient
│   - Case management fuerte
│   - Privacy compliance
│   - Incident response focus
│
└── Microsoft Sentinel (built-in)
    - Logic Apps integration
    - Azure ecosystem
    - Growing capabilities

Open Source:
├── TheHive
│   - Case management
│   - Cortex for automation
│   - Muy popular
│
└── Shuffle
    - SOAR open source
    - Docker-based
    - Growing community
```

### Ejemplo de Automatizacion

```
Playbook: Phishing Email Response

TRIGGER: Alerta de email phishing

AUTOMATICO:
1. Extraer IOCs del email (URLs, hashes)
2. Consultar VirusTotal
3. Buscar otros destinatarios del email
4. Bloquear sender en email gateway
5. Buscar clicks en proxy logs
6. Crear ticket con toda la info

REQUIERE ANALISTA:
7. Revisar hallazgos
8. Decidir si escalar
9. Notificar usuarios afectados
10. Cerrar caso

AHORRO: 20 min por caso
```

---

## Threat Intelligence Platforms

### Que es

```
Plataforma para gestionar intelligence:
- Agregar feeds de IOCs
- Enriquecer alertas
- Correlacionar con interno
- Compartir inteligencia
```

### Productos

```
Commercial:
├── Anomali ThreatStream
├── Recorded Future
├── ThreatConnect
└── Mandiant Advantage

Open Source:
├── MISP
│   - Muy popular
│   - Sharing platform
│   - Comunidad activa
│
└── OpenCTI
    - Knowledge management
    - STIX/TAXII support
    - Modern interface
```

---

## Network Security Tools

### NDR (Network Detection & Response)

```
- Vectra AI
- Darktrace
- ExtraHop
- Corelight (Zeek-based)

Funciones:
- Analisis de trafico
- Deteccion de anomalias
- East-West visibility
- Encrypted traffic analysis
```

### Firewall/IPS

```
Next-Gen Firewalls:
- Palo Alto
- Fortinet FortiGate
- Cisco Firepower
- Check Point

Funciones:
- Filtrado de trafico
- IPS/IDS
- URL filtering
- Application control
```

### Proxy/Web Gateway

```
- Zscaler
- Symantec WSS (Broadcom)
- McAfee Web Gateway
- Squid (open source)

Funciones:
- Filtrado web
- SSL inspection
- Malware scanning
- Data loss prevention
```

---

## Investigation Tools

### Forense

```
Disk/File:
- Autopsy (open source)
- FTK (AccessData)
- EnCase

Memory:
- Volatility (open source)
- Rekall

Network:
- Wireshark
- NetworkMiner
- Zeek
```

### Malware Analysis

```
Sandboxes:
- Any.Run (online)
- Hybrid Analysis (online)
- Cuckoo Sandbox (self-hosted)
- Joe Sandbox

Static Analysis:
- PE Studio
- Detect It Easy
- Strings, file
```

### OSINT

```
- VirusTotal
- Shodan
- URLScan.io
- AbuseIPDB
- Censys
- GreyNoise
```

---

## Ticketing & Case Management

```
IT Service Management:
├── ServiceNow
│   - Enterprise standard
│   - Security Operations module
│
├── Jira Service Management
│   - Atlassian ecosystem
│   - Flexible
│
└── Zendesk
    - Simple
    - Good for small teams

Security Focused:
├── TheHive
│   - Open source
│   - Security first
│
└── SOAR platforms
    - Built-in case management
```

---

## Communication

```
Chat:
- Slack
- Microsoft Teams
- Mattermost (self-hosted)

Documentation:
- Confluence
- Notion
- Wiki interno

Alerting:
- PagerDuty
- OpsGenie
- Email/SMS
```

---

## Free Tools para Labs

```
SIEM/Log Management:
- Wazuh (full SIEM)
- Security Onion
- ELK Stack

Network:
- Wireshark
- Zeek
- Suricata

Endpoint:
- Sysmon (Windows)
- OSSEC
- Velociraptor

Malware:
- Cuckoo Sandbox
- YARA
- Remnux

OSINT:
- VirusTotal
- URLScan.io
- AbuseIPDB
```

---

## Como Elegir Herramientas

```
Considerar:
1. Presupuesto
2. Tamaño del equipo
3. Complejidad del ambiente
4. Integraciones necesarias
5. Soporte/documentacion
6. Curva de aprendizaje

Para aprender:
- Empieza con open source
- Labs locales (VMs)
- Versiones community/trial
- CTFs y challenges
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre SIEM, EDR y SOAR?**
2. **Que herramientas open source puedes usar para un lab SOC?**
3. **Para que sirve una Threat Intelligence Platform?**

