---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - linux
  - syslog
---

# Syslog

## Resumen

> [!abstract] En una frase
> Syslog es el sistema estandar de logging en Unix/Linux que centraliza mensajes de sistema, aplicaciones y red en archivos estructurados.

---

## Que es Syslog?

```
Syslog es:
- Protocolo estandar de logging
- Demonio del sistema (rsyslog, syslog-ng)
- Formato de mensaje

Funciones:
- Recolectar logs locales
- Recibir logs remotos
- Categorizar por facility/severity
- Rotar y mantener logs
```

---

## Ubicaciones de Logs

```
/var/log/syslog      # Debian/Ubuntu - mensajes generales
/var/log/messages    # RHEL/CentOS - mensajes generales
/var/log/auth.log    # Autenticacion (Debian)
/var/log/secure      # Autenticacion (RHEL)
/var/log/kern.log    # Mensajes del kernel
/var/log/dmesg       # Boot y hardware
/var/log/cron        # Cron jobs
/var/log/maillog     # Email server
```

---

## Formato de Mensaje

### Formato BSD Tradicional

```
Jan 15 10:30:45 hostname process[PID]: mensaje
│   │     │       │        │     │      │
│   │     │       │        │     │      └── Contenido del mensaje
│   │     │       │        │     └── PID del proceso
│   │     │       │        └── Nombre del proceso
│   │     │       └── Nombre del host
│   │     └── Hora
│   └── Dia
└── Mes

Ejemplo:
Jan 15 10:30:45 webserver nginx[1234]: 192.168.1.10 - - GET /index.html 200
```

### Formato RFC 5424 (Moderno)

```
<PRI>VERSION TIMESTAMP HOSTNAME APP-NAME PROCID MSGID STRUCTURED-DATA MSG

Ejemplo:
<34>1 2025-01-15T10:30:45.003Z webserver nginx 1234 - - 192.168.1.10 GET /
```

---

## Facility y Severity

### Facility (Fuente del Mensaje)

| Codigo | Facility | Descripcion |
|--------|----------|-------------|
| 0 | kern | Kernel |
| 1 | user | Programas de usuario |
| 2 | mail | Sistema de correo |
| 3 | daemon | Demonios del sistema |
| 4 | auth | Seguridad/autenticacion |
| 5 | syslog | Mensajes de syslog |
| 10 | authpriv | Seguridad privada |
| 16-23 | local0-7 | Uso local |

### Severity (Prioridad)

| Codigo | Severity | Descripcion |
|--------|----------|-------------|
| 0 | emerg | Sistema inutilizable |
| 1 | alert | Accion inmediata requerida |
| 2 | crit | Condiciones criticas |
| 3 | err | Condiciones de error |
| 4 | warning | Advertencias |
| 5 | notice | Normal pero significativo |
| 6 | info | Informativo |
| 7 | debug | Mensajes de debug |

### Priority (PRI)

```
PRI = (Facility * 8) + Severity

Ejemplo:
Facility auth (4) + Severity warning (4) = (4 * 8) + 4 = 36
<36> en el mensaje
```

---

## Configuracion rsyslog

### Archivo Principal

```bash
/etc/rsyslog.conf
/etc/rsyslog.d/*.conf   # Archivos adicionales
```

### Reglas Basicas

```bash
# Sintaxis: facility.severity    destino

# Todo del kernel a kern.log
kern.*                          /var/log/kern.log

# Autenticacion a auth.log
auth,authpriv.*                 /var/log/auth.log

# Todo excepto auth a syslog
*.*;auth,authpriv.none          /var/log/syslog

# Solo errores y peores
*.err                           /var/log/errors.log

# Warning y superiores de mail
mail.warning                    /var/log/mail.warn
```

### Enviar a Servidor Remoto

```bash
# UDP
*.* @192.168.1.100:514

# TCP
*.* @@192.168.1.100:514

# Con template
*.* @@siem.empresa.com:514;RSYSLOG_SyslogProtocol23Format
```

### Recibir Logs Remotos

```bash
# En /etc/rsyslog.conf

# Habilitar UDP
module(load="imudp")
input(type="imudp" port="514")

# Habilitar TCP
module(load="imtcp")
input(type="imtcp" port="514")
```

---

## Comandos de Analisis

### Ver Logs

```bash
# Ver syslog
cat /var/log/syslog
tail -f /var/log/syslog        # En tiempo real
less /var/log/syslog           # Navegable

# Ultimas N lineas
tail -100 /var/log/syslog

# Buscar patron
grep "error" /var/log/syslog
grep -i "failed" /var/log/syslog
```

### Filtrar por Tiempo

```bash
# Logs de hoy (si formato incluye fecha)
grep "Jan 15" /var/log/syslog

# Con awk para rango de horas
awk '/Jan 15 10:/ || /Jan 15 11:/' /var/log/syslog
```

### Contar Eventos

```bash
# Contar lineas con error
grep -c "error" /var/log/syslog

# Eventos por hora
awk '{print $1, $2, substr($3,1,2)":00"}' /var/log/syslog | sort | uniq -c
```

### Logs Comprimidos

```bash
# Ver rotados comprimidos
zcat /var/log/syslog.2.gz
zgrep "error" /var/log/syslog.*.gz
```

---

## Rotacion de Logs

### logrotate

```bash
# Configuracion en /etc/logrotate.d/

/var/log/syslog {
    rotate 7          # Mantener 7 archivos
    daily             # Rotar diariamente
    compress          # Comprimir antiguos
    delaycompress     # No comprimir el mas reciente
    missingok         # No error si falta
    notifempty        # No rotar si vacio
    postrotate
        /usr/lib/rsyslog/rsyslog-rotate
    endscript
}
```

---

## Relevancia SOC

### Que Buscar en Syslog

```bash
# Errores criticos
grep -E "emerg|alert|crit|error" /var/log/syslog

# Servicios reiniciando
grep -E "starting|stopped|restarting" /var/log/syslog

# Kernel panics
grep -i "panic" /var/log/kern.log

# OOM (Out of Memory)
grep -i "killed process" /var/log/syslog
```

### Indicadores de Compromiso

```bash
# Servicios sospechosos iniciando
grep "started" /var/log/syslog | grep -v known_services

# Cambios de tiempo
grep "time" /var/log/syslog

# Nuevos usuarios/grupos
grep -E "useradd|groupadd|usermod" /var/log/syslog
```

### Centralizar para SIEM

```
Enviar todos los logs Linux a SIEM:
- Configurar rsyslog para forward
- O usar agente (Filebeat, Fluentd)
- Normalizar formato
- Correlacionar con otros eventos
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre facility y severity?**
2. **Como envias logs a un servidor remoto con rsyslog?**
3. **Como buscas errores en logs rotados comprimidos?**

