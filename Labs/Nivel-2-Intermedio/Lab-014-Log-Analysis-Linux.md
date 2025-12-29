---
created: 2025-01-01
type: lab
level: 2
lab-number: 14
estimated-time: 60min
status: not-started
tags:
  - lab
  - logs
  - linux
  - syslog
---

# Lab 014: Analisis de Logs Linux

## Objetivo

Analizar logs de sistemas Linux para detectar actividad maliciosa y eventos de seguridad.

---

## Prerequisitos

- VM Linux (Ubuntu/Debian o CentOS/RHEL)
- Acceso root o sudo
- Logs existentes en /var/log

---

## Parte 1: Ubicacion de Logs

### Estructura

```
/var/log/
├── syslog          # Mensajes generales del sistema (Debian/Ubuntu)
├── messages        # Mensajes generales (RHEL/CentOS)
├── auth.log        # Autenticacion (Debian/Ubuntu)
├── secure          # Autenticacion (RHEL/CentOS)
├── kern.log        # Mensajes del kernel
├── dmesg           # Boot messages
├── apache2/        # Apache logs
├── nginx/          # Nginx logs
├── mysql/          # MySQL logs
├── audit/          # Audit logs
└── journal/        # Systemd journal
```

### Ejercicio 1.1: Explorar logs

```bash
# Ver que logs existen
ls -la /var/log/

# Ver tamano de logs
du -sh /var/log/*

# Ver logs activos
tail -f /var/log/syslog
```

---

## Parte 2: Analisis de auth.log

### Ejercicio 2.1: Estructura del log

```bash
# Ver ultimas lineas
tail -50 /var/log/auth.log

# Formato tipico:
# Jan  1 10:00:00 hostname sshd[1234]: Accepted password for user from 192.168.1.100 port 52834 ssh2
```

### Ejercicio 2.2: Buscar logins exitosos

```bash
# SSH logins exitosos
grep "Accepted" /var/log/auth.log

# Con mas detalle
grep "Accepted" /var/log/auth.log | awk '{print $1,$2,$3,$9,$11}'

# Contar por usuario
grep "Accepted" /var/log/auth.log | awk '{print $9}' | sort | uniq -c | sort -rn
```

### Ejercicio 2.3: Buscar logins fallidos

```bash
# SSH logins fallidos
grep "Failed password" /var/log/auth.log

# Por IP
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn

# Por usuario
grep "Failed password" /var/log/auth.log | awk '{print $9}' | sort | uniq -c | sort -rn
```

### Tarea

1. Cuenta logins exitosos de hoy
2. Identifica IPs con logins fallidos
3. Hay alguna IP con mas de 10 intentos?

---

## Parte 3: Detectar Brute Force SSH

### Ejercicio 3.1: Script de deteccion

```bash
#!/bin/bash
# Detectar brute force SSH

THRESHOLD=10
LOG="/var/log/auth.log"

echo "=== IPs con mas de $THRESHOLD intentos fallidos ==="
grep "Failed password" $LOG | \
    awk '{print $(NF-3)}' | \
    sort | uniq -c | sort -rn | \
    awk -v t=$THRESHOLD '$1 > t {print $1, $2}'
```

### Ejercicio 3.2: Timeline de ataque

```bash
# Ver secuencia de intentos desde una IP
IP="192.168.1.100"  # Cambiar por IP sospechosa
grep "$IP" /var/log/auth.log | head -20

# Ver si hubo exito despues de fallos
grep "$IP" /var/log/auth.log | grep -E "(Failed|Accepted)"
```

### Tarea

1. Identifica las 5 IPs mas agresivas
2. Crea timeline de una IP sospechosa
3. Hubo algun exito despues de brute force?

---

## Parte 4: Actividad de sudo

### Ejercicio 4.1: Comandos sudo ejecutados

```bash
# Ver actividad sudo
grep "sudo:" /var/log/auth.log

# Quien uso sudo
grep "sudo:" /var/log/auth.log | awk '{print $6}' | sort | uniq -c

# Comandos ejecutados
grep "COMMAND=" /var/log/auth.log
```

### Ejercicio 4.2: Sudo fallidos

```bash
# Intentos fallidos de sudo
grep "sudo:" /var/log/auth.log | grep -i "incorrect\|failure\|not allowed"

# Usuarios sin permisos intentando sudo
grep "user NOT in sudoers" /var/log/auth.log
```

### Tarea

1. Lista todos los comandos sudo de hoy
2. Identifica usuarios que usaron sudo
3. Hay intentos fallidos de sudo?

---

## Parte 5: Analisis de Syslog

### Ejercicio 5.1: Mensajes del kernel

```bash
# Mensajes del kernel
grep "kernel:" /var/log/syslog | tail -50

# Errores
grep -i "error\|fail\|critical" /var/log/syslog | tail -50

# Segfaults
grep "segfault" /var/log/syslog
```

### Ejercicio 5.2: Servicios

```bash
# Servicios iniciados/detenidos
grep -E "start|stop" /var/log/syslog | grep -i service

# Crashes
grep -i "crashed\|killed\|terminated" /var/log/syslog
```

### Tarea

1. Busca errores criticos en syslog
2. Identifica servicios que crashearon
3. Hay mensajes de kernel sospechosos?

---

## Parte 6: Journalctl (Systemd)

### Ejercicio 6.1: Comandos basicos

```bash
# Ver logs recientes
journalctl -n 50

# Follow logs
journalctl -f

# Logs de hoy
journalctl --since today

# Logs de un servicio
journalctl -u sshd

# Solo errores
journalctl -p err
```

### Ejercicio 6.2: Filtros avanzados

```bash
# Rango de tiempo
journalctl --since "2024-01-01 10:00" --until "2024-01-01 12:00"

# Combinar filtros
journalctl -u sshd --since today -p warning

# Output como JSON
journalctl -u sshd -o json-pretty

# Logs de un PID
journalctl _PID=1234
```

### Tarea

1. Lista errores de SSH de hoy
2. Exporta logs de un servicio a JSON
3. Busca warnings en las ultimas 2 horas

---

## Parte 7: Web Server Logs

### Ejercicio 7.1: Apache/Nginx access log

```bash
# Ver accesos recientes
tail -100 /var/log/apache2/access.log
# o
tail -100 /var/log/nginx/access.log

# Formato tipico (Combined):
# IP - - [timestamp] "METHOD /path HTTP/1.1" status size "referer" "user-agent"
```

### Ejercicio 7.2: Analisis de ataques web

```bash
# Buscar 404 excesivos (scan)
grep " 404 " /var/log/apache2/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head

# Buscar SQL injection attempts
grep -iE "(select|union|insert|update|delete|drop)" /var/log/apache2/access.log

# Buscar directory traversal
grep -E "\.\./" /var/log/apache2/access.log

# Buscar scanners conocidos
grep -iE "(nikto|sqlmap|nmap|dirbuster)" /var/log/apache2/access.log
```

### Tarea

1. Identifica IPs con muchos 404
2. Busca intentos de SQL injection
3. Hay user-agents de herramientas de scan?

---

## Parte 8: Cron y Scheduled Tasks

### Ejercicio 8.1: Logs de cron

```bash
# Ver actividad de cron
grep "CRON" /var/log/syslog

# Tareas ejecutadas
grep "CMD" /var/log/syslog | grep CRON

# Errores de cron
grep "CRON" /var/log/syslog | grep -i error
```

### Ejercicio 8.2: Crontabs sospechosos

```bash
# Ver crontab de root
sudo crontab -l

# Ver todos los crontabs
sudo ls -la /var/spool/cron/crontabs/

# Archivos en cron.d
ls -la /etc/cron.d/
ls -la /etc/cron.daily/
```

### Tarea

1. Lista todas las tareas cron ejecutadas hoy
2. Verifica crontabs de usuarios
3. Hay tareas cron sospechosas?

---

## Ejercicio Final: Investigacion de Intrusion

### Scenario

Alerta: "SSH brute force seguido de acceso sospechoso"

```
Investiga usando logs:
1. Identificar IP atacante
2. Contar intentos de brute force
3. Verificar si hubo acceso exitoso
4. Buscar actividad post-compromise:
   - Comandos sudo
   - Procesos nuevos
   - Archivos modificados
   - Conexiones de red
```

### Script de Investigacion

```bash
#!/bin/bash
IP="192.168.1.100"  # IP sospechosa
LOG="/var/log/auth.log"

echo "=== TIMELINE DE IP $IP ==="
grep "$IP" $LOG | head -30

echo ""
echo "=== INTENTOS FALLIDOS ==="
grep "$IP" $LOG | grep -c "Failed"

echo ""
echo "=== ACCESOS EXITOSOS ==="
grep "$IP" $LOG | grep "Accepted"

echo ""
echo "=== ACTIVIDAD SUDO POST-ACCESO ==="
# Encontrar timestamp del acceso y buscar sudo despues
```

### Reporte

```markdown
# Linux Log Analysis Report

## Alert
[Descripcion]

## Investigation Summary

### SSH Activity
- Source IP: [ip]
- Failed Attempts: [count]
- Successful Login: [Yes/No]
- Login Time: [timestamp]
- User Account: [username]

### Post-Compromise Activity
- Sudo Commands: [list]
- Services Modified: [list]
- Files Changed: [list]
- Cron Jobs Added: [list]

## Timeline
[Secuencia de eventos]

## IOCs
- Source IP: [ip]
- Accounts Compromised: [list]

## Recommended Actions
[acciones]
```

---

## Verificacion

Responde:
1. Donde estan los logs de autenticacion en Ubuntu?
2. Como detectas brute force SSH en logs?
3. Que comando muestra logs de systemd?
4. Como buscas SQL injection en web logs?

---

## Cheatsheet

```bash
# Auth logs
grep "Failed password" /var/log/auth.log
grep "Accepted" /var/log/auth.log
grep "sudo:" /var/log/auth.log

# Journalctl
journalctl -u sshd --since today
journalctl -p err

# Web logs
grep " 404 " /var/log/apache2/access.log
grep -iE "select|union" access.log

# Conteo por IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn
```
