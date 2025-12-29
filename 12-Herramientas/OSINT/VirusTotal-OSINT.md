---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 11
status: not-started
difficulty: beginner
tags:
  - herramienta
  - virustotal
  - osint
  - threat-intel
---

# VirusTotal para OSINT

## Resumen

> [!abstract] En una frase
> VirusTotal como plataforma OSINT permite investigar IPs, dominios, URLs y sus relaciones para threat intelligence y respuesta a incidentes.

---

## Mas Alla de Hashes

```
VirusTotal no es solo para archivos:

- Buscar IPs sospechosas
- Investigar dominios
- Analizar URLs
- Ver relaciones entre indicadores
- Tracking de campanas
- Threat intelligence
```

---

## Buscar IPs

```
Buscar: virustotal.com → Search → IP

Informacion disponible:
- Reputation score
- Detections
- Comunicating files (malware que contacta)
- Referrer files
- Resolutions (dominios en esa IP)
- Historical WHOIS
- ASN information
- Geolocation
- Comments de comunidad
```

### Interpretar Resultados

```
Malicious files communicating with this IP:
→ Malware conocido usa esta IP

Downloaded files:
→ Archivos descargados de esta IP

Domains resolving to this IP:
→ Dominios hostados (ahora o antes)

Passive DNS:
→ Historial de resoluciones
```

---

## Buscar Dominios

```
Buscar: evil.com

Informacion:
- Reputation
- Detections
- Subdomains
- DNS records
- WHOIS info
- Related files
- SSL certificates
- Historical data
```

### Subdomains

```
Muy util para:
- Descubrir infraestructura
- Encontrar C2 adicionales
- Identificar patrones

Ejemplo:
evil.com
├── api.evil.com
├── c2.evil.com
├── payload.evil.com
└── admin.evil.com
```

---

## Buscar URLs

```
Buscar: http://evil.com/malware.exe

O escanear:
URL tab → Submit URL

Resultados:
- Detecciones de AV/URLhaus
- Contenido descargado
- Redirects
- Final URL
- Screenshots (si disponible)
```

---

## Graph (Relaciones)

```
Funcion premium pero parcialmente visible:

Muestra relaciones:
File ←→ IP ←→ Domain ←→ Other Files

Ejemplo:
malware.exe
    │
    └──► contacts → evil.com
                       │
                       └──► resolves to → 1.2.3.4
                                            │
                                            └──► other malware contacts
```

---

## Operadores de Busqueda

```
Busquedas avanzadas:

Por comportamiento:
behaviour_network:"evil.com"

Por IP contactada:
contacted_ips:"1.2.3.4"

Por dominio contactado:
contacted_domains:"evil.com"

Por pais:
positives:10+ country:RU

Por tipo:
type:peexe

Combinar:
behaviour_network:"evil.com" AND positives:10+
```

---

## API para OSINT

```python
import requests

API_KEY = "your_key"
BASE = "https://www.virustotal.com/api/v3"

headers = {"x-apikey": API_KEY}

# Buscar IP
ip = "8.8.8.8"
r = requests.get(f"{BASE}/ip_addresses/{ip}", headers=headers)
print(r.json())

# Buscar dominio
domain = "google.com"
r = requests.get(f"{BASE}/domains/{domain}", headers=headers)
print(r.json())

# Relaciones de dominio
r = requests.get(f"{BASE}/domains/{domain}/subdomains", headers=headers)
print(r.json())
```

---

## Casos de Uso OSINT

### Investigar IP Sospechosa

```
1. Buscar IP en VT
2. Revisar:
   - Es maliciosa? (detections)
   - Que malware la contacta?
   - Que dominios resuelven ahi?
   - Geolocation, ASN
3. Pivotar:
   - Otros dominios en misma IP
   - Otros IPs del mismo malware
```

### Investigar Dominio de Phishing

```
1. Buscar dominio
2. Revisar:
   - Detections
   - Cuando fue visto
   - WHOIS (fecha creacion)
   - Certificados SSL
3. Buscar relacionados:
   - Subdomains
   - Otras campanas similares
```

### Tracking de Campana

```
1. Empezar con IOC conocido
2. Usar Graph para ver relaciones
3. Identificar:
   - Infraestructura compartida
   - Otros dominios/IPs usados
   - Variantes de malware
4. Documentar timeline
```

---

## VT Hunting

```
Livehunt (premium):
- YARA rules activas
- Notificacion de nuevos samples
- Matching en tiempo real

Retrohunt:
- Buscar en samples historicos
- Encontrar variantes previas
```

---

## Limitaciones

```
Free tier:
- 4 requests/minuto
- 500/dia
- No graph completo
- No livehunt

Consideraciones:
- No 100% completo
- Depende de submissions
- Atacante puede consultar sus IOCs
```

---

## Preguntas de Repaso

1. **Que informacion obtienes al buscar una IP?**
2. **Como encuentras subdomains de un dominio?**
3. **Que son "communicating files"?**
