---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - threat-intelligence
  - iocs
  - plataformas
---

# Plataformas de IOCs

## Resumen

> [!abstract] En una frase
> Las plataformas de IOCs centralizan la recoleccion, gestion y distribucion de indicadores de compromiso, facilitando el intercambio de inteligencia entre equipos y organizaciones.

---

## VirusTotal

### Que es

```
Plataforma de analisis de malware y IOCs:
- Analiza archivos con 70+ AVs
- Analiza URLs y dominios
- Busqueda de hashes/IPs
- Grafo de relaciones
```

### Uso Basico

```
Web:
1. Ir a virustotal.com
2. Upload archivo o ingresar hash/URL
3. Ver resultados de deteccion

API:
curl --request GET \
  --url 'https://www.virustotal.com/api/v3/files/{hash}' \
  --header 'x-apikey: YOUR_API_KEY'
```

### Informacion Disponible

```
Para hashes:
- Detecciones por AV
- First/last seen
- Comportamiento (sandbox)
- Relaciones (IPs, dominios)

Para IPs/Dominios:
- Archivos comunicando
- Passive DNS
- WHOIS
- Community comments
```

### Limitaciones Free

```
- 4 lookups/min
- 500 lookups/dia
- Sin hunting
- Sin API privada
```

---

## AbuseIPDB

### Que es

```
Base de datos colaborativa de IPs maliciosas:
- Reportes de la comunidad
- Scoring de confianza
- API gratuita
```

### Uso

```bash
# Check IP
curl -G https://api.abuseipdb.com/api/v2/check \
  --data-urlencode "ipAddress=1.2.3.4" \
  -H "Key: YOUR_API_KEY" \
  -H "Accept: application/json"

# Response:
{
  "data": {
    "ipAddress": "1.2.3.4",
    "abuseConfidenceScore": 85,
    "totalReports": 42,
    "lastReportedAt": "2025-01-15T10:30:00Z"
  }
}
```

### Reportar

```bash
# Reportar IP maliciosa
curl https://api.abuseipdb.com/api/v2/report \
  -H "Key: YOUR_API_KEY" \
  -d "ip=1.2.3.4" \
  -d "categories=18,22" \
  -d "comment=SSH brute force"
```

---

## AlienVault OTX

### Que es

```
Open Threat Exchange:
- Plataforma comunitaria
- Pulses (colecciones de IOCs)
- Integraciones gratuitas
- API abierta
```

### Usar Pulses

```
1. Crear cuenta en otx.alienvault.com
2. Suscribirse a pulses relevantes
3. Descargar IOCs
4. Integrar con SIEM

Pulses populares:
- Emotet Campaign Tracking
- APT Groups Activities
- Ransomware Indicators
```

### API

```python
from OTXv2 import OTXv2

otx = OTXv2("YOUR_API_KEY")

# Buscar IP
result = otx.get_indicator_details_full(
    otx.IndicatorTypes.IPv4,
    "1.2.3.4"
)

# Obtener pulses
pulses = otx.getall()
```

---

## URLhaus (Abuse.ch)

### Que es

```
Proyecto de abuse.ch:
- URLs maliciosas
- Distribucion de malware
- Feeds gratuitos
- Sin registro
```

### Feeds

```
URLs recientes:
https://urlhaus.abuse.ch/downloads/csv_recent/

Payloads:
https://urlhaus.abuse.ch/downloads/payloads/

Online database:
https://urlhaus.abuse.ch/browse/
```

### Otros Proyectos Abuse.ch

```
MalwareBazaar:
- Samples de malware
- Hashes y metadatos
- https://bazaar.abuse.ch

ThreatFox:
- IOCs de varias fuentes
- Tagging por malware family
- https://threatfox.abuse.ch

Feodo Tracker:
- C2 de banking trojans
- https://feodotracker.abuse.ch
```

---

## MISP

### Que es

```
Malware Information Sharing Platform:
- Open source
- Self-hosted o cloud
- Compartir entre organizaciones
- Correlacion automatica
```

### Caracteristicas

```
- Eventos (colecciones de IOCs)
- Atributos (IOCs individuales)
- Galaxies (contexto: malware, actors)
- Taxonomies (etiquetas)
- Sharing groups
- Sync entre instancias
```

### Deployment

```bash
# Docker
git clone https://github.com/MISP/misp-docker.git
cd misp-docker
docker-compose up -d

# Acceder: https://localhost
# Default: admin@admin.test / admin
```

### Integracion

```python
from pymisp import PyMISP

misp = PyMISP('https://misp.local', 'API_KEY')

# Buscar eventos
events = misp.search(value='1.2.3.4')

# Agregar IOC
event = misp.new_event(
    distribution=0,
    info="Emotet campaign"
)
misp.add_attribute(event, type='ip-dst', value='1.2.3.4')
```

---

## OpenCTI

### Que es

```
Open Cyber Threat Intelligence Platform:
- Open source
- Knowledge graph
- STIX2 native
- Dashboards avanzados
```

### Caracteristicas

```
- Entidades: Threat actors, malware, campaigns
- Relaciones entre entidades
- Importar/exportar STIX
- Conectores multiples
- Analisis visual
```

### Conectores

```
Fuentes:
- MITRE ATT&CK
- AlienVault OTX
- Abuse.ch
- MISP
- OpenCTI Platform

Destinos:
- SIEM
- Email alerts
- Export files
```

---

## TheHive

### Que es

```
Plataforma de incident response:
- Case management
- Observables (IOCs)
- Cortex analyzers
- Colaboracion
```

### Cortex Analyzers

```
Analisis automatico de IOCs:
- VirusTotal
- Shodan
- PassiveTotal
- MISP lookup
- Abuse.ch
- 100+ analyzers
```

### Uso con IOCs

```
1. Crear caso en TheHive
2. Agregar observables (IOCs)
3. Run analyzers automaticamente
4. Ver resultados enriquecidos
5. Marcar como IOC si malicioso
6. Exportar a MISP si relevante
```

---

## Comparacion

```
┌─────────────┬─────────┬────────────┬───────────┐
│ Plataforma  │ Costo   │ Self-host  │ Uso       │
├─────────────┼─────────┼────────────┼───────────┤
│VirusTotal   │ Freemium│ No         │ Lookup    │
│AbuseIPDB    │ Free    │ No         │ IP reputa │
│AlienVault   │ Free    │ No         │ Pulses    │
│URLhaus      │ Free    │ No         │ URLs      │
│MISP         │ Free    │ Si         │ Sharing   │
│OpenCTI      │ Free    │ Si         │ Knowledge │
│TheHive      │ Free    │ Si         │ IR        │
└─────────────┴─────────┴────────────┴───────────┘
```

---

## Flujo Integrado

```
                    ┌─────────────┐
                    │   FUENTES   │
                    │ VT, OTX, etc│
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │    MISP     │
                    │(Centralizar)│
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌─────────┐  ┌─────────┐  ┌─────────┐
        │  SIEM   │  │ Firewall│  │   EDR   │
        │(Alertar)│  │(Bloquear)│ │(Detectar)│
        └─────────┘  └─────────┘  └─────────┘
```

---

## Preguntas de Repaso

1. **Que informacion puedes obtener de VirusTotal para un hash?**
2. **Cual es la diferencia entre MISP y OpenCTI?**
3. **Como integrarias estas plataformas en tu SOC?**

