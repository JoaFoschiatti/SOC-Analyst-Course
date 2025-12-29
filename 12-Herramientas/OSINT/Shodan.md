---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 12
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - shodan
  - osint
  - recon
---

# Shodan

## Resumen

> [!abstract] En una frase
> Shodan es un motor de busqueda de dispositivos conectados a internet, permitiendo descubrir servidores, IoT, y servicios expuestos.

---

## Que es Shodan

```
"Search engine for Internet-connected devices"

Escanea internet y cataloga:
- Servicios abiertos
- Banners de servicios
- Versiones de software
- Certificados SSL
- Vulnerabilidades
- Configuraciones

Util para:
- Reconnaissance
- Vulnerability assessment
- Threat intel
- Attack surface discovery
```

---

## Busqueda Basica

```
shodan.io → Buscar

Ejemplos:
- apache              (servidores Apache)
- nginx country:MX    (nginx en Mexico)
- port:22             (SSH abierto)
- org:"Company Name"  (por organizacion)
```

---

## Filtros de Busqueda

### Por Host

```
ip:8.8.8.8           IP especifica
hostname:example.com  Por hostname
net:192.168.0.0/16   Rango de red
org:"Microsoft"      Por organizacion
asn:AS15169          Por ASN
```

### Por Puerto/Servicio

```
port:22              SSH
port:3389            RDP
port:445             SMB
port:21              FTP
product:nginx        Producto especifico
```

### Por Ubicacion

```
country:US           Pais
city:"New York"      Ciudad
region:"California"  Region
```

### Por Contenido

```
title:"Login"        Titulo de pagina
html:"password"      Contenido HTML
http.status:200      Status code
ssl.cert.subject.CN:"*.example.com"  Certificados
```

---

## Busquedas para SOC

### Servicios Expuestos

```
# RDP abierto de tu org
port:3389 org:"Tu Organizacion"

# SSH abierto
port:22 org:"Tu Organizacion"

# Databases expuestas
port:3306 org:"Tu Organizacion"  # MySQL
port:27017 org:"Tu Organizacion" # MongoDB
port:5432 org:"Tu Organizacion"  # PostgreSQL
```

### Vulnerabilidades

```
# Sistemas vulnerables a EternalBlue
"SMB" port:445 os:"Windows" vuln:ms17-010

# Apache Struts vulnerable
"Apache Struts" vuln:CVE-2017-5638

# Buscar por CVE
vuln:CVE-2021-44228  # Log4j
```

### IoT/Camaras

```
# Camaras web
webcam

# DVRs
"DVR" port:554

# Impresoras
"Printer Type:"
```

---

## Interpretar Resultados

```
Para cada resultado:

IP: 1.2.3.4
Hostname: server.example.com
Organization: Example Corp
ASN: AS12345
Country: US
Open Ports: 22, 80, 443

Port 80:
  HTTP/1.1 200 OK
  Server: nginx/1.18.0

Vulnerabilities:
  CVE-2021-3449 (verified)
```

---

## CLI

```bash
# Instalar
pip install shodan

# Configurar API key
shodan init YOUR_API_KEY

# Buscar
shodan search apache

# Info de IP
shodan host 8.8.8.8

# Estadisticas
shodan stats --facets country apache

# Download resultados
shodan download results.json.gz "apache country:US"
```

---

## API

```python
import shodan

api = shodan.Shodan('YOUR_API_KEY')

# Buscar
results = api.search('apache')
for result in results['matches']:
    print(f"{result['ip_str']}: {result['port']}")

# Info de IP
host = api.host('8.8.8.8')
print(host['org'])
print(host['ports'])
print(host.get('vulns', []))
```

---

## Shodan para SOC

### Verificar Exposicion

```
1. Identificar IPs de la organizacion
2. Buscar: net:YOUR_RANGE
3. Revisar:
   - Servicios expuestos
   - Versiones vulnerables
   - Configuraciones inseguras
```

### Investigar IP Sospechosa

```
1. shodan host IP_sospechosa
2. Ver:
   - Que servicios corre
   - Organizacion
   - Historial
   - Vulnerabilidades
```

### Monitor (Premium)

```
Alertas cuando:
- Nuevos puertos abiertos
- Nuevas vulnerabilidades
- Cambios en configuracion
```

---

## Ejemplos Practicos

### Encontrar Login Pages Expuestos

```
title:"login" org:"Tu Org"
title:"admin" org:"Tu Org"
http.title:"Dashboard"
```

### Encontrar Bases de Datos

```
product:"MongoDB" org:"Tu Org"
product:"Elasticsearch" org:"Tu Org"
product:"Redis" org:"Tu Org"
```

### Encontrar VPNs

```
product:"OpenVPN" org:"Tu Org"
product:"Cisco AnyConnect" org:"Tu Org"
```

---

## Consideraciones Eticas

```
⚠️ Solo buscar:
- Tu propia infraestructura
- Con autorizacion
- Para fines legitimos

NO usar para:
- Atacar sistemas ajenos
- Exploitation sin autorizacion
- Recon para ataques
```

---

## Preguntas de Repaso

1. **Como buscas todos los servicios de una organizacion?**
2. **Que filtro usas para buscar vulnerabilidades?**
3. **Como verificas que RDP esta expuesto?**
