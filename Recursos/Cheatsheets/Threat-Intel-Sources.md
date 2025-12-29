---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - threat-intel
  - feeds
  - ioc
---

# Threat Intelligence Sources Cheatsheet

## IOC Feeds Gratuitos

### abuse.ch

| Feed | URL | Tipo |
|------|-----|------|
| URLhaus | urlhaus.abuse.ch | URLs maliciosas |
| MalwareBazaar | bazaar.abuse.ch | Samples malware |
| ThreatFox | threatfox.abuse.ch | IOCs variados |
| Feodo Tracker | feodotracker.abuse.ch | C2 de Feodo/Dridex |
| SSL Blacklist | sslbl.abuse.ch | Certificados maliciosos |

### AlienVault OTX

```
URL: otx.alienvault.com
Tipo: Pulses con IOCs
API: Si
Formatos: STIX, CSV, JSON
```

### Otros Feeds

| Fuente | URL | Contenido |
|--------|-----|-----------|
| PhishTank | phishtank.com | URLs phishing |
| OpenPhish | openphish.com | URLs phishing |
| Malware Domain List | malwaredomainlist.com | Dominios |
| CIRCL | circl.lu | Passive DNS |
| Emerging Threats | rules.emergingthreats.net | Suricata rules |

## Plataformas de Analisis

### VirusTotal

```
URL: virustotal.com
Buscar: Hashes, IPs, Domains, URLs
API: Si (gratuita con limites)
Uso: Verificar reputacion de IOCs
```

### URLScan.io

```
URL: urlscan.io
Uso: Analizar URLs sin visitarlas
Captura: Screenshot, DOM, recursos
API: Si
```

### AbuseIPDB

```
URL: abuseipdb.com
Uso: Reputacion de IPs
API: Si
Datos: Reports, confidence score
```

### Shodan

```
URL: shodan.io
Uso: Buscar dispositivos expuestos
API: Si
Datos: Puertos, servicios, banners
```

### GreyNoise

```
URL: greynoise.io
Uso: Identificar scanners/ruido
API: Si
Datos: Clasificacion de IPs
```

## Frameworks y Standards

### MITRE ATT&CK

```
URL: attack.mitre.org
Uso: Framework de TTPs
Navigator: mitre-attack.github.io/attack-navigator
Datos: Tacticas, tecnicas, procedimientos
```

### STIX/TAXII

```
STIX: Formato de TI estructurado
TAXII: Protocolo de intercambio
Version actual: STIX 2.1

Objetos STIX:
- Indicator
- Observable
- Malware
- Attack Pattern
- Threat Actor
- Campaign
```

## Sandboxes Online

| Sandbox | URL | Tipo |
|---------|-----|------|
| Any.Run | any.run | Interactivo |
| Hybrid Analysis | hybrid-analysis.com | Automatico |
| Joe Sandbox | joesandbox.com | Automatico |
| Triage | tria.ge | Gratis |
| VirusTotal | virustotal.com | Basico |

## Reportes y Noticias

### Blogs de Vendors

```
- Mandiant (Google)
- CrowdStrike
- Cisco Talos
- Palo Alto Unit 42
- Microsoft Security
- Kaspersky SecureList
- ESET
- Trend Micro
- Sophos
```

### Noticias

```
- Krebs on Security
- The Hacker News
- Bleeping Computer
- Dark Reading
- Threatpost
- SC Media
```

### Reportes

```
- Verizon DBIR
- Mandiant M-Trends
- CrowdStrike Threat Report
- Microsoft Digital Defense Report
- ENISA Threat Landscape
```

## APIs Utiles

### VirusTotal API

```python
import requests

VT_API_KEY = "your_key"
hash = "abc123..."

url = f"https://www.virustotal.com/api/v3/files/{hash}"
headers = {"x-apikey": VT_API_KEY}
response = requests.get(url, headers=headers)
```

### AbuseIPDB API

```python
import requests

API_KEY = "your_key"
ip = "1.2.3.4"

url = "https://api.abuseipdb.com/api/v2/check"
headers = {"Key": API_KEY}
params = {"ipAddress": ip}
response = requests.get(url, headers=headers, params=params)
```

### Shodan API

```python
import shodan

api = shodan.Shodan("your_key")
result = api.host("1.2.3.4")
print(result)
```

## OSINT Tools

### Passive DNS

```
- SecurityTrails
- PassiveTotal (RiskIQ)
- CIRCL Passive DNS
- VirusTotal
```

### Whois

```
- whois.domaintools.com
- who.is
- whois CLI
```

### Certificate Search

```
- crt.sh
- Censys
- SSL Labs
```

## Community Resources

```
SANS ISC: isc.sans.edu
MISP Feeds: misp-project.org
OTX Pulses: otx.alienvault.com
Twitter: #infosec #threatintel
Reddit: r/netsec r/blueteamsec
```

## Quick Lookup Workflow

```
1. Hash → VirusTotal
2. IP → AbuseIPDB, VirusTotal, GreyNoise
3. Domain → VirusTotal, URLScan, PassiveDNS
4. URL → URLScan, VirusTotal, PhishTank
5. Email → EmailRep.io, abuse.ch
```
