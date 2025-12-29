---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - linux
  - journald
---

# Journalctl

## Resumen

> [!abstract] En una frase
> journalctl es la herramienta de systemd para consultar el journal, un sistema de logging moderno que almacena logs estructurados con metadatos enriquecidos.

---

## Journal vs Syslog

```
Syslog (tradicional):
- Archivos de texto plano
- Formato simple
- Facil de leer con herramientas Unix

Journal (moderno):
- Formato binario estructurado
- Metadatos enriquecidos
- Indices para busqueda rapida
- Integridad verificable
```

---

## Comandos Basicos

### Ver Logs

```bash
# Todos los logs
journalctl

# Ultimas lineas (paginado)
journalctl -e

# Sin paginador
journalctl --no-pager

# En tiempo real (como tail -f)
journalctl -f
journalctl -f -u ssh    # Solo de SSH
```

### Limitar Output

```bash
# Ultimas N lineas
journalctl -n 50

# Ultimas 24 horas
journalctl --since "24 hours ago"

# Hoy
journalctl --since today

# Rango de tiempo
journalctl --since "2025-01-15 10:00" --until "2025-01-15 12:00"

# Desde ultimo boot
journalctl -b

# Boot anterior
journalctl -b -1
```

---

## Filtrar por Unidad

```bash
# Logs de un servicio
journalctl -u ssh
journalctl -u nginx
journalctl -u apache2

# Multiples servicios
journalctl -u ssh -u nginx

# Kernel
journalctl -k
journalctl --dmesg
```

---

## Filtrar por Prioridad

```bash
# Solo errores y superiores
journalctl -p err

# Warning y superiores
journalctl -p warning

# Rango de prioridades
journalctl -p warning..err

# Niveles:
# emerg (0), alert (1), crit (2), err (3)
# warning (4), notice (5), info (6), debug (7)
```

---

## Filtrar por Metadatos

### Por PID/UID

```bash
# Proceso especifico
journalctl _PID=1234

# Usuario especifico
journalctl _UID=1000

# Ejecutable
journalctl _COMM=sshd
journalctl _EXE=/usr/sbin/sshd
```

### Por Hostname

```bash
journalctl _HOSTNAME=webserver
```

### Ver Campos Disponibles

```bash
# Ver todos los campos de un entry
journalctl -o verbose

# Listar valores de un campo
journalctl -F _COMM
journalctl -F _UID
```

---

## Formatos de Output

```bash
# Formato corto (default)
journalctl -o short

# Con timestamps precisos
journalctl -o short-precise

# Formato JSON (para parsing)
journalctl -o json
journalctl -o json-pretty

# Formato verbose (todos los campos)
journalctl -o verbose

# Solo mensajes
journalctl -o cat
```

---

## Ejemplos Practicos

### Investigar SSH

```bash
# Toda la actividad SSH
journalctl -u ssh

# Ultimos logins SSH
journalctl -u ssh | grep "Accepted"

# Logins fallidos
journalctl -u ssh | grep "Failed"

# En tiempo real
journalctl -f -u ssh
```

### Investigar Boot

```bash
# Problemas de boot actual
journalctl -b -p err

# Listar boots disponibles
journalctl --list-boots

# Boot especifico
journalctl -b -2    # Hace 2 boots
```

### Buscar en Mensajes

```bash
# Grep dentro de journal
journalctl | grep "error"

# Con -g (grep integrado)
journalctl -g "failed password"

# Case insensitive
journalctl -g "ERROR" --case-sensitive=no
```

### Servicios Fallando

```bash
# Servicios que fallaron
journalctl -p err -b

# Servicio especifico
journalctl -u nginx -p err --since "1 hour ago"
```

---

## Persistencia del Journal

```bash
# Por default puede ser volatil (RAM)
# Para persistir:

# Crear directorio
sudo mkdir -p /var/log/journal

# Reiniciar journald
sudo systemctl restart systemd-journald

# Verificar
journalctl --disk-usage
```

### Configuracion

```bash
# /etc/systemd/journald.conf

[Journal]
Storage=persistent          # persistent, volatile, auto
Compress=yes
SystemMaxUse=500M           # Espacio maximo
MaxRetentionSec=1month      # Tiempo de retencion
```

---

## Mantenimiento

```bash
# Espacio usado
journalctl --disk-usage

# Limpiar logs viejos
sudo journalctl --vacuum-time=7d    # Mantener 7 dias
sudo journalctl --vacuum-size=500M  # Mantener 500MB

# Verificar integridad
journalctl --verify
```

---

## Exportar Logs

```bash
# A archivo de texto
journalctl -u ssh > ssh_logs.txt

# A JSON
journalctl -u ssh -o json > ssh_logs.json

# Binario (para copiar a otro sistema)
journalctl -o export > all_logs.journal
```

---

## Relevancia SOC

### Ventajas para Analisis

```
✓ Busqueda rapida por indices
✓ Filtrado por multiples campos
✓ Timestamps precisos
✓ Contexto de cada mensaje (PID, UID, etc)
✓ No se puede manipular facilmente
```

### Queries de Investigacion

```bash
# Actividad de usuario
journalctl _UID=$(id -u alice) --since "1 week ago"

# Errores de autenticacion
journalctl -u ssh -p err --since "24 hours ago"

# Timeline de un incidente
journalctl --since "2025-01-15 10:00" --until "2025-01-15 11:00" -o short-precise

# Servicios que iniciaron recientemente
journalctl -b | grep "Started"
```

### Correlacionar con Otros Logs

```bash
# Combinar con grep para analisis
journalctl -u ssh -o cat | grep "Failed" | awk '{print $6}' | sort | uniq -c
```

### Enviar a SIEM

```bash
# Forward a syslog remoto
# En /etc/systemd/journald.conf:
ForwardToSyslog=yes

# O usar journalbeat (Elastic)
# O fluent-bit
```

---

## Preguntas de Repaso

1. **Como ves logs en tiempo real con journalctl?**
2. **Como filtras logs solo del ultimo boot?**
3. **Cual es la diferencia entre journal y syslog tradicional?**

