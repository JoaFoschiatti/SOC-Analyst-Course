---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 5
status: not-started
difficulty: advanced
tags:
  - herramienta
  - zeek
  - network
  - ids
---

# Zeek (Bro)

## Resumen

> [!abstract] En una frase
> Zeek es un framework de analisis de trafico de red que genera logs estructurados de conexiones, protocolos y comportamiento para deteccion y forense.

---

## Que es Zeek

```
Anteriormente conocido como "Bro"

Framework de Network Security Monitoring:
- Genera logs estructurados
- Analiza protocolos
- Scripting extensible
- Detection framework

No es:
- IDS tradicional (no alertas por defecto)
- Firewall
- Full packet capture (aunque puede)

Es:
- Generador de metadata de red
- Framework programable
- Base para detecciones custom
```

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                     ZEEK ARCHITECTURE                        │
└─────────────────────────────────────────────────────────────┘

   Network Traffic
         │
         ▼
   ┌───────────┐
   │  Capture  │ ← libpcap/AF_PACKET
   └─────┬─────┘
         │
         ▼
   ┌───────────┐
   │ Protocol  │ ← HTTP, DNS, TLS, SMB, etc.
   │ Analyzers │
   └─────┬─────┘
         │
         ▼
   ┌───────────┐
   │  Scripts  │ ← Zeek scripts (.zeek)
   └─────┬─────┘
         │
         ▼
   ┌───────────┐
   │   Logs    │ ← conn.log, http.log, dns.log, etc.
   └───────────┘
```

---

## Logs Principales

### conn.log

```
Conexiones TCP/UDP/ICMP

Campos:
- ts: Timestamp
- uid: ID unico de conexion
- id.orig_h: Source IP
- id.orig_p: Source port
- id.resp_h: Dest IP
- id.resp_p: Dest port
- proto: Protocolo
- duration: Duracion
- orig_bytes: Bytes origen
- resp_bytes: Bytes respuesta
```

### dns.log

```
Queries DNS

Campos:
- ts: Timestamp
- query: Dominio consultado
- qtype_name: Tipo (A, AAAA, TXT)
- answers: Respuestas
- TTLs: Time-to-live
```

### http.log

```
Requests HTTP

Campos:
- ts: Timestamp
- host: Host header
- uri: URI
- method: GET, POST, etc.
- user_agent: User-Agent
- status_code: Response code
- resp_mime_types: Content type
```

### ssl.log

```
Conexiones TLS/SSL

Campos:
- ts: Timestamp
- server_name: SNI
- issuer: Issuer del cert
- subject: Subject del cert
- validation_status: Estado
```

### files.log

```
Archivos transferidos

Campos:
- ts: Timestamp
- fuid: File ID
- source: Protocolo fuente
- mime_type: Tipo MIME
- filename: Nombre
- md5/sha1/sha256: Hashes
```

---

## Uso Basico

### Analizar PCAP

```bash
# Analizar pcap
zeek -r capture.pcap

# Con scripts adicionales
zeek -r capture.pcap local

# Output en directorio actual:
# conn.log, dns.log, http.log, etc.
```

### Ver Logs

```bash
# Ver conexiones
cat conn.log

# Formato bonito con zeek-cut
cat conn.log | zeek-cut ts id.orig_h id.resp_h id.resp_p proto

# Filtrar
cat conn.log | zeek-cut id.resp_h id.resp_p | sort | uniq -c | sort -rn
```

---

## zeek-cut

```bash
# Extraer campos especificos
cat dns.log | zeek-cut query answers

# Con timestamps legibles
cat conn.log | zeek-cut -d ts id.orig_h id.resp_h

# Top destinos
cat conn.log | zeek-cut id.resp_h | sort | uniq -c | sort -rn | head

# Top DNS queries
cat dns.log | zeek-cut query | sort | uniq -c | sort -rn | head
```

---

## Analisis Comun

### Conexiones Sospechosas

```bash
# Conexiones a puertos raros
cat conn.log | zeek-cut id.resp_h id.resp_p | grep -E ":(4444|5555|6666)"

# Conexiones largas
cat conn.log | zeek-cut id.orig_h id.resp_h duration | awk '$3 > 3600'

# Mucha data transferida
cat conn.log | zeek-cut id.orig_h id.resp_h orig_bytes resp_bytes | awk '$3 > 10000000'
```

### DNS Sospechoso

```bash
# TXT records (tunneling)
cat dns.log | zeek-cut query qtype_name | grep TXT

# Dominios largos (DGA)
cat dns.log | zeek-cut query | awk 'length($1) > 30'

# Queries fallidos
cat dns.log | zeek-cut query rcode_name | grep -v NOERROR
```

### HTTP Sospechoso

```bash
# POST requests
cat http.log | zeek-cut method host uri | grep POST

# User-Agents raros
cat http.log | zeek-cut user_agent | sort | uniq -c | sort -rn

# Ejecutables descargados
cat http.log | zeek-cut resp_mime_types uri | grep -E "exe|dll|msi"
```

### SSL/TLS

```bash
# Certificados self-signed
cat ssl.log | zeek-cut server_name validation_status | grep -v "ok"

# SNIs unicos
cat ssl.log | zeek-cut server_name | sort -u
```

---

## Scripting

### Script Basico

```zeek
# alert-on-ip.zeek
@load base/frameworks/notice

event connection_established(c: connection)
    {
    if ( c$id$resp_h == 45.33.32.156 )
        {
        NOTICE([$note=Suspicious::C2_Connection,
                $msg="Connection to suspicious IP",
                $conn=c]);
        }
    }
```

### Ejecutar

```bash
zeek -r capture.pcap alert-on-ip.zeek
cat notice.log
```

---

## Integracion SIEM

```
Zeek logs → JSON → SIEM

# Generar JSON
zeek -r capture.pcap LogAscii::use_json=T

# Logs en JSON para Elastic/Splunk
```

---

## Casos de Uso SOC

### Detectar C2

```bash
# Beaconing (conexiones regulares)
cat conn.log | zeek-cut id.orig_h id.resp_h | sort | uniq -c | sort -rn

# DNS C2
cat dns.log | zeek-cut query | sort | uniq -c | sort -rn
```

### Detectar Exfiltracion

```bash
# Mucha data out
cat conn.log | zeek-cut id.orig_h orig_bytes | awk '{sum[$1]+=$2} END {for (ip in sum) print ip, sum[ip]}' | sort -k2 -rn
```

### Detectar Scanning

```bash
# Muchos destinos desde un host
cat conn.log | zeek-cut id.orig_h id.resp_h | sort | uniq | cut -f1 | uniq -c | sort -rn
```

---

## Preguntas de Repaso

1. **Que diferencia Zeek de un IDS tradicional?**
2. **Que log contiene informacion de DNS?**
3. **Como extraes campos especificos de los logs?**
