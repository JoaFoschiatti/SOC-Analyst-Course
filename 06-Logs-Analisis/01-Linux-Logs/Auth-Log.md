---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - linux
  - autenticacion
---

# Auth Log

## Resumen

> [!abstract] En una frase
> El auth.log (o secure en RHEL) registra todos los eventos de autenticacion del sistema, siendo critico para detectar intentos de acceso no autorizado.

---

## Ubicacion

```bash
# Debian/Ubuntu
/var/log/auth.log

# RHEL/CentOS/Fedora
/var/log/secure

# Ambos requieren permisos root para leer
sudo cat /var/log/auth.log
```

---

## Que Registra

```
✓ Logins locales (tty, GUI)
✓ Logins remotos (SSH)
✓ Intentos de login fallidos
✓ Uso de sudo
✓ Cambios de password
✓ Bloqueo/desbloqueo de cuentas
✓ Creacion de usuarios
✓ Apertura/cierre de sesiones
✓ PAM (Pluggable Authentication Modules)
```

---

## Formato de Entradas

### Login Exitoso SSH

```
Jan 15 10:30:45 server sshd[1234]: Accepted publickey for alice from 192.168.1.10 port 52431 ssh2: RSA SHA256:abc123...
Jan 15 10:30:45 server sshd[1234]: pam_unix(sshd:session): session opened for user alice by (uid=0)
```

### Login Fallido SSH

```
Jan 15 10:30:45 server sshd[1234]: Failed password for alice from 192.168.1.10 port 52431 ssh2
Jan 15 10:30:47 server sshd[1234]: Failed password for alice from 192.168.1.10 port 52431 ssh2
Jan 15 10:30:49 server sshd[1234]: Failed password for alice from 192.168.1.10 port 52431 ssh2
Jan 15 10:30:50 server sshd[1234]: Connection closed by 192.168.1.10 port 52431 [preauth]
```

### Usuario Invalido

```
Jan 15 10:30:45 server sshd[1234]: Invalid user hacker from 192.168.1.10 port 52431
Jan 15 10:30:45 server sshd[1234]: input_userauth_request: invalid user hacker [preauth]
```

### Uso de sudo

```
Jan 15 10:30:45 server sudo: alice : TTY=pts/0 ; PWD=/home/alice ; USER=root ; COMMAND=/bin/cat /etc/shadow
Jan 15 10:30:45 server sudo: pam_unix(sudo:session): session opened for user root by alice(uid=1000)
```

### sudo Fallido

```
Jan 15 10:30:45 server sudo: alice : command not allowed ; TTY=pts/0 ; PWD=/home/alice ; USER=root ; COMMAND=/bin/rm -rf /
```

### Cambio de Password

```
Jan 15 10:30:45 server passwd[1234]: pam_unix(passwd:chauthtok): password changed for alice
```

---

## Comandos de Analisis

### Logins Exitosos

```bash
# SSH logins exitosos
grep "Accepted" /var/log/auth.log

# Con IP de origen
grep "Accepted" /var/log/auth.log | awk '{print $1, $2, $3, $9, $11}'

# Contar por usuario
grep "Accepted" /var/log/auth.log | awk '{print $9}' | sort | uniq -c | sort -rn
```

### Logins Fallidos

```bash
# Todos los fallidos
grep "Failed password" /var/log/auth.log

# Contar por IP
grep "Failed password" /var/log/auth.log | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort | uniq -c | sort -rn

# Top 10 IPs con mas intentos fallidos
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head -10
```

### Usuarios Invalidos

```bash
# Usernames intentados que no existen
grep "Invalid user" /var/log/auth.log | awk '{print $8}' | sort | uniq -c | sort -rn
```

### Actividad sudo

```bash
# Todos los comandos sudo
grep "sudo:" /var/log/auth.log | grep "COMMAND="

# Solo los comandos
grep "COMMAND=" /var/log/auth.log | sed 's/.*COMMAND=//'

# Por usuario
grep "sudo:" /var/log/auth.log | grep "COMMAND=" | awk '{print $6}' | sort | uniq -c
```

### Sesiones

```bash
# Sesiones abiertas
grep "session opened" /var/log/auth.log

# Sesiones cerradas
grep "session closed" /var/log/auth.log
```

---

## Patrones Sospechosos

### Brute Force

```bash
# Muchos intentos fallidos de misma IP
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | awk '$1 > 10'

# Patron en tiempo real
tail -f /var/log/auth.log | grep --line-buffered "Failed password"
```

### Credential Stuffing

```bash
# Muchos usuarios intentados desde misma IP
grep "Invalid user" /var/log/auth.log | awk '{print $10}' | sort | uniq -c | awk '$1 > 5'
```

### Escalacion de Privilegios

```bash
# sudo a comandos sensibles
grep "sudo:" /var/log/auth.log | grep -E "passwd|shadow|sudoers|useradd|chmod 777"

# su exitosos
grep "su:" /var/log/auth.log | grep "session opened"
```

### Login Exitoso Despues de Fallas

```bash
# Buscar patron de fallas seguido de exito
# (Indica posible brute force exitoso)
grep -E "Failed password|Accepted" /var/log/auth.log | less
```

---

## One-Liners Utiles

```bash
# Timeline de logins por hora
grep "Accepted\|Failed" /var/log/auth.log | awk '{print $1, $2, substr($3,1,2)":00"}' | sort | uniq -c

# IPs unicas que intentaron conectar
grep "sshd" /var/log/auth.log | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort -u

# Usuarios con mas actividad sudo
grep "sudo:" /var/log/auth.log | awk -F: '{print $4}' | awk '{print $1}' | sort | uniq -c | sort -rn

# Comandos sudo mas usados
grep "COMMAND=" /var/log/auth.log | sed 's/.*COMMAND=//' | sort | uniq -c | sort -rn | head
```

---

## Script de Reporte

```bash
#!/bin/bash
# auth_report.sh

LOG="/var/log/auth.log"

echo "=== REPORTE DE AUTENTICACION ==="
echo "Generado: $(date)"
echo

echo "=== LOGINS EXITOSOS ==="
grep "Accepted" $LOG | wc -l
echo

echo "=== TOP 5 IPs CON LOGIN EXITOSO ==="
grep "Accepted" $LOG | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort | uniq -c | sort -rn | head -5
echo

echo "=== LOGINS FALLIDOS ==="
grep "Failed password" $LOG | wc -l
echo

echo "=== TOP 5 IPs CON INTENTOS FALLIDOS ==="
grep "Failed password" $LOG | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort | uniq -c | sort -rn | head -5
echo

echo "=== USUARIOS INVALIDOS INTENTADOS ==="
grep "Invalid user" $LOG | awk '{print $8}' | sort | uniq -c | sort -rn | head -10
```

---

## Relevancia SOC

### Alertas a Configurar

```
✓ >5 intentos fallidos en 5 minutos desde misma IP
✓ Login exitoso desde IP nueva/inusual
✓ Login exitoso de usuario que normalmente no usa SSH
✓ sudo a comandos sensibles
✓ Login a hora inusual (madrugada/fines de semana)
```

### Investigacion

```
Al investigar un incidente:
1. Identificar primer login sospechoso
2. Trazar todos los comandos ejecutados
3. Ver intentos previos de esa IP
4. Correlacionar con otros logs
5. Determinar si hay movimiento lateral
```

---

## Preguntas de Repaso

1. **Como identificas un ataque de brute force en auth.log?**
2. **Que comando usas para ver solo intentos de login fallidos?**
3. **Como monitoreas el uso de sudo en tiempo real?**

