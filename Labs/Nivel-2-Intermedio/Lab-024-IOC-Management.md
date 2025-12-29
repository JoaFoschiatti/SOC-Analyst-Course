---
created: 2025-01-01
type: lab
level: 2
lab-number: 24
estimated-time: 60min
status: not-started
tags:
  - lab
  - ioc
  - threat-intel
  - stix
---

# Lab 024: Gestion de IOCs

## Objetivo

Aprender a recolectar, procesar y utilizar Indicators of Compromise (IOCs).

---

## Prerequisitos

- Acceso a feeds de threat intel
- Python (opcional)
- SIEM para importar IOCs

---

## Parte 1: Tipos de IOCs

### Clasificacion

```
NETWORK IOCs:
- IP addresses
- Domain names
- URLs
- CIDR ranges
- Ports

HOST IOCs:
- File hashes (MD5, SHA1, SHA256)
- File names/paths
- Registry keys
- Mutex names
- Process names

EMAIL IOCs:
- Sender addresses
- Subject lines
- Attachment names/hashes

BEHAVIORAL IOCs:
- Command lines
- User agents
- JA3 fingerprints
```

---

## Parte 2: Fuentes de IOCs

### Ejercicio 2.1: Feeds gratuitos

```
Abuse.ch:
- URLhaus: urlhaus.abuse.ch
- MalwareBazaar: bazaar.abuse.ch
- ThreatFox: threatfox.abuse.ch

AlienVault OTX:
- otx.alienvault.com

CIRCL:
- circl.lu/services/passive-dns/

Feodo Tracker:
- feodotracker.abuse.ch

SSL Blacklist:
- sslbl.abuse.ch
```

### Ejercicio 2.2: Descargar feed

```bash
# URLhaus - URLs maliciosas
curl -s https://urlhaus.abuse.ch/downloads/csv/ | head -50

# ThreatFox - IOCs recientes
curl -s https://threatfox.abuse.ch/export/json/recent/ | python3 -m json.tool | head

# Feodo Tracker - C2 IPs
curl -s https://feodotracker.abuse.ch/downloads/ipblocklist.txt
```

### Tarea

1. Descarga IOCs de URLhaus
2. Descarga IPs de Feodo Tracker
3. Cuenta cuantos indicadores hay

---

## Parte 3: Formato STIX/TAXII

### Ejercicio 3.1: Entender STIX

```json
{
    "type": "indicator",
    "spec_version": "2.1",
    "id": "indicator--a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "created": "2024-01-01T00:00:00.000Z",
    "modified": "2024-01-01T00:00:00.000Z",
    "name": "Malicious IP",
    "description": "C2 server for malware XYZ",
    "pattern": "[ipv4-addr:value = '1.2.3.4']",
    "pattern_type": "stix",
    "valid_from": "2024-01-01T00:00:00.000Z",
    "kill_chain_phases": [
        {
            "kill_chain_name": "mitre-attack",
            "phase_name": "command-and-control"
        }
    ],
    "labels": ["malicious-activity", "c2"]
}
```

### Ejercicio 3.2: TAXII Client

```python
from taxii2client.v20 import Collection, as_pages

# Conectar a TAXII server
collection = Collection(
    "https://taxii.server.com/api/collections/collection-id/",
    user="user",
    password="pass"
)

# Obtener objetos
for bundle in as_pages(collection.get_objects, per_request=50):
    for obj in bundle.get("objects", []):
        print(obj.get("type"), obj.get("name"))
```

### Tarea

1. Identifica un TAXII feed publico
2. Explora la estructura STIX
3. Extrae IOCs del feed

---

## Parte 4: Procesar IOCs

### Ejercicio 4.1: Script de extraccion

```python
#!/usr/bin/env python3
import re
import sys

def extract_iocs(text):
    """Extrae IOCs de texto"""
    iocs = {
        'ips': [],
        'domains': [],
        'hashes_md5': [],
        'hashes_sha256': [],
        'urls': []
    }

    # IPs
    ip_pattern = r'\b(?:\d{1,3}\.){3}\d{1,3}\b'
    iocs['ips'] = list(set(re.findall(ip_pattern, text)))

    # Domains
    domain_pattern = r'\b(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,}\b'
    iocs['domains'] = list(set(re.findall(domain_pattern, text, re.I)))

    # MD5
    md5_pattern = r'\b[a-f0-9]{32}\b'
    iocs['hashes_md5'] = list(set(re.findall(md5_pattern, text, re.I)))

    # SHA256
    sha256_pattern = r'\b[a-f0-9]{64}\b'
    iocs['hashes_sha256'] = list(set(re.findall(sha256_pattern, text, re.I)))

    # URLs
    url_pattern = r'https?://[^\s<>"{}|\\^`\[\]]+'
    iocs['urls'] = list(set(re.findall(url_pattern, text)))

    return iocs

# Uso
text = open(sys.argv[1]).read()
iocs = extract_iocs(text)
for ioc_type, values in iocs.items():
    print(f"\n{ioc_type.upper()}:")
    for v in values[:10]:  # Primeros 10
        print(f"  {v}")
```

### Ejercicio 4.2: Deduplicar y validar

```python
def validate_ip(ip):
    """Valida que IP sea publica"""
    import ipaddress
    try:
        addr = ipaddress.ip_address(ip)
        return not (addr.is_private or addr.is_loopback or addr.is_reserved)
    except:
        return False

def validate_domain(domain):
    """Valida formato de dominio"""
    # Excluir dominios comunes
    excluded = ['microsoft.com', 'google.com', 'amazon.com']
    return domain.lower() not in excluded

# Filtrar IOCs validos
valid_ips = [ip for ip in iocs['ips'] if validate_ip(ip)]
valid_domains = [d for d in iocs['domains'] if validate_domain(d)]
```

### Tarea

1. Crea script de extraccion de IOCs
2. Procesa un reporte de threat intel
3. Genera lista limpia de IOCs

---

## Parte 5: Enriquecer IOCs

### Ejercicio 5.1: VirusTotal API

```python
import requests

VT_API_KEY = "tu_api_key"

def check_virustotal(ioc, ioc_type):
    """Consulta VirusTotal"""
    base_url = "https://www.virustotal.com/api/v3"

    if ioc_type == "ip":
        url = f"{base_url}/ip_addresses/{ioc}"
    elif ioc_type == "domain":
        url = f"{base_url}/domains/{ioc}"
    elif ioc_type == "hash":
        url = f"{base_url}/files/{ioc}"

    headers = {"x-apikey": VT_API_KEY}
    response = requests.get(url, headers=headers)

    if response.status_code == 200:
        data = response.json()
        stats = data.get("data", {}).get("attributes", {}).get("last_analysis_stats", {})
        return {
            "malicious": stats.get("malicious", 0),
            "suspicious": stats.get("suspicious", 0),
            "harmless": stats.get("harmless", 0)
        }
    return None
```

### Ejercicio 5.2: AbuseIPDB

```python
def check_abuseipdb(ip):
    """Consulta AbuseIPDB"""
    url = "https://api.abuseipdb.com/api/v2/check"
    headers = {
        "Key": "tu_api_key",
        "Accept": "application/json"
    }
    params = {"ipAddress": ip, "maxAgeInDays": 90}

    response = requests.get(url, headers=headers, params=params)
    if response.status_code == 200:
        data = response.json().get("data", {})
        return {
            "abuse_confidence": data.get("abuseConfidenceScore"),
            "total_reports": data.get("totalReports"),
            "country": data.get("countryCode")
        }
    return None
```

### Tarea

1. Enriquece 10 IPs con VT
2. Consulta AbuseIPDB
3. Agrega contexto a tus IOCs

---

## Parte 6: Almacenar IOCs

### Ejercicio 6.1: Formato CSV

```csv
type,value,source,first_seen,last_seen,confidence,tags
ip,1.2.3.4,ThreatFox,2024-01-01,2024-01-15,high,c2;emotet
domain,evil.com,VirusTotal,2024-01-10,2024-01-10,medium,phishing
sha256,abc123...,MalwareBazaar,2024-01-05,2024-01-05,high,ransomware
```

### Ejercicio 6.2: Formato JSON

```json
{
    "iocs": [
        {
            "type": "ip",
            "value": "1.2.3.4",
            "source": "ThreatFox",
            "first_seen": "2024-01-01",
            "last_seen": "2024-01-15",
            "confidence": "high",
            "tags": ["c2", "emotet"],
            "context": {
                "vt_detections": 15,
                "abuse_score": 100
            }
        }
    ],
    "metadata": {
        "generated": "2024-01-15T10:00:00Z",
        "count": 150,
        "sources": ["ThreatFox", "URLhaus"]
    }
}
```

### Tarea

1. Crea base de datos de IOCs en CSV
2. Agrega campos de contexto
3. Implementa tracking de fechas

---

## Parte 7: Importar a SIEM

### Ejercicio 7.1: Splunk Lookup

```spl
# Crear lookup table
| inputlookup ioc_list.csv

# Buscar matches
index=* [| inputlookup ioc_list.csv | rename value as src_ip | fields src_ip]
| table _time, src_ip, dest_ip, action
```

### Ejercicio 7.2: Elastic

```json
// Crear threat intel index
PUT /threat-intel
{
    "mappings": {
        "properties": {
            "type": {"type": "keyword"},
            "value": {"type": "keyword"},
            "source": {"type": "keyword"},
            "timestamp": {"type": "date"}
        }
    }
}

// Query con enrichment
GET /logs/_search
{
    "query": {
        "bool": {
            "must": [
                {"terms": {"source.ip": ["1.2.3.4", "5.6.7.8"]}}
            ]
        }
    }
}
```

### Tarea

1. Prepara IOCs para tu SIEM
2. Importa como lookup/enrichment
3. Crea alerta de match

---

## Parte 8: Lifecycle de IOCs

### Ejercicio 8.1: Gestion temporal

```python
from datetime import datetime, timedelta

def update_ioc_status(ioc):
    """Actualiza estado de IOC"""
    now = datetime.now()
    last_seen = datetime.fromisoformat(ioc['last_seen'])
    age = (now - last_seen).days

    if age > 90:
        ioc['status'] = 'expired'
    elif age > 30:
        ioc['status'] = 'aging'
    else:
        ioc['status'] = 'active'

    return ioc
```

### Ejercicio 8.2: Workflow

```
IOC Lifecycle:
1. Collection → Recolectar de feeds
2. Validation → Verificar formato
3. Enrichment → Agregar contexto
4. Deduplication → Eliminar duplicados
5. Storage → Guardar en DB
6. Distribution → Enviar a SIEM/EDR
7. Monitoring → Alertar en matches
8. Expiration → Retirar IOCs viejos
```

---

## Ejercicio Final: Plataforma IOC

### Requerimiento

Crear mini-plataforma de IOCs:

```
1. Script que descarga IOCs de 3 feeds
2. Procesa y normaliza formato
3. Enriquece con VT (opcional)
4. Exporta a CSV para SIEM
5. Genera reporte de estadisticas
```

### Estructura

```
ioc_platform/
├── collectors/
│   ├── urlhaus.py
│   ├── feodotracker.py
│   └── threatfox.py
├── processors/
│   ├── validator.py
│   └── enricher.py
├── exporters/
│   ├── csv_export.py
│   └── stix_export.py
├── iocs/
│   ├── raw/
│   └── processed/
└── main.py
```

### Salida esperada

```
=== IOC Collection Report ===
Date: 2024-01-15
Sources: URLhaus, Feodo, ThreatFox

Summary:
- IPs: 234
- Domains: 567
- URLs: 890
- Hashes: 123

By Malware Family:
- Emotet: 45
- QakBot: 32
- IcedID: 28

Exported to: iocs/processed/2024-01-15.csv
```

---

## Verificacion

Responde:
1. Que es la diferencia entre IOC y TTP?
2. Como validas que un IOC es legitimo?
3. Por que los IOCs expiran?
4. Que es STIX/TAXII?

---

## Recursos

```
Feeds gratuitos:
- abuse.ch (URLhaus, ThreatFox, Feodo)
- AlienVault OTX
- CIRCL
- EmergingThreats

APIs:
- VirusTotal
- AbuseIPDB
- Shodan
- GreyNoise

Plataformas:
- MISP (Open Source TI Platform)
- OpenCTI
- TheHive
```
