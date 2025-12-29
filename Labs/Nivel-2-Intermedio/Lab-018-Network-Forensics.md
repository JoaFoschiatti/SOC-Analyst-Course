---
created: 2025-01-01
type: lab
level: 2
lab-number: 18
estimated-time: 75min
status: not-started
tags:
  - lab
  - wireshark
  - forensics
  - pcap
---

# Lab 018: Network Forensics con Wireshark

## Objetivo

Realizar analisis forense de capturas de red para investigar incidentes de seguridad.

---

## Prerequisitos

- Wireshark instalado
- PCAP de ejemplo (descargable o generado)
- Conocimiento basico de protocolos

---

## Parte 1: Obtener PCAPs de Practica

### Fuentes de PCAPs

```
Malware Traffic Analysis:
- malware-traffic-analysis.net/training-exercises.html

Wireshark Samples:
- wiki.wireshark.org/SampleCaptures

NETRESEC:
- netresec.com/?page=PcapFiles
```

### Ejercicio 1.1: Descargar PCAP

```bash
# Ejemplo: PCAP de malware-traffic-analysis
# Descargar y extraer
unzip training-exercise.pcap.zip
```

---

## Parte 2: Analisis Inicial

### Ejercicio 2.1: Estadisticas generales

```
Statistics → Capture File Properties
- Ver duracion de captura
- Total de paquetes
- Promedio de paquetes/segundo
```

### Ejercicio 2.2: Endpoints

```
Statistics → Endpoints

Revisar:
- Tab IPv4: Todas las IPs
- Ordenar por Bytes para ver quien mas trafico genera
- Identificar IPs externas vs internas
```

### Ejercicio 2.3: Conversaciones

```
Statistics → Conversations

Analizar:
- Tab TCP: Conexiones establecidas
- Ordenar por Bytes o Packets
- Buscar conexiones con muchos datos
```

### Tarea

1. Identifica las 5 IPs con mas trafico
2. Que puertos son mas usados?
3. Hay IPs externas inusuales?

---

## Parte 3: Detectar Beaconing

### Ejercicio 3.1: Conexiones periodicas

```
Statistics → Flow Graph
- Tipo: TCP Flows
- Ver patron de comunicacion

O filtrar por IP y analizar tiempos:
ip.addr == 192.168.1.100
```

### Ejercicio 3.2: Analizar intervalos

```
Buscar:
- Conexiones cada X segundos/minutos
- Misma IP destino repetidamente
- Tamano de paquetes similar

Filtro:
ip.dst == [IP_sospechosa] && tcp.flags.syn==1
```

### Tarea

1. Identifica conexiones repetitivas
2. Calcula el intervalo entre conexiones
3. Es patron de beaconing (C2)?

---

## Parte 4: Analizar DNS

### Ejercicio 4.1: Queries DNS

```
Filtro: dns

Ver:
- Dominios consultados
- Respuestas (IPs)
- Queries sin respuesta
```

### Ejercicio 4.2: DNS sospechoso

```
Buscar:
# Dominios largos (posible tunneling)
dns.qry.name.len > 50

# Queries TXT (exfiltracion)
dns.qry.type == 16

# Muchas queries a subdominios
(revisar manualmente patron de nombres)
```

### Ejercicio 4.3: Extraer dominios unicos

```
Usando tshark:
tshark -r capture.pcap -T fields -e dns.qry.name | sort | uniq

En Wireshark:
Statistics → DNS
```

### Tarea

1. Lista todos los dominios consultados
2. Hay dominios sospechosos (DGA, largos)?
3. Hay queries TXT inusuales?

---

## Parte 5: Analizar HTTP/HTTPS

### Ejercicio 5.1: Trafico HTTP

```
Filtro: http

Revisar:
- Metodos (GET, POST)
- URIs accedidas
- User-Agents
- Respuestas con archivos
```

### Ejercicio 5.2: Exportar objetos HTTP

```
File → Export Objects → HTTP

Ver:
- Archivos descargados
- Ejecutables (.exe, .dll)
- Scripts (.js, .ps1)
- Documentos (.doc, .pdf)
```

### Ejercicio 5.3: POST sospechosos

```
Filtro: http.request.method == "POST"

Buscar:
- POST a IPs directas
- POST con mucho contenido (exfiltracion)
- POST encoded/obfuscado
```

### Tarea

1. Extrae todos los objetos HTTP
2. Hay ejecutables descargados?
3. Analiza contenido de POSTs

---

## Parte 6: Analizar HTTPS/TLS

### Ejercicio 6.1: TLS Handshakes

```
Filtro: tls.handshake

Ver:
- Client Hello (SNI = dominio)
- Certificados del servidor
```

### Ejercicio 6.2: Server Name Indication

```
Filtro: tls.handshake.extensions_server_name

Ver dominios aunque trafico sea cifrado.

Usando tshark:
tshark -r capture.pcap -T fields -e tls.handshake.extensions_server_name | sort | uniq
```

### Ejercicio 6.3: Certificados sospechosos

```
Buscar:
- Self-signed certificates
- Certificados expirados
- Nombres de dominio inusuales

Filtro: x509sat.printableString
```

### Tarea

1. Lista dominios de SNI
2. Hay certificados self-signed?
3. Correlaciona con dominios de DNS

---

## Parte 7: Detectar Lateral Movement

### Ejercicio 7.1: SMB

```
Filtro: smb || smb2

Buscar:
- Acceso a shares administrativos (C$, ADMIN$)
- Tree connects
- File operations (create, read, write)
```

### Ejercicio 7.2: Movimiento RDP

```
Filtro: tcp.port == 3389

Analizar:
- Conexiones RDP entre hosts internos
- Duracion de sesiones
```

### Ejercicio 7.3: WinRM/PSRemoting

```
Filtro: tcp.port == 5985 || tcp.port == 5986

Ver conexiones de PowerShell Remoting.
```

### Tarea

1. Hay conexiones SMB entre workstations?
2. Hay RDP interno inusual?
3. Se uso PSRemoting?

---

## Parte 8: Reconstruir Timeline

### Ejercicio 8.1: Crear timeline

```
Usando evidencia:
1. Primera conexion sospechosa
2. Descarga de payload
3. Beaconing/C2
4. Lateral movement
5. Exfiltracion
```

### Ejercicio 8.2: Exportar timeline

```
File → Export Packet Dissections → As CSV

O filtrar eventos clave y exportar.
```

---

## Ejercicio Final: Investigacion de PCAP

### Scenario

PCAP contiene trafico de host infectado. Investiga:

```
1. Cual es la IP del host infectado?
2. Que DNS queries hizo?
3. Descargo archivos? Cuales?
4. A que IP se conecta el malware (C2)?
5. Hay beaconing? Cada cuanto?
6. Hubo lateral movement?
7. Se exfiltraron datos?
```

### Reporte

```markdown
# Network Forensics Report

## Capture Info
- Filename: [name]
- Duration: [time]
- Total Packets: [count]

## Infected Host
- IP: [ip]
- MAC: [mac]
- Hostname: [if available]

## Timeline
| Time | Event | Details |
|------|-------|---------|
| 10:00 | DNS Query | evil.com |
| 10:01 | HTTP GET | /malware.exe |
| 10:02 | C2 Beacon | 1.2.3.4:443 |

## IOCs Extracted
### Network
- C2 IP: [ip]
- C2 Domain: [domain]
- C2 Port: [port]

### Files
- Filename: [name]
- MD5: [hash]
- SHA256: [hash]

## Beaconing Pattern
- Interval: [X seconds/minutes]
- Destination: [ip:port]

## Lateral Movement
- [Evidence or None detected]

## Data Exfiltration
- [Evidence or None detected]

## Conclusion
[Summary of findings]

## Recommended Actions
[Containment and remediation steps]
```

---

## Verificacion

Responde:
1. Como identificas beaconing en PCAP?
2. Que buscas en DNS para detectar tunneling?
3. Como exportas archivos de trafico HTTP?
4. Que protocolo indica lateral movement en Windows?

---

## Herramientas Adicionales

```
Zeek (Bro):
zeek -r capture.pcap
# Genera logs estructurados

NetworkMiner:
- GUI para extraer archivos
- Reconstruye sesiones
- Identifica hosts

Tshark:
# Extraer campos especificos
tshark -r cap.pcap -T fields -e ip.src -e ip.dst -e http.host
```
