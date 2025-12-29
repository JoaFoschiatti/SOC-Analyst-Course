---
created: 2025-01-01
type: lab
level: 2
lab-number: 25
estimated-time: 60min
status: not-started
tags:
  - lab
  - firewall
  - logs
  - network
---

# Lab 025: Analisis de Logs de Firewall

## Objetivo

Aprender a analizar logs de firewall para detectar actividad maliciosa y anomalias.

---

## Prerequisitos

- Logs de firewall (Palo Alto, Fortinet, pfSense, etc.)
- Acceso a SIEM o herramientas de analisis
- Conocimiento basico de puertos/protocolos

---

## Parte 1: Estructura de Logs

### Campos comunes

```
Timestamp    - Hora del evento
Source IP    - IP origen
Source Port  - Puerto origen
Dest IP      - IP destino
Dest Port    - Puerto destino
Protocol     - TCP, UDP, ICMP
Action       - Allow, Deny, Drop
Bytes        - Tamano de datos
Application  - App identificada (NGFW)
User         - Usuario (si hay integración)
Rule         - Regla que matched
Zone         - Zona origen/destino
```

### Ejemplo: Palo Alto

```
Jul 1 10:00:00 fw01 1,2024/07/01 10:00:00,001234567890,TRAFFIC,end,
192.168.1.100,8.8.8.8,10.0.0.1,8.8.8.8,Allow_DNS,user01,,,dns,vsys1,
Trust,Untrust,ethernet1/1,ethernet1/2,Log_Forward,2024/07/01 10:00:00,
12345,1,53,53,0,0,0x0,udp,allow,150,150,0,1,2024/07/01 09:59:59,0,any,
0,1234567890,0x0,US,US,0,1,0,n/a,0,0,0,0
```

### Ejemplo: Fortinet

```
date=2024-07-01 time=10:00:00 devname="FW01" devid="FG100F" logid="0000000013"
type="traffic" subtype="forward" level="notice" vd="root" eventtime=1719828000
srcip=192.168.1.100 srcport=54321 srcintf="port1" dstip=8.8.8.8 dstport=443
dstintf="port2" poluuid="abc123" sessionid=12345 proto=6 action="accept"
policyid=10 policytype="policy" service="HTTPS" trandisp="noop" duration=30
sentbyte=1500 rcvdbyte=3000 sentpkt=10 rcvdpkt=15 appcat="unscanned"
```

---

## Parte 2: Queries Basicas

### Ejercicio 2.1: Splunk

```spl
# Trafico por action
index=firewall
| stats count by action
| sort -count

# Top source IPs
index=firewall action=allowed
| top 10 src_ip

# Top destination ports
index=firewall action=allowed
| top 10 dest_port

# Denied traffic
index=firewall action=denied
| table _time, src_ip, dest_ip, dest_port, reason
```

### Ejercicio 2.2: Elastic (KQL)

```
# Trafico denegado
event.action: "denied" and network.direction: "outbound"

# Puerto especifico
destination.port: 22 and event.action: "allowed"

# IP especifica
source.ip: 192.168.1.100
```

### Tarea

1. Cuenta eventos por action
2. Identifica top 10 IPs por trafico
3. Lista puertos mas usados

---

## Parte 3: Detectar Port Scanning

### Ejercicio 3.1: Horizontal scan

```spl
# Una IP contactando muchos destinos
index=firewall action=* earliest=-1h
| stats dc(dest_ip) as unique_dests by src_ip
| where unique_dests > 50
| sort -unique_dests
```

### Ejercicio 3.2: Vertical scan

```spl
# Una IP probando muchos puertos en un destino
index=firewall action=* earliest=-1h
| stats dc(dest_port) as unique_ports by src_ip, dest_ip
| where unique_ports > 20
| sort -unique_ports
```

### Ejercicio 3.3: Nmap detection

```spl
# Patrones de Nmap (many SYN without data)
index=firewall dest_port IN (21,22,23,25,80,443,445,3389) action=denied
| stats count by src_ip
| where count > 10
```

### Tarea

1. Busca IPs haciendo port scan horizontal
2. Busca port scan vertical
3. Identifica si es interno o externo

---

## Parte 4: Detectar Data Exfiltration

### Ejercicio 4.1: Volumen anomalo

```spl
# IPs enviando muchos datos
index=firewall direction=outbound
| stats sum(bytes_out) as total_bytes by src_ip
| where total_bytes > 1000000000  # 1GB
| eval total_GB = round(total_bytes/1073741824, 2)
| sort -total_bytes
```

### Ejercicio 4.2: Transferencias fuera de horario

```spl
# Trafico nocturno
index=firewall direction=outbound
| eval hour=strftime(_time,"%H")
| where hour >= 22 OR hour <= 5
| stats sum(bytes_out) as bytes by src_ip, dest_ip
| where bytes > 100000000
```

### Ejercicio 4.3: Destinos inusuales

```spl
# Trafico a paises de riesgo
index=firewall direction=outbound
| iplocation dest_ip
| search Country IN ("Russia", "China", "North Korea", "Iran")
| stats sum(bytes_out) as bytes, count by src_ip, Country
| sort -bytes
```

### Tarea

1. Identifica hosts con upload excesivo
2. Busca transferencias fuera de horario
3. Encuentra trafico a geolocalizaciones inusuales

---

## Parte 5: Detectar C2 Communication

### Ejercicio 5.1: Beaconing detection

```spl
# Conexiones periodicas al mismo destino
index=firewall action=allowed direction=outbound
| bin _time span=5m
| stats count by src_ip, dest_ip, _time
| eventstats stdev(count) as stdev_count, avg(count) as avg_count by src_ip, dest_ip
| where stdev_count < 1 AND count > 5
| stats dc(_time) as beacon_intervals by src_ip, dest_ip
| where beacon_intervals > 10
```

### Ejercicio 5.2: DNS tunneling indicators

```spl
# Muchas queries DNS
index=firewall dest_port=53
| stats count as dns_queries, dc(dest_ip) as unique_dns_servers by src_ip
| where dns_queries > 1000 OR unique_dns_servers > 5
```

### Ejercicio 5.3: Non-standard ports

```spl
# HTTPS en puertos no estandar
index=firewall action=allowed application=ssl dest_port!=443
| stats count by src_ip, dest_ip, dest_port
| sort -count
```

### Tarea

1. Busca patrones de beaconing
2. Identifica DNS anomalo
3. Encuentra aplicaciones en puertos no estandar

---

## Parte 6: Analisis de Trafico Denegado

### Ejercicio 6.1: Por que se bloqueo

```spl
# Categorias de bloqueo
index=firewall action=denied
| stats count by reason
| sort -count

# Top IPs bloqueadas
index=firewall action=denied
| stats count by src_ip
| sort -count
| head 20
```

### Ejercicio 6.2: Intentos de intrusion

```spl
# Puertos criticos bloqueados desde internet
index=firewall action=denied src_zone=untrust dest_port IN (22,3389,445,1433,3306)
| stats count by src_ip, dest_ip, dest_port
| sort -count
```

### Ejercicio 6.3: Internal blocked traffic

```spl
# Trafico interno bloqueado (posible lateral movement intento)
index=firewall action=denied src_zone=trust dest_zone=trust
| stats count by src_ip, dest_ip, dest_port
| sort -count
```

### Tarea

1. Analiza motivos de bloqueo
2. Identifica ataques externos
3. Busca intentos de movimiento lateral

---

## Parte 7: Baseline y Anomalias

### Ejercicio 7.1: Crear baseline

```spl
# Trafico normal por hora del dia
index=firewall action=allowed earliest=-7d
| timechart span=1h count by src_zone
| eventstats avg(Trust) as avg_trust, stdev(Trust) as stdev_trust
| eval upper_bound = avg_trust + (2 * stdev_trust)
| eval lower_bound = avg_trust - (2 * stdev_trust)
```

### Ejercicio 7.2: Detectar desviaciones

```spl
# Detectar picos de trafico
index=firewall action=allowed earliest=-1h
| timechart span=5m count
| eventstats avg(count) as avg_count, stdev(count) as stdev_count
| where count > (avg_count + (3 * stdev_count))
| table _time, count, avg_count
```

### Tarea

1. Crea baseline de trafico normal
2. Identifica anomalias
3. Investiga desviaciones

---

## Parte 8: Dashboard de Firewall

### Paneles sugeridos

```
1. Overview
   - Total events (allow/deny)
   - Events per second
   - Top talkers

2. Security
   - Denied by reason
   - Port scan attempts
   - Intrusion attempts

3. Traffic Analysis
   - Bytes in/out by zone
   - Top applications
   - Top destination countries

4. Anomalies
   - Unusual destinations
   - After-hours traffic
   - High-volume transfers
```

---

## Ejercicio Final: Investigacion de Incidente

### Scenario

Alerta: "Host 192.168.1.50 con trafico anomalo a IPs externas"

```
Investiga:
1. Volumen de trafico
2. Destinos contactados
3. Puertos utilizados
4. Timeline de actividad
5. Hay beaconing?
6. Conclusion y acciones
```

### Reporte

```markdown
# Firewall Log Investigation Report

## Alert Details
- Source IP: 192.168.1.50
- Alert Time: [timestamp]
- Trigger: Anomalous outbound traffic

## Traffic Analysis

### Volume
- Total bytes out: X GB
- Normal baseline: Y GB
- Deviation: Z%

### Destinations
| IP | Country | Bytes | Reputation |
|----|---------|-------|------------|
| 1.2.3.4 | RU | 500MB | Malicious |

### Ports Used
- 443 (HTTPS): 80%
- 8443: 15%
- 53 (DNS): 5%

### Timeline
[Grafico o tabla de actividad]

## Beaconing Analysis
- Pattern detected: Yes/No
- Interval: X minutes
- Duration: Y hours

## IOCs Extracted
- Destination IPs: [list]
- Domains: [list]

## Conclusion
[Assessment]

## Recommended Actions
1. [action1]
2. [action2]
```

---

## Verificacion

Responde:
1. Como detectas port scanning en logs?
2. Que indica trafico nocturno excesivo?
3. Como identificas beaconing?
4. Por que analizar trafico denegado?
