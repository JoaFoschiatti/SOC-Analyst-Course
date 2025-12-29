---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - linux
---

# Otros Logs de Linux

## Resumen

> [!abstract] En una frase
> Ademas de syslog y auth.log, Linux mantiene logs especializados para kernel, cron, aplicaciones y servicios que son valiosos para investigaciones de seguridad.

---

## Logs del Sistema

### /var/log/kern.log

Mensajes del kernel:

```bash
# Ver ultimos mensajes del kernel
tail -50 /var/log/kern.log

# Buscar errores de hardware
grep -i "error\|fail" /var/log/kern.log

# Dispositivos USB
grep -i "usb" /var/log/kern.log

# Errores de disco
grep -i "sda\|sdb" /var/log/kern.log | grep -i error
```

### /var/log/dmesg

Buffer de mensajes del kernel (boot y hardware):

```bash
# Ver mensajes de arranque
dmesg

# Ultimos mensajes
dmesg | tail -50

# Solo errores
dmesg --level=err,warn

# Con timestamps
dmesg -T

# Hardware nuevo conectado
dmesg | grep -i "usb\|attached"
```

### /var/log/boot.log

Mensajes de inicio del sistema:

```bash
cat /var/log/boot.log
# Servicios que iniciaron/fallaron al boot
```

---

## Logs de Tareas Programadas

### /var/log/cron

Ejecucion de cron jobs:

```bash
# Ver ejecuciones de cron
cat /var/log/cron

# Buscar por usuario
grep "alice" /var/log/cron

# Errores de cron
grep -i "error\|fail" /var/log/cron
```

### Formato

```
Jan 15 10:30:01 server CRON[1234]: (root) CMD (/usr/local/bin/backup.sh)
Jan 15 10:30:01 server CRON[1234]: (alice) CMD (/home/alice/script.sh)
```

### Relevancia SOC

```bash
# Cron jobs de root (persistencia?)
grep "(root)" /var/log/cron

# Jobs a horas inusuales
grep -E " 0[0-5]:" /var/log/cron
```

---

## Logs de Aplicaciones

### /var/log/apache2/ o /var/log/httpd/

```
access.log    # Requests HTTP
error.log     # Errores del servidor
```

```bash
# Ver accesos
tail -f /var/log/apache2/access.log

# Errores recientes
tail -50 /var/log/apache2/error.log

# IPs mas activas
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head

# 404 errors (posible scanning)
grep " 404 " /var/log/apache2/access.log
```

### /var/log/nginx/

Igual estructura que Apache:

```bash
# Requests sospechosos
grep -E "\.\.\/|select.*from|<script" /var/log/nginx/access.log
```

### /var/log/mysql/

```bash
# Error log de MySQL
/var/log/mysql/error.log

# Query log (si habilitado)
/var/log/mysql/query.log
```

---

## Logs de Paquetes

### /var/log/dpkg.log (Debian/Ubuntu)

```bash
# Paquetes instalados/removidos
cat /var/log/dpkg.log

# Instalaciones recientes
grep "install " /var/log/dpkg.log | tail -20

# Buscar paquete especifico
grep "nginx" /var/log/dpkg.log
```

### /var/log/yum.log o /var/log/dnf.log (RHEL)

```bash
# Transacciones de paquetes
cat /var/log/dnf.log

# Instalaciones
grep "Installed" /var/log/dnf.log
```

---

## Logs de Seguridad

### /var/log/fail2ban.log

Si fail2ban esta instalado:

```bash
# IPs baneadas
grep "Ban" /var/log/fail2ban.log

# Estadisticas
grep "Ban" /var/log/fail2ban.log | awk '{print $NF}' | sort | uniq -c | sort -rn
```

### /var/log/ufw.log (Ubuntu Firewall)

```bash
# Trafico bloqueado
grep "BLOCK" /var/log/ufw.log

# Por puerto
grep "DPT=22" /var/log/ufw.log
```

### /var/log/audit/audit.log (auditd)

Si auditd esta configurado:

```bash
# Ver eventos de auditoria
ausearch -ts recent

# Buscar por comando
ausearch -c passwd

# Buscar por usuario
ausearch -ua root

# Acceso a archivos
ausearch -f /etc/shadow
```

---

## Logs de Mail

### /var/log/mail.log

```bash
# Emails enviados
grep "sent" /var/log/mail.log

# Errores de envio
grep -i "error\|reject\|fail" /var/log/mail.log

# Emails a destinos externos
grep "to=" /var/log/mail.log | grep -v "@tudominio.com"
```

---

## Historial de Comandos

### ~/.bash_history

```bash
# Historial de usuario especifico
cat /home/alice/.bash_history

# Buscar comandos sospechosos
grep -E "wget|curl|nc|bash -i|python -c" /home/*/.bash_history

# Historial de root
cat /root/.bash_history
```

### /var/log/wtmp (logins)

```bash
# Ver logins (binario, usar last)
last

# Logins de usuario
last alice

# Reboots
last reboot
```

### /var/log/btmp (login fallidos)

```bash
# Ver intentos fallidos
lastb

# Ultimos 20 intentos
lastb | head -20
```

### /var/log/lastlog

```bash
# Ultimo login de cada usuario
lastlog

# Usuario especifico
lastlog -u alice
```

---

## Logs de Contenedores

### Docker

```bash
# Logs de contenedor
docker logs container_name

# En tiempo real
docker logs -f container_name

# Con timestamps
docker logs -t container_name

# Ubicacion de archivos
/var/lib/docker/containers/<container-id>/<container-id>-json.log
```

---

## Busqueda Global

```bash
# Buscar en todos los logs
grep -r "192.168.1.100" /var/log/

# Solo archivos de texto
grep -r --include="*.log" "error" /var/log/

# Excluir binarios
grep -rI "password" /var/log/
```

---

## Relevancia SOC

### Correlacion

```
Para investigar un incidente, revisar:
1. auth.log - quien entro
2. bash_history - que ejecuto
3. syslog - que paso en sistema
4. kern.log - hardware/drivers
5. cron - tareas programadas
6. access.log - actividad web
7. audit.log - accesos a archivos
```

### Indicadores por Log

| Log | Que buscar |
|-----|------------|
| kern.log | USB sospechosos, errores |
| cron | Jobs no autorizados |
| access.log | SQLi, XSS, scanning |
| dpkg.log | Software instalado |
| audit.log | Acceso a archivos sensibles |
| fail2ban | IPs atacantes |

---

## Preguntas de Repaso

1. **Donde encuentras el historial de comandos de un usuario?**
2. **Como ves las instalaciones recientes de paquetes?**
3. **Que comando muestra los ultimos logins del sistema?**

