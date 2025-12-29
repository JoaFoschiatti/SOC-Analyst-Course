---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - threat-intelligence
  - fundamentos
---

# Que es Threat Intelligence

## Resumen

> [!abstract] En una frase
> Threat Intelligence es informacion procesada y contextualizada sobre amenazas, atacantes y sus metodos que permite a las organizaciones anticipar, detectar y responder a ataques de forma proactiva.

---

## Definicion

```
Threat Intelligence = Datos + Contexto + Accion

Datos: IOCs, hashes, IPs, dominios
Contexto: Quien ataca, por que, como
Accion: Que hacer con la informacion

No es solo una lista de IPs maliciosas.
Es entender al adversario para defenderse mejor.
```

---

## Tipos de Intelligence

### Strategic

```
Audiencia: Ejecutivos, CISO, Board

Contenido:
- Tendencias de amenazas
- Riesgos para el sector
- Actores de amenaza relevantes
- Impacto al negocio

Formato:
- Reportes de alto nivel
- Presentaciones ejecutivas
- Briefings periodicos

Ejemplo:
"Los grupos APT chinos estan incrementando
ataques a empresas de tecnologia para robo
de propiedad intelectual."
```

### Tactical

```
Audiencia: SOC Managers, Security Architects

Contenido:
- TTPs (Tacticas, Tecnicas, Procedimientos)
- Patrones de ataque
- Vectores comunes
- Herramientas usadas

Formato:
- Reportes tecnicos
- Mapeo MITRE ATT&CK
- Playbooks de deteccion

Ejemplo:
"APT28 usa spear-phishing con documentos
Word que explotan CVE-2021-40444.
Deteccion: Sysmon Event 1 con Word
spawning mshta.exe"
```

### Operational

```
Audiencia: Threat Hunters, IR Teams

Contenido:
- Campanas activas
- Indicadores especificos
- Timeline de ataques
- Infraestructura de atacante

Formato:
- Intelligence reports
- Campaign tracking
- Threat briefings

Ejemplo:
"Campana activa de Emotet usando facturas
falsas. C2 servidores en 45.33.32.X/24.
Actividad detectada desde hace 2 semanas."
```

### Technical

```
Audiencia: SOC Analysts, Detection Engineers

Contenido:
- IOCs (Indicators of Compromise)
- Hashes de malware
- IPs/Dominios maliciosos
- Reglas de deteccion

Formato:
- Feeds automatizados
- STIX/TAXII
- YARA rules
- Sigma rules

Ejemplo:
SHA256: a1b2c3...
C2: evil-domain.com
IP: 192.168.1.100
```

---

## Ciclo de Intelligence

```
        ┌─────────────────┐
        │   PLANEACION    │ ← Que necesitamos saber?
        │   Y DIRECCION   │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │   RECOLECCION   │ ← Obtener datos
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │  PROCESAMIENTO  │ ← Limpiar y organizar
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │    ANALISIS     │ ← Extraer significado
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │  DISEMINACION   │ ← Distribuir
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │   FEEDBACK      │ ← Fue util?
        └────────┬────────┘
                 │
                 └──────────────► (vuelve al inicio)
```

---

## Fuentes de Intelligence

### Internas

```
- Logs de SIEM
- Alertas de EDR
- Incidentes previos
- Sandboxing interno
- Honeypots
```

### Externas

```
Feeds comerciales:
- Recorded Future
- Mandiant
- CrowdStrike
- Intel471

Open Source (OSINT):
- VirusTotal
- AlienVault OTX
- Abuse.ch
- MalwareBazaar
- URLhaus

Comunidades:
- ISACs (Information Sharing)
- Threat Exchange grupos
- Twitter/X security community
```

### Gobierno/Sector

```
- CISA (US-CERT)
- ENISA (Europa)
- National CERTs
- Sector ISACs
```

---

## Uso en el SOC

### Deteccion

```
Integrar IOCs en herramientas:
- Firewall blocklists
- Proxy URL filtering
- EDR watch lists
- SIEM correlation rules

Ejemplo:
Cuando IP X aparece en trafico
→ Generar alerta alta prioridad
```

### Investigacion

```
Enriquecer alertas con contexto:
- Esta IP es conocida maliciosa?
- Que malware usa este hash?
- Quien esta detras de este dominio?
- Que sector ataca este grupo?
```

### Hunting

```
Buscar proactivamente:
- TTPs de grupos relevantes
- IOCs de campanas activas
- Comportamientos asociados a APTs
```

---

## Formatos de Intercambio

### STIX

```
Structured Threat Information eXpression

Formato JSON para threat intel:
- Indicators
- Threat actors
- Campaigns
- Attack patterns
- Malware
- Relationships
```

### TAXII

```
Trusted Automated eXchange of Intelligence

Protocolo para transportar STIX:
- Discovery
- Collections
- Objects exchange
```

### OpenIOC

```
Framework de Mandiant:
- Formato XML
- IOCs con logica
- Soportado por herramientas Mandiant
```

---

## Valor de TI

```
Sin Threat Intelligence:
✗ Reactivo
✗ Basado en alertas conocidas
✗ Sin contexto de atacantes
✗ Mismo esfuerzo para todas las amenazas

Con Threat Intelligence:
✓ Proactivo
✓ Anticipar ataques
✓ Priorizar por relevancia
✓ Entender al adversario
✓ Mejorar defensas continuamente
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre Strategic y Technical intelligence?**
2. **Cuales son las fases del ciclo de intelligence?**
3. **Como se usa threat intelligence en el SOC?**

