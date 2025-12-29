---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 12
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - proxy
  - network
---

# Proxy Logs

## Resumen

> [!abstract] En una frase
> Los logs de proxy web registran toda la navegacion HTTP/HTTPS de los usuarios, siendo valiosos para detectar C2, exfiltracion y acceso a sitios maliciosos.

---

## Que Captura un Proxy

```
✓ URL completa (HTTP) o dominio (HTTPS)
✓ IP del cliente interno
✓ Usuario (si autenticado)
✓ Timestamp
✓ Bytes transferidos
✓ Categoria del sitio
✓ Accion (allow/block)
✓ User-Agent
✓ Content-Type
```

---

## Proxies Comunes

```
Enterprise:
- Zscaler
- Blue Coat / Symantec WSS
- McAfee Web Gateway
- Forcepoint

Open Source:
- Squid
- HAProxy
```

---

## Formato Squid

```
1421244631.123    123 192.168.1.100 TCP_MISS/200 1234 GET http://example.com/page.html - DIRECT/93.184.216.34 text/html

Campos:
1. Timestamp (epoch)
2. Duration (ms)
3. Client IP
4. Result code/HTTP status
5. Size
6. Method
7. URL
8. User (- si anonimo)
9. Hierarchy/Peer
10. Content-Type
```

---

## Campos Importantes

### Result Codes

```
TCP_HIT       - Servido desde cache
TCP_MISS      - Fue a buscar al origen
TCP_DENIED    - Bloqueado por politica
TCP_TUNNEL    - CONNECT (HTTPS)
```

### Para HTTPS

```
Con SSL inspection:
- Ve URL completa
- Ve contenido

Sin SSL inspection:
- Solo ve CONNECT
- Solo dominio, no path
- No ve contenido
```

---

## Analisis Basico

### Squid

```bash
# Top dominios visitados
awk '{print $7}' access.log | awk -F/ '{print $3}' | sort | uniq -c | sort -rn | head -20

# Top usuarios (si registra)
awk '{print $8}' access.log | sort | uniq -c | sort -rn

# Requests bloqueados
grep "TCP_DENIED" access.log | awk '{print $3, $7}' | sort | uniq -c | sort -rn

# Bytes por usuario
awk '{users[$8]+=$5} END {for(u in users) print users[u], u}' access.log | sort -rn
```

### Convertir Timestamp

```bash
# Squid usa epoch
date -d @1421244631
# Thu Jan 15 10:30:31 UTC 2015
```

---

## Deteccion de Amenazas

### C2 Beacons

```
Caracteristicas:
- Conexiones regulares (cada N minutos)
- Mismo destino
- Pequeño tamaño
- User-Agent inusual

Buscar:
- Intervalos regulares
- Dominios sospechosos
- Categorias "Uncategorized"
```

```bash
# Conexiones a mismo dominio con intervalos
awk '{print $1, $7}' access.log | awk -F/ '{print $1, $3}' | sort | uniq -c | awk '$1 > 50'
```

### Data Exfiltration

```
Indicadores:
- Gran cantidad de datos salientes (POST)
- A servicios de cloud storage
- Fuera de horario laboral
- Usuario no tipico

Buscar uploads grandes:
```

```bash
# POSTs grandes
grep "POST" access.log | awk '$5 > 1000000 {print $3, $5, $7}'
```

### Dominios Sospechosos

```
- DGA (Domain Generation Algorithm)
  - Dominios aleatorios: xja7dk3.evil.com
  - Muchas consonantes seguidas

- Recien registrados
- Categorias riesgosas
- En listas de IoCs
```

```bash
# Dominios con patrones DGA-like (muchos numeros/caracteres)
awk -F/ '{print $3}' access.log | grep -E '[a-z]{2,}[0-9]{3,}[a-z]+\.'
```

### Tuneling

```
DNS over HTTPS (DoH):
- Conexiones a dns.google, cloudflare-dns.com
- Puede evadir monitoreo DNS

HTTP Tunneling:
- Conexiones CONNECT a puertos no-443
- Mucho trafico en sesiones CONNECT
```

---

## Integracion con Threat Intel

```bash
# Comparar dominios con lista de IoCs
awk -F/ '{print $3}' access.log | sort -u > visited_domains.txt
comm -12 <(sort ioc_domains.txt) <(sort visited_domains.txt)

# O con grep
grep -Ff ioc_domains.txt access.log
```

---

## SIEM Queries

### Splunk

```
# Top categorias riesgosas
index=proxy category IN ("malware", "phishing", "uncategorized", "suspicious")
| stats count by category, user, domain
| sort -count

# Posibles beacons
index=proxy
| bucket _time span=5m
| stats count by _time, src_ip, domain
| where count > 10
| sort -count

# Grandes uploads
index=proxy method=POST bytes_out > 10000000
| table _time, user, domain, bytes_out
```

### Elastic

```json
{
  "query": {
    "bool": {
      "must": [
        {"range": {"bytes_out": {"gte": 10000000}}},
        {"match": {"method": "POST"}}
      ]
    }
  }
}
```

---

## Relevancia SOC

### Alertas a Configurar

```
✓ Acceso a categoria malware/phishing
✓ Conexiones a dominios en blocklist
✓ Uploads >50MB
✓ Conexiones fuera de horario a cloud storage
✓ Patron de beacons (intervalos regulares)
✓ Dominios recien registrados (<7 dias)
✓ Alta cantidad de requests a un solo dominio
```

### Investigacion

```
1. Identificar usuario/IP
2. Ver timeline de actividad
3. Categorizar dominios visitados
4. Verificar contra threat intel
5. Evaluar volumen de datos
6. Correlacionar con EDR/endpoint
```

### Valor Agregado

```
Proxy logs proveen:
- Contexto de usuario (nombre, departamento)
- Visibilidad de trafico HTTPS (si hay SSL inspection)
- Categorizacion automatica
- Bloqueo de amenazas conocidas
- Baseline de navegacion normal
```

---

## Preguntas de Repaso

1. **Que puede ver un proxy en trafico HTTPS sin SSL inspection?**
2. **Como detectas posibles C2 beacons en logs de proxy?**
3. **Que indica un dominio "Uncategorized" en logs de proxy?**

