---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - siem
  - ingestion
  - logs
---

# Log Ingestion

## Resumen

> [!abstract] En una frase
> Log ingestion es el proceso de recolectar, transportar y almacenar logs desde diversas fuentes hacia el SIEM de manera confiable, segura y escalable.

---

## Metodos de Ingestion

### Syslog

```
Protocolo estandar para logs de red.

Puertos:
- UDP 514 (tradicional, no confiable)
- TCP 514 (confiable)
- TCP 6514 (TLS encrypted)

Formato:
<priority>timestamp hostname process: message

Ejemplo:
<34>Jan 15 10:30:45 router1 sshd[1234]: Failed login

Usos:
- Firewalls
- Routers/Switches
- Linux servers
- Appliances de seguridad
```

### Agents/Forwarders

```
Software instalado en la fuente que:
- Lee logs locales
- Comprime y encripta
- Envia al SIEM
- Buffer si SIEM offline

Ejemplos:
- Splunk Universal Forwarder
- Elastic Beats (Filebeat, Winlogbeat)
- Wazuh Agent
- NXLog

Ventajas:
+ Confiable (acknowledgment)
+ Procesamiento local
+ Encriptado
+ Buffering
```

### APIs

```
Integracion directa con servicios:

REST APIs:
- Cloud services (AWS, Azure, O365)
- SaaS applications
- Custom applications

Webhooks:
- Eventos push to SIEM
- Real-time

Ejemplos:
- AWS CloudTrail → SIEM API
- Office 365 Management API
- GitHub Audit Log API
```

### Log Files

```
Leer archivos de log directamente:

Metodos:
- Agent monitorea archivo
- Pull periodico via SMB/NFS
- Object storage (S3, Blob)

Consideraciones:
- Rotacion de logs
- Permisos de lectura
- Formato de archivo
```

---

## Fuentes Comunes

### Windows

```
Event Logs via:
- Windows Event Forwarding (WEF)
- Agent (Splunk UF, Winlogbeat)
- WMI queries

Logs importantes:
- Security
- System
- Application
- Sysmon
- PowerShell
```

### Linux

```
Via Syslog o Agent:

Archivos clave:
- /var/log/auth.log
- /var/log/syslog
- /var/log/messages
- /var/log/secure
- Application logs

Metodos:
- rsyslog forward to SIEM
- Filebeat monitoring files
- journalctl export
```

### Network Devices

```
Firewalls/Routers/Switches:

Metodo: Syslog (mayormente)

Configuracion tipica (Cisco):
logging host 10.0.0.100
logging trap informational
logging facility local7

Volumen: Alto (puede ser miles de EPS)
```

### Cloud

```
AWS:
- CloudTrail (API calls)
- VPC Flow Logs
- GuardDuty
- S3 access logs

Azure:
- Activity Log
- Sign-in logs
- Azure AD logs
- NSG Flow logs

GCP:
- Cloud Audit Logs
- VPC Flow logs
- Access Transparency logs
```

### Applications

```
Custom apps:
- Log files
- Database logs
- API events

Formatos:
- JSON (preferido)
- CSV
- Custom format (requiere parser)
```

---

## Consideraciones de Volumen

### Calcular EPS

```
EPS = Events Per Second

Por fuente (aproximado):
- Firewall: 100-10,000 EPS
- Windows Server: 10-100 EPS
- Endpoint: 1-50 EPS
- Web Server: 50-500 EPS

Calculo:
Total EPS = Σ(EPS por fuente × cantidad)

Ejemplo:
- 100 endpoints × 10 EPS = 1,000 EPS
- 10 servidores × 50 EPS = 500 EPS
- 2 firewalls × 5,000 EPS = 10,000 EPS
Total: 11,500 EPS
```

### Volumen Diario

```
GB/dia = EPS × 86,400 × avg_event_size / 1,000,000,000

Ejemplo:
11,500 EPS × 86,400 seg × 500 bytes
= 496 GB/dia (sin compresion)

Con compresion (10:1):
≈ 50 GB/dia almacenados
```

### Impacto en Costos

```
SIEMs cobran por:
- Volumen ingestado (GB/dia)
- Eventos (EPS)
- Usuarios
- Features

Reducir costos:
- Filtrar en origen (no enviar todo)
- Agregar donde posible
- Sampling para alto volumen
- Tiered storage
```

---

## Confiabilidad

### Buffering

```
Si SIEM no disponible:

Agent-side:
- Buffer en disco local
- Retry automatico
- Priorizar eventos criticos

SIEM-side:
- Colas de mensajes (Kafka)
- Persistencia temporal
```

### Acknowledgment

```
TCP vs UDP:

UDP:
- Fire-and-forget
- Puede perder eventos
- Menor overhead

TCP:
- Confirmacion de recepcion
- Retry si falla
- Garantia de entrega

Para seguridad: preferir TCP/TLS
```

### Monitoreo de Ingestion

```
Alertar si:
- Fuente deja de enviar
- Volumen cae significativamente
- Errores de parsing
- Queue growing

Dashboard:
- EPS por fuente
- Latencia de ingestion
- Errores
- Storage utilization
```

---

## Seguridad de Transporte

### Encriptacion

```
TLS para:
- Syslog-TLS (port 6514)
- HTTPS APIs
- Agent to Forwarder

Certificados:
- CA interna o publica
- Validacion de certificados
- Rotacion periodica
```

### Autenticacion

```
Asegurar que fuentes legitimas:

Metodos:
- Certificados mutuos (mTLS)
- API keys
- Tokens
- IP allowlisting
```

---

## Arquitectura de Ingestion

### Centralizada

```
     Todas las fuentes
            │
            ▼
    ┌───────────────┐
    │  SIEM DIRECT  │
    └───────────────┘

Simple pero:
- Punto unico de falla
- Puede saturarse
```

### Con Collectors

```
    Fuentes          Fuentes          Fuentes
       │                │                │
       ▼                ▼                ▼
  ┌─────────┐      ┌─────────┐      ┌─────────┐
  │Collector│      │Collector│      │Collector│
  │    1    │      │    2    │      │    3    │
  └────┬────┘      └────┬────┘      └────┬────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
                        ▼
               ┌────────────────┐
               │   SIEM CORE    │
               └────────────────┘

Beneficios:
- Distribuye carga
- Cercania a fuentes
- Redundancia
```

### Con Message Queue

```
    Fuentes
       │
       ▼
  ┌─────────┐
  │ Kafka/  │
  │ RabbitMQ│
  └────┬────┘
       │
       ├──────────────────┐
       ▼                  ▼
  ┌─────────┐        ┌─────────┐
  │ SIEM    │        │Archiver │
  │ Live    │        │ Cold    │
  └─────────┘        └─────────┘

Beneficios:
- Buffer durante picos
- Multiple consumers
- Replay capability
```

---

## Best Practices

```
1. NORMALIZAR EN ORIGEN
   - Usar formatos estructurados (JSON)
   - Timestamps UTC
   - Campos consistentes

2. FILTRAR INTELIGENTEMENTE
   - No enviar debug logs
   - Agregar eventos repetitivos
   - Pero no perder seguridad

3. MONITOREAR INGESTION
   - Alertas si fuente para
   - Track latencia
   - Capacity planning

4. DOCUMENTAR FUENTES
   - Que envia cada fuente
   - Formato esperado
   - Owner/contacto

5. SEGURIDAD
   - Encriptar en transito
   - Autenticar fuentes
   - Logs de acceso al SIEM
```

---

## Preguntas de Repaso

1. **Cuales son los principales metodos de ingestion de logs?**
2. **Como calculas el volumen de logs (EPS y GB/dia)?**
3. **Por que es importante el buffering en la ingestion?**

