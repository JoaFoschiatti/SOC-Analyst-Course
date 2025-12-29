---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 8
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - logs
  - investigacion
---

# Logs en Linux

## Resumen

> [!abstract] En una frase
> Los logs de Linux en /var/log/ registran toda la actividad del sistema, siendo auth.log y syslog los mas criticos para investigaciones de seguridad.

---

## Ubicacion de Logs

### /var/log/ - Directorio Principal

```bash
ls -la /var/log/

# Logs mas importantes:
/var/log/syslog          # Mensajes generales del sistema
/var/log/auth.log        # Autenticacion (logins, sudo)
/var/log/kern.log        # Mensajes del kernel
/var/log/dmesg           # Boot y hardware
/var/log/apt/            # Instalaciones de paquetes
/var/log/apache2/        # Servidor web Apache
/var/log/nginx/          # Servidor web Nginx
```

---

## Logs Criticos para SOC

### auth.log - Autenticacion

```bash
# Ver ultimas lineas
sudo tail -50 /var/log/auth.log

# Logins exitosos
grep "Accepted" /var/log/auth.log

# Logins fallidos
grep "Failed password" /var/log/auth.log

# Uso de sudo
grep "sudo" /var/log/auth.log

# SSH especifico
grep "sshd" /var/log/auth.log
```

**Que buscar:**
```
Jan 15 10:30:01 server sshd[1234]: Accepted publickey for alice from 192.168.1.10
Jan 15 10:31:05 server sshd[1235]: Failed password for root from 10.0.0.5
Jan 15 10:32:00 server sudo: bob : TTY=pts/0 ; PWD=/home/bob ; USER=root ; COMMAND=/bin/bash
```

### syslog - Sistema General

```bash
# Ver en tiempo real
sudo tail -f /var/log/syslog

# Errores
grep -i "error" /var/log/syslog

# Warnings
grep -i "warn" /var/log/syslog

# Servicio especifico
grep "nginx" /var/log/syslog
```

### kern.log - Kernel

```bash
# Mensajes del kernel
sudo cat /var/log/kern.log

# USB conectados
grep -i "usb" /var/log/kern.log

# Errores de disco
grep -i "error" /var/log/kern.log
```

---

## journalctl - Logs Modernos

En sistemas con systemd, journalctl es la forma moderna de ver logs:

```bash
# Todos los logs
journalctl

# En tiempo real
journalctl -f

# Solo errores
journalctl -p err

# Desde hace 1 hora
journalctl --since "1 hour ago"

# Hoy
journalctl --since today

# Rango de tiempo
journalctl --since "2025-01-15 10:00" --until "2025-01-15 12:00"

# De un servicio
journalctl -u ssh
journalctl -u nginx

# De un boot especifico
journalctl -b 0    # Boot actual
journalctl -b -1   # Boot anterior

# Por usuario
journalctl _UID=1000

# Formato JSON
journalctl -o json-pretty
```

---

## Logs de Aplicaciones

### Apache

```bash
# Accesos
cat /var/log/apache2/access.log
# 192.168.1.10 - - [15/Jan/2025:10:30:01 +0000] "GET /admin HTTP/1.1" 200 1234

# Errores
cat /var/log/apache2/error.log
```

### Nginx

```bash
cat /var/log/nginx/access.log
cat /var/log/nginx/error.log
```

### MySQL/MariaDB

```bash
cat /var/log/mysql/error.log
```

---

## Rotacion de Logs

Los logs rotan automaticamente para no llenar el disco:

```bash
ls /var/log/auth.log*
# auth.log        # Actual
# auth.log.1      # Anterior (texto)
# auth.log.2.gz   # Mas antiguo (comprimido)

# Ver logs comprimidos
zcat /var/log/auth.log.2.gz
zgrep "Failed" /var/log/auth.log.2.gz
```

Configuracion en `/etc/logrotate.conf`

---

## Tecnicas de Analisis

### Contar Eventos

```bash
# Intentos fallidos por IP
grep "Failed password" /var/log/auth.log | \
  grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | \
  sort | uniq -c | sort -rn

# Usuarios con login fallido
grep "Failed password" /var/log/auth.log | \
  awk '{print $(NF-5)}' | sort | uniq -c | sort -rn
```

### Timeline de Eventos

```bash
# Actividad de un usuario
grep "alice" /var/log/auth.log | head -20

# Eventos en rango de tiempo
awk '/Jan 15 10:3/ {print}' /var/log/auth.log
```

### Buscar Patrones

```bash
# IPs que intentaron login como root
grep "Failed password for root" /var/log/auth.log | \
  grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort -u

# Comandos sudo ejecutados
grep "COMMAND=" /var/log/auth.log
```

---

## Relevancia SOC

### Patrones Sospechosos

```bash
# Brute force (muchos intentos fallidos)
grep "Failed password" /var/log/auth.log | wc -l

# Login fuera de horario (madrugada)
grep "Accepted" /var/log/auth.log | grep -E " 0[0-5]:"

# Escalacion de privilegios
grep "sudo" /var/log/auth.log | grep -v "session"

# Usuarios inexistentes
grep "Invalid user" /var/log/auth.log
```

### Indicadores de Compromiso

```
✓ Multiples logins fallidos seguidos de uno exitoso
✓ Login desde IPs geograficamente distantes
✓ Sudo a horas inusuales
✓ Creacion de usuarios nuevos
✓ Cambios en /etc/passwd o /etc/shadow
```

### Script de Investigacion Rapida

```bash
#!/bin/bash
# quick-auth-review.sh

echo "=== Ultimos 10 logins exitosos ==="
grep "Accepted" /var/log/auth.log | tail -10

echo -e "\n=== Ultimos 10 logins fallidos ==="
grep "Failed password" /var/log/auth.log | tail -10

echo -e "\n=== Top 5 IPs con login fallido ==="
grep "Failed password" /var/log/auth.log | \
  grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | \
  sort | uniq -c | sort -rn | head -5

echo -e "\n=== Comandos sudo recientes ==="
grep "COMMAND=" /var/log/auth.log | tail -10
```

---

## Preguntas de Repaso

1. **Que log contiene los intentos de login?**
2. **Como ves logs en tiempo real?**
3. **Como buscas en logs comprimidos (.gz)?**

