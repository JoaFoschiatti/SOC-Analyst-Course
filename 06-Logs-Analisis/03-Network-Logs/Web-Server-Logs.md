---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 11
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - web
  - apache
  - nginx
---

# Web Server Logs

## Resumen

> [!abstract] En una frase
> Los logs de servidores web registran todas las requests HTTP, permitiendo detectar ataques web, scanning, y comportamiento anomalo de usuarios.

---

## Tipos de Logs

### Access Log

```
Registra cada request HTTP:
- IP del cliente
- Timestamp
- Request (metodo, URI, version HTTP)
- Status code
- Bytes transferidos
- Referrer
- User-Agent
```

### Error Log

```
Registra errores:
- Errores de configuracion
- Archivos no encontrados
- Errores de aplicacion
- Timeouts
```

---

## Formatos Comunes

### Common Log Format (CLF)

```
127.0.0.1 - frank [10/Oct/2000:13:55:36 -0700] "GET /apache_pb.gif HTTP/1.0" 200 2326

Campos:
1. IP cliente
2. Identity (usualmente -)
3. Usuario autenticado
4. Timestamp
5. Request line
6. Status code
7. Bytes
```

### Combined Log Format

```
127.0.0.1 - frank [10/Oct/2000:13:55:36 -0700] "GET /apache_pb.gif HTTP/1.0" 200 2326 "http://www.example.com/start.html" "Mozilla/4.08 [en] (Win98; I ;Nav)"

Agrega:
8. Referer
9. User-Agent
```

---

## Ubicaciones

### Apache

```
/var/log/apache2/access.log  (Debian/Ubuntu)
/var/log/httpd/access_log    (RHEL/CentOS)
/var/log/apache2/error.log
```

### Nginx

```
/var/log/nginx/access.log
/var/log/nginx/error.log
```

### IIS

```
C:\inetpub\logs\LogFiles\W3SVC1\
Formato: u_exYYMMDD.log
```

---

## Codigos de Estado HTTP

### Exitos (2xx)

```
200 - OK
201 - Created
204 - No Content
```

### Redirecciones (3xx)

```
301 - Moved Permanently
302 - Found (redirect temporal)
304 - Not Modified
```

### Errores Cliente (4xx)

```
400 - Bad Request
401 - Unauthorized
403 - Forbidden
404 - Not Found
405 - Method Not Allowed
```

### Errores Servidor (5xx)

```
500 - Internal Server Error
502 - Bad Gateway
503 - Service Unavailable
```

---

## Analisis Basico

### Comandos Utiles

```bash
# IPs mas activas
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# URLs mas solicitadas
awk '{print $7}' access.log | sort | uniq -c | sort -rn | head -10

# Status codes
awk '{print $9}' access.log | sort | uniq -c | sort -rn

# 404s (scanning?)
grep '" 404 ' access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -20

# Errores 500
grep '" 500 ' access.log
```

### Por Tiempo

```bash
# Requests por hora
awk '{print $4}' access.log | cut -d: -f2 | sort | uniq -c

# Requests en rango
awk '$4 >= "[15/Jan/2025:10:00:00" && $4 <= "[15/Jan/2025:11:00:00"' access.log
```

---

## Patrones de Ataque

### SQL Injection

```
Buscar en URIs:
' OR '
UNION SELECT
1=1
%27 (URL encoded ')
```

```bash
grep -iE "union|select|'.*or.*'|1=1|information_schema" access.log
```

### XSS

```
Buscar:
<script>
javascript:
onerror=
onload=
```

```bash
grep -iE "<script|javascript:|onerror|onload" access.log
```

### Directory Traversal

```
Buscar:
../
..%2f
....//
```

```bash
grep -E "\.\./|%2e%2e" access.log
```

### Web Shell Access

```
Buscar:
cmd=
exec=
shell=
acceso a .php en ubicaciones inusuales
```

```bash
grep -E "cmd=|exec=|shell=|eval=" access.log
```

### Scanning/Enumeration

```
Muchos 404s de misma IP
Requests a paths conocidos:
/admin/
/wp-admin/
/phpmyadmin/
/.git/
/backup/
```

```bash
# IPs con mas 404s
grep '" 404 ' access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head
```

---

## User-Agent Analysis

### Bots Sospechosos

```bash
# User-Agents unicos
awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn

# Buscar tools
grep -iE "nikto|sqlmap|nmap|masscan|curl|wget|python" access.log
```

### Patrones Sospechosos

```
User-Agents cortos o vacios
Tools de pentesting
Versiones muy viejas de browsers
```

---

## SIEM Queries

### Splunk

```
# Top atacantes SQL Injection
index=web sourcetype=access_combined
| regex _raw="(?i)(union.*select|'.*or.*'|1=1)"
| stats count by clientip
| sort -count

# 404 spikes
index=web status=404
| timechart span=1h count
```

### Elastic

```json
{
  "query": {
    "bool": {
      "must": [
        {"match": {"response": "404"}},
        {"range": {"@timestamp": {"gte": "now-1h"}}}
      ]
    }
  },
  "aggs": {
    "by_ip": {
      "terms": {"field": "clientip.keyword"}
    }
  }
}
```

---

## Relevancia SOC

### Alertas a Configurar

```
✓ >50 404s de misma IP en 5 minutos
✓ Patrones de SQLi/XSS en URLs
✓ Acceso a paths sensitivos (/admin, /backup)
✓ User-Agent de tools conocidos
✓ Spike de errores 500
✓ Requests desde IPs en blocklist
```

### Investigacion

```
1. Identificar IP atacante
2. Ver timeline de actividad
3. Determinar exito del ataque
   - Solo 404s = fallido
   - 200s despues de intentos = posible exito
4. Correlacionar con otros logs
5. Verificar IOCs en sistema
```

### Script de Analisis

```bash
#!/bin/bash
LOG=$1
echo "=== TOP IPs ==="
awk '{print $1}' $LOG | sort | uniq -c | sort -rn | head -5

echo -e "\n=== STATUS CODES ==="
awk '{print $9}' $LOG | sort | uniq -c | sort -rn

echo -e "\n=== SUSPICIOUS PATTERNS ==="
grep -c -iE "union|select|<script|\.\./" $LOG
```

---

## Preguntas de Repaso

1. **Que informacion contiene el Combined Log Format vs CLF?**
2. **Como detectas un intento de SQL Injection en logs web?**
3. **Que indica muchos 404s desde una sola IP?**

