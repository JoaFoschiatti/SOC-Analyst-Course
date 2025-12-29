---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - wireshark
  - network
  - pcap
---

# Wireshark Filters Cheatsheet

## Capture Filters (antes de capturar)

```
# Por host
host 192.168.1.100
src host 192.168.1.100
dst host 192.168.1.100

# Por red
net 192.168.1.0/24

# Por puerto
port 80
port 443
portrange 1-1024
src port 80
dst port 443

# Por protocolo
tcp
udp
icmp

# Combinaciones
host 192.168.1.100 and port 80
tcp and port 443
not arp
```

## Display Filters (despues de capturar)

### Por IP

```
ip.addr == 192.168.1.100
ip.src == 192.168.1.100
ip.dst == 192.168.1.100
ip.addr == 192.168.1.0/24

# Excluir
!(ip.addr == 192.168.1.100)
```

### Por Puerto

```
tcp.port == 80
tcp.port == 443
tcp.srcport == 80
tcp.dstport == 443
udp.port == 53
tcp.port in {80, 443, 8080}
```

### Por Protocolo

```
http
https
tls
dns
ftp
ssh
smtp
icmp
arp
dhcp
```

### TCP Flags

```
tcp.flags.syn == 1
tcp.flags.ack == 1
tcp.flags.fin == 1
tcp.flags.rst == 1

# SYN sin ACK (inicio conexion)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Solo SYN,ACK
tcp.flags == 0x012
```

## HTTP

```
http
http.request
http.response
http.request.method == "GET"
http.request.method == "POST"
http.request.uri contains "/login"
http.host == "example.com"
http.host contains "evil"
http.response.code == 200
http.response.code == 404
http.response.code >= 400
http.user_agent contains "curl"
http.content_type contains "executable"
```

## DNS

```
dns
dns.qry.name == "evil.com"
dns.qry.name contains "malware"
dns.qry.type == 1          # A record
dns.qry.type == 28         # AAAA
dns.qry.type == 16         # TXT
dns.flags.response == 1    # Responses
dns.flags.response == 0    # Queries
```

## TLS/SSL

```
tls
tls.handshake
tls.handshake.type == 1    # Client Hello
tls.handshake.type == 2    # Server Hello
tls.handshake.extensions_server_name contains "domain"
ssl.handshake.extensions_server_name
```

## SMB

```
smb
smb2
smb2.cmd == 5              # Tree Connect
smb2.filename contains ".exe"
```

## Operadores

```
# Comparacion
==    # Igual
!=    # No igual
>     # Mayor que
<     # Menor que
>=    # Mayor o igual
<=    # Menor o igual

# Logicos
&&    # AND
||    # OR
!     # NOT
and
or
not

# Contains/Matches
contains "string"
matches "regex"
```

## Filtros Utiles para Seguridad

```
# Escaneo de puertos (muchos SYN)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# DNS a TXT (posible tunneling)
dns.qry.type == 16

# HTTP a IP directa (no dominio)
http && ip.dst != dns

# POST grande (posible exfiltracion)
http.request.method == "POST" && http.content_length > 10000

# User agents sospechosos
http.user_agent contains "curl" ||
http.user_agent contains "wget" ||
http.user_agent contains "python"

# Conexiones a puertos no estandar
tcp.port != 80 && tcp.port != 443 && tcp.port != 53

# Trafico sin DNS previo
# (Analizar manualmente)
```

## Estadisticas

```
# Menu Statistics
Statistics → Endpoints
Statistics → Conversations
Statistics → Protocol Hierarchy
Statistics → HTTP → Requests
Statistics → DNS
```

## Exportar

```
# Objetos HTTP
File → Export Objects → HTTP

# Seguir stream
Click derecho → Follow → TCP/HTTP/TLS Stream

# Exportar paquetes
File → Export Specified Packets
```

## Coloring Rules

```
# Crear regla de color
View → Coloring Rules
- Malware domains: dns.qry.name contains "evil" (Red)
- HTTP errors: http.response.code >= 400 (Yellow)
```

## tshark (CLI)

```bash
# Leer PCAP
tshark -r file.pcap

# Filtrar
tshark -r file.pcap -Y "http"

# Extraer campos
tshark -r file.pcap -T fields -e ip.src -e ip.dst -e http.host

# Estadisticas
tshark -r file.pcap -q -z endpoints,ip
tshark -r file.pcap -q -z conv,tcp

# Exportar a JSON
tshark -r file.pcap -T json > output.json
```
