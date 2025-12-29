---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 5
status: not-started
difficulty: intermediate
tags:
  - concepto
  - threat-intelligence
  - iocs
  - operacional
---

# Trabajar con IOCs

## Resumen

> [!abstract] En una frase
> Trabajar efectivamente con IOCs requiere procesos para ingestar, validar, enriquecer, integrar en herramientas de seguridad y mantener actualizados los indicadores.

---

## Ciclo de Vida de IOCs

```
┌─────────────┐
│  INGESTAR   │ ← Obtener de fuentes
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   VALIDAR   │ ← Verificar calidad
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  ENRIQUECER │ ← Agregar contexto
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  INTEGRAR   │ ← Pushear a tools
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   ACTUAR    │ ← Alertar/bloquear
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  DEPRECAR   │ ← Retirar viejos
└─────────────┘
```

---

## Ingestar IOCs

### Fuentes Automaticas

```
TAXII Feeds:
# Configurar cliente TAXII
taxii-client --url https://feeds.example.com/taxii/
             --collection malware-iocs

APIs:
# VirusTotal
curl "https://www.virustotal.com/api/v3/files/{hash}" \
     -H "x-apikey: $API_KEY"

# AbuseIPDB
curl "https://api.abuseipdb.com/api/v2/check?ipAddress=1.2.3.4" \
     -H "Key: $API_KEY"
```

### Fuentes Manuales

```
De reportes PDF:
1. Leer reporte de vendor
2. Extraer IOCs manualmente
3. Usar herramientas de extraccion:
   - IOCextract
   - ioc-finder
   - Cortex Analyzer

De incidentes:
1. Obtener artefactos de IR
2. Analizar en sandbox
3. Extraer IOCs del analisis
```

### Formato STIX

```json
{
  "type": "indicator",
  "spec_version": "2.1",
  "id": "indicator--a12b3c4d-...",
  "created": "2025-01-15T00:00:00.000Z",
  "modified": "2025-01-15T00:00:00.000Z",
  "name": "Emotet C2",
  "pattern": "[ipv4-addr:value = '45.33.32.156']",
  "pattern_type": "stix",
  "valid_from": "2025-01-15T00:00:00.000Z",
  "labels": ["malicious-activity", "c2"]
}
```

---

## Validar IOCs

### Checklist de Validacion

```
□ Formato correcto?
  - IP valida
  - Hash longitud correcta
  - Dominio resuelve

□ Fuente confiable?
  - Vendor reconocido
  - Comunidad verificada
  - Interno de IR

□ Timestamp reciente?
  - IOC de esta semana/mes
  - No de hace años

□ Contexto disponible?
  - Sabemos para que malware?
  - Que campana?
```

### Validacion Tecnica

```bash
# Validar formato IP
echo "192.168.1.1" | grep -E '^[0-9]{1,3}(\.[0-9]{1,3}){3}$'

# Validar hash SHA256
echo "a1b2c3..." | grep -E '^[a-fA-F0-9]{64}$'

# Verificar dominio existe
nslookup evil-domain.com

# Verificar IP reputacion
curl "https://api.abuseipdb.com/api/v2/check?ipAddress=1.2.3.4"
```

### Deduplicacion

```python
# Ejemplo Python
iocs = load_iocs()
unique_iocs = list(set(iocs))

# O usando herramienta
cat iocs.txt | sort -u > unique_iocs.txt
```

---

## Enriquecer IOCs

### Fuentes de Enriquecimiento

```
Para IPs:
- GeoIP (pais, ciudad)
- ASN/ISP
- Reputation scores
- WHOIS
- Passive DNS

Para Dominios:
- WHOIS
- Registrar info
- Fecha creacion
- Passive DNS
- Subdominios

Para Hashes:
- VirusTotal detections
- Malware family
- First/last seen
- Submission country
```

### Ejemplo de Enriquecimiento

```
IOC Original:
45.33.32.156

Enriquecido:
{
  "ip": "45.33.32.156",
  "geo": {
    "country": "United States",
    "city": "San Francisco",
    "asn": "AS12345",
    "isp": "Digital Ocean"
  },
  "reputation": {
    "virustotal": "10/90 malicious",
    "abuseipdb": "85% confidence"
  },
  "passive_dns": [
    "evil1.com",
    "evil2.net"
  ],
  "first_seen": "2025-01-01",
  "last_seen": "2025-01-15",
  "tags": ["c2", "emotet"]
}
```

---

## Integrar IOCs

### En SIEM

```spl
# Splunk - Lookup table
| lookup threat_iocs.csv ip AS src_ip OUTPUT threat_name, confidence
| where isnotnull(threat_name)

# Elastic - Threat Intel module
{
  "query": {
    "match": {
      "threat.indicator.ip": "45.33.32.156"
    }
  }
}
```

### En Firewall

```
# Palo Alto - EDL (External Dynamic List)
https://myserver/blocklist.txt

# Contenido del archivo:
45.33.32.156
evil-domain.com
1.2.3.4/24

# Configurar regla que bloquee EDL
```

### En Proxy

```
# Bloquear dominios
evil-domain.com
*.malware.net
phishing-site.org

# Configurar en proxy
Category: Custom Blocked
Action: Block
Log: Yes
```

### En EDR

```
# CrowdStrike - Custom IOCs
Indicator: a1b2c3d4... (SHA256)
Type: SHA256
Action: Detect
Severity: High
Description: "Emotet dropper"

# Defender for Endpoint
Add-MpPreference -ThreatIDDefaultAction_Ids a1b2c3...
```

---

## Automatizacion

### MISP

```
MISP = Malware Information Sharing Platform

Funciones:
- Almacenar IOCs
- Correlacionar eventos
- Compartir con partners
- Exportar a herramientas

Integracion:
- SIEM (push/pull)
- Firewalls (blocklists)
- EDR (watchlists)
```

### TheHive + Cortex

```
TheHive:
- Gestion de casos
- Almacenar IOCs de incidentes

Cortex:
- Analisis automatizado
- Enriquecimiento
- Respuesta automatizada

Analyzers:
- VirusTotal
- Shodan
- Abuse.ch
- PassiveTotal
```

### Script de Automatizacion

```python
#!/usr/bin/env python3
# Ejemplo: Ingestar y pushear IOCs

import requests

# 1. Obtener IOCs de feed
response = requests.get("https://feed.example.com/iocs.json")
iocs = response.json()

# 2. Validar y enriquecer
validated = []
for ioc in iocs:
    if validate_ioc(ioc):
        enriched = enrich_ioc(ioc)
        validated.append(enriched)

# 3. Pushear a SIEM
for ioc in validated:
    push_to_siem(ioc)

# 4. Pushear a Firewall
update_blocklist(validated)

print(f"Processed {len(validated)} IOCs")
```

---

## Deprecar IOCs

### Cuando Retirar

```
Criterios:
- Edad > 90 dias sin actividad
- Infraestructura takedown confirmado
- Falsos positivos recurrentes
- Ya no relevante para la org
```

### Proceso

```
1. Identificar IOCs viejos
2. Verificar si aun activos
3. Revisar FP reports
4. Mover a "deprecated" (no eliminar)
5. Remover de blocklists activas
6. Documentar razon
```

---

## Mejores Practicas

```
✓ Automatizar donde posible
✓ Validar antes de integrar
✓ Mantener contexto (tags, source)
✓ Revisar y deprecar regularmente
✓ Medir efectividad (detections)
✓ Priorizar por relevancia

✗ Evitar:
- Integrar sin validar
- Nunca deprecar
- Ignorar falsos positivos
- Sin contexto/fuente
```

---

## Preguntas de Repaso

1. **Cuales son las fases del ciclo de vida de IOCs?**
2. **Que informacion se agrega al enriquecer un IOC?**
3. **Cuando se debe deprecar un IOC?**

