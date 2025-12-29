---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 1
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - wireshark
  - network
  - pcap
---

# Wireshark Avanzado

## Resumen

> [!abstract] En una frase
> Wireshark permite analisis profundo de trafico de red con filtros avanzados, estadisticas, y extraccion de datos para investigaciones de seguridad.

---

## Filtros de Display

### Sintaxis Basica

```
Operadores:
== igual
!= diferente
> mayor
< menor
>= mayor o igual
<= menor o igual
contains contiene
matches regex

Logicos:
and, && - Y
or, || - O
not, ! - Negacion
```

### Filtros por Protocolo

```
# Solo HTTP
http

# Solo DNS
dns

# Solo TCP
tcp

# Solo trafico TLS
tls

# Solo ICMP
icmp
```

### Filtros por IP

```
# IP especifica (src o dst)
ip.addr == 192.168.1.100

# Solo origen
ip.src == 192.168.1.100

# Solo destino
ip.dst == 10.0.0.1

# Rango de IPs
ip.addr >= 192.168.1.1 and ip.addr <= 192.168.1.254

# Excluir IP
!(ip.addr == 192.168.1.1)
```

### Filtros por Puerto

```
# Puerto especifico
tcp.port == 443

# Puerto origen
tcp.srcport == 80

# Puerto destino
tcp.dstport == 22

# Rango de puertos
tcp.port >= 1 and tcp.port <= 1024
```

---

## Filtros de Seguridad

### HTTP Sospechoso

```
# POST requests
http.request.method == "POST"

# User-Agent especifico
http.user_agent contains "curl"

# Respuestas de error
http.response.code >= 400

# Downloads de ejecutables
http.content_type contains "application/x-executable"
```

### DNS Sospechoso

```
# Queries DNS
dns.flags.response == 0

# Respuestas DNS
dns.flags.response == 1

# TXT records (tunneling)
dns.qry.type == 16

# Dominios largos (DGA)
dns.qry.name matches "^.{30,}"
```

### TLS/SSL

```
# Handshakes TLS
tls.handshake

# Client Hello
tls.handshake.type == 1

# Certificados
tls.handshake.type == 11

# SNI especifico
tls.handshake.extensions_server_name contains "evil"
```

---

## Follow Streams

```
Click derecho → Follow → TCP Stream

Ver conversacion completa:
- HTTP request/response
- Datos transmitidos
- Identificar exfiltracion

Streams disponibles:
- TCP Stream
- UDP Stream
- TLS Stream (si descifrado)
- HTTP Stream
```

---

## Exportar Objetos

```
File → Export Objects → HTTP

Extrae archivos descargados:
- Executables
- Documents
- Images
- Scripts

Guardar para analisis de malware
```

---

## Estadisticas

### Conversations

```
Statistics → Conversations

Muestra:
- Comunicaciones entre IPs
- Bytes transferidos
- Paquetes
- Duracion

Identificar:
- C2 beacons (muchas conexiones cortas)
- Exfiltration (mucha data out)
- Scanning (muchos destinos)
```

### Protocol Hierarchy

```
Statistics → Protocol Hierarchy

Vista de protocolos usados:
- % de cada protocolo
- Identificar anomalias
- Protocolos no esperados
```

### Endpoints

```
Statistics → Endpoints

IPs/MACs que comunican:
- Ordenar por bytes
- Identificar heavy talkers
- Detectar anomalias
```

---

## Perfiles de Color

```
View → Coloring Rules

Crear reglas:
- Malware C2: Rojo
- DNS sospechoso: Amarillo
- Normal traffic: Verde

Ejemplo regla:
Name: Suspicious DNS
Filter: dns.qry.type == 16
Color: Yellow background
```

---

## Decryption TLS

```
Si tienes private key:
Edit → Preferences → Protocols → TLS
RSA keys list: Add key file

Si tienes SSLKEYLOGFILE:
Edit → Preferences → Protocols → TLS
(Pre)-Master-Secret log filename: path/to/keylog

Permite ver:
- HTTP inside HTTPS
- Contenido de aplicacion
- Identificar malware C2
```

---

## tshark (CLI)

```bash
# Capturar trafico
tshark -i eth0 -w capture.pcap

# Leer pcap
tshark -r capture.pcap

# Con filtro
tshark -r capture.pcap -Y "http"

# Extraer campos
tshark -r capture.pcap -T fields -e ip.src -e ip.dst

# Estadisticas
tshark -r capture.pcap -q -z conv,ip

# Extraer HTTP
tshark -r capture.pcap -Y http -T fields \
  -e http.host -e http.request.uri
```

---

## Casos de Uso en SOC

### Detectar C2

```
Indicadores:
- Conexiones periodicas (beaconing)
- Mismo destino, intervalos regulares
- User-Agent inusual
- Puertos no estandar

Filtros:
http.user_agent contains "malware"
tcp.dstport == 4444
```

### Detectar Exfiltracion

```
Indicadores:
- Mucha data outbound
- DNS tunneling (TXT records)
- POST requests grandes

Filtros:
http.request.method == "POST" and tcp.len > 5000
dns.qry.type == 16
```

### Detectar Scanning

```
Indicadores:
- Muchas IPs destino
- Muchos puertos
- SYN sin response

Filtros:
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

---

## Preguntas de Repaso

1. **Como filtras solo trafico HTTP POST?**
2. **Como exportas archivos descargados de HTTP?**
3. **Que indica trafico DNS con TXT records?**
