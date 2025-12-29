---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - linux
  - comandos
---

# Linux Commands Cheatsheet

## Navegacion

```bash
pwd                     # Directorio actual
ls -la                  # Listar con detalles
cd /path                # Cambiar directorio
cd ~                    # Home directory
cd -                    # Directorio anterior
tree -L 2               # Arbol de directorios
```

## Archivos

```bash
cat file                # Ver contenido
less file               # Ver paginado
head -n 20 file         # Primeras 20 lineas
tail -n 20 file         # Ultimas 20 lineas
tail -f file            # Follow en tiempo real
grep "pattern" file     # Buscar en archivo
grep -r "pattern" /dir  # Buscar recursivo
find / -name "*.log"    # Buscar por nombre
find / -mtime -1        # Modificados ultimo dia
```

## Permisos

```bash
chmod 755 file          # rwxr-xr-x
chmod u+x file          # Agregar execute a owner
chown user:group file   # Cambiar propietario
ls -la /file            # Ver permisos
```

## Procesos

```bash
ps aux                  # Todos los procesos
ps aux | grep nginx     # Filtrar proceso
top                     # Monitor en vivo
htop                    # Monitor mejorado
kill PID                # Terminar proceso
kill -9 PID             # Forzar terminar
pgrep nginx             # PID por nombre
pkill nginx             # Matar por nombre
```

## Red

```bash
ip addr                 # Ver IPs
ip route                # Tabla de ruteo
ss -tulnp               # Puertos listening
netstat -tulnp          # Alternativa
ping -c 4 host          # Ping
traceroute host         # Trace route
dig domain.com          # DNS lookup
host domain.com         # DNS simple
curl -I url             # HTTP headers
wget url                # Descargar
```

## Usuarios

```bash
whoami                  # Usuario actual
id                      # UID/GID
who                     # Usuarios conectados
w                       # Usuarios y actividad
last                    # Historial de logins
lastlog                 # Ultimo login por usuario
passwd                  # Cambiar password
su - user               # Cambiar a usuario
sudo command            # Ejecutar como root
```

## Sistema

```bash
uname -a                # Info del sistema
hostname                # Nombre del host
uptime                  # Tiempo encendido
df -h                   # Espacio en disco
du -sh /path            # Tamano de directorio
free -h                 # Memoria
cat /etc/os-release     # Version de OS
dmesg                   # Mensajes del kernel
```

## Logs

```bash
# Ubicaciones
/var/log/syslog         # Sistema (Debian)
/var/log/messages       # Sistema (RHEL)
/var/log/auth.log       # Autenticacion (Debian)
/var/log/secure         # Autenticacion (RHEL)

# Comandos
journalctl              # Systemd logs
journalctl -u sshd      # Logs de servicio
journalctl --since today
journalctl -f           # Follow

# Analisis
grep "Failed" /var/log/auth.log
zcat /var/log/syslog.1.gz | grep error
```

## Servicios (systemd)

```bash
systemctl status sshd   # Estado
systemctl start sshd    # Iniciar
systemctl stop sshd     # Detener
systemctl restart sshd  # Reiniciar
systemctl enable sshd   # Habilitar en boot
systemctl list-units    # Listar servicios
```

## Compresion

```bash
tar -czvf arch.tar.gz /dir    # Crear tar.gz
tar -xzvf arch.tar.gz         # Extraer tar.gz
zip -r arch.zip /dir          # Crear zip
unzip arch.zip                # Extraer zip
gzip file                     # Comprimir
gunzip file.gz                # Descomprimir
```

## SSH

```bash
ssh user@host           # Conectar
ssh -p 2222 user@host   # Puerto custom
ssh-keygen              # Generar keys
ssh-copy-id user@host   # Copiar key publica
scp file user@host:/path  # Copiar archivo
```

## Cron

```bash
crontab -l              # Ver crontab
crontab -e              # Editar crontab

# Formato:
# MIN HOUR DOM MON DOW command
# 0   2    *   *   *   /script.sh  # 2am diario
# */5 *    *   *   *   /script.sh  # cada 5 min
```

## Pipes y Redireccion

```bash
command > file          # Output a archivo (sobrescribe)
command >> file         # Output a archivo (append)
command 2>&1            # Stderr a stdout
command | grep pattern  # Pipe a grep
command1 && command2    # Ejecutar si exito
command1 || command2    # Ejecutar si fallo
```
