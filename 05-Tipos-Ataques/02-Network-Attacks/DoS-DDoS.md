---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - dos
  - ddos
  - network
---

# DoS y DDoS

## Resumen

> [!abstract] En una frase
> DoS (Denial of Service) busca hacer un servicio no disponible agotando recursos, y DDoS es lo mismo pero desde multiples fuentes, amplificando el impacto.

---

## Diferencia DoS vs DDoS

```
DoS (Denial of Service):
┌─────────┐         ┌─────────┐
│Atacante │ ──────► │ Victima │
└─────────┘         └─────────┘
  1 fuente            Saturado

DDoS (Distributed DoS):
┌─────────┐
│ Bot 1   │ ──┐
├─────────┤   │     ┌─────────┐
│ Bot 2   │ ──┼───► │ Victima │
├─────────┤   │     └─────────┘
│ Bot N   │ ──┘       Saturado
└─────────┘
 Botnet/muchas fuentes
```

---

## Tipos de Ataques

### Volumetricos

Saturar ancho de banda:

```
UDP Flood:
- Enviar muchos paquetes UDP
- Victima gasta recursos respondiendo

ICMP Flood (Ping flood):
- Miles de pings
- Saturar la conexion

Amplification Attacks:
- DNS amplification
- NTP amplification
- Memcached amplification

Ejemplo DNS Amplification:
Query pequeña (60 bytes) → Respuesta grande (3000 bytes)
Factor 50x de amplificacion
IP spoofed = respuestas van a victima
```

### Protocolo

Explotar debilidades de protocolos:

```
SYN Flood:
- Muchos SYN sin completar handshake
- Tabla de conexiones se llena
- Nuevas conexiones rechazadas

┌─────────┐     SYN      ┌─────────┐
│Atacante │ ───────────► │ Victima │
└─────────┘              └─────────┘
           (no responde)   Espera ACK...
                           Tabla llena

Ping of Death:
- Paquetes ICMP malformados
- Crash del sistema

Smurf Attack:
- ICMP broadcast con IP spoofed
- Todas las respuestas van a victima
```

### Aplicacion (Layer 7)

Atacar la aplicacion directamente:

```
HTTP Flood:
- Miles de requests HTTP
- Parecen trafico legitimo
- Dificil de filtrar

Slowloris:
- Conexiones HTTP lentas
- Mantiene conexiones abiertas
- Agota pool de conexiones

POST Flood:
- Enviar datos POST grandes lentamente
- Servidor espera datos

DNS Query Flood:
- Miles de consultas DNS
- Agotar servidor DNS
```

---

## Botnets

Red de dispositivos comprometidos:

```
Estructura:
                 ┌──────────┐
                 │   C2     │
                 │ Server   │
                 └────┬─────┘
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
    ┌───────┐    ┌───────┐    ┌───────┐
    │ Bot 1 │    │ Bot 2 │    │ Bot N │
    │ (IoT) │    │ (PC)  │    │(Server)│
    └───────┘    └───────┘    └───────┘

Botnets famosos:
- Mirai (IoT devices)
- Emotet
- Necurs
```

---

## DDoS-for-Hire

```
Servicios "Stresser" o "Booter":
- Pago por ataque
- Desde $20/mes
- Capacidades de Gbps a Tbps
- Usados para extorsion, competencia

Ilegal en la mayoria de jurisdicciones
```

---

## Impacto

### Tecnico

```
- Servicios no disponibles
- Latencia extrema
- Timeouts
- Costos de infraestructura (cloud)
- Posible cobertura para otros ataques
```

### Negocio

```
- Perdida de ventas
- Daño reputacional
- SLA violations
- Costos de mitigacion
- Potencial extorsion (RDoS)
```

---

## Deteccion

### Indicadores

```
✓ Spike de trafico inusual
✓ Trafico desde muchas IPs/geolocalizaciones
✓ Patrones repetitivos
✓ Trafico a servicios especificos
✓ Aumento de errores 5xx
✓ Latencia aumentada
```

### Herramientas

```
# Monitoreo de ancho de banda
iftop, nload, bmon

# Ver conexiones
netstat -an | wc -l
ss -s

# Tcpdump para patrones
tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'

# Logs de servidor web
tail -f /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn
```

### SIEM Queries

```
# Splunk - Detectar SYN flood
index=network sourcetype=firewall action=drop
| stats count by src_ip
| where count > 1000

# Detectar HTTP flood
index=web status=200
| bucket _time span=1m
| stats count by _time, src_ip
| where count > 100
```

---

## Mitigacion

### Preventiva

```
Infraestructura:
- Sobreprovisionar ancho de banda
- CDN para distribuir carga
- Anycast DNS
- Rate limiting

Configuracion:
- SYN cookies
- Timeouts agresivos
- Connection limits
- Geo-blocking si aplica
```

### Durante Ataque

```
1. Identificar tipo de ataque
2. Activar mitigacion:
   - Upstream filtering (ISP)
   - Scrubbing center
   - CDN protection (Cloudflare, Akamai)

3. Bloquear fuentes si identificables
4. Escalar recursos (cloud)
5. Comunicar a stakeholders
```

### Servicios de Proteccion

```
Cloud-based:
- Cloudflare
- AWS Shield
- Akamai
- Imperva

On-premise:
- Arbor Networks
- Radware
- F5
```

---

## Relevancia SOC

### Respuesta

```
1. Confirmar que es ataque (no trafico legitimo)
2. Identificar tipo y vector
3. Activar playbook de DDoS
4. Contactar ISP/proveedor de mitigacion
5. Escalar si persiste
6. Documentar para post-mortem
```

### Metricas

```
- Tiempo de deteccion
- Tiempo de mitigacion
- Disponibilidad durante ataque
- Costo del ataque (recursos, perdidas)
```

### MITRE ATT&CK

```
T1498 - Network Denial of Service
  T1498.001 - Direct Network Flood
  T1498.002 - Reflection Amplification

T1499 - Endpoint Denial of Service
  T1499.001 - OS Exhaustion Flood
  T1499.002 - Service Exhaustion Flood
  T1499.003 - Application Exhaustion Flood
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre DoS y DDoS?**
2. **Como funciona un ataque de amplificacion DNS?**
3. **Que es un SYN flood y como se mitiga?**

