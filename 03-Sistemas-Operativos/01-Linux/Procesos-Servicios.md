---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 7
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - procesos
  - servicios
---

# Procesos y Servicios Linux

## Resumen

> [!abstract] En una frase
> Los procesos son programas en ejecucion identificados por PID, y los servicios son procesos que corren en background proporcionando funcionalidades del sistema.

---

## Ver Procesos

### ps - Process Status

```bash
# Procesos del usuario actual
ps

# Todos los procesos (formato completo)
ps aux

# Arbol de procesos
ps auxf

# Procesos de un usuario
ps -u alice

# Buscar proceso especifico
ps aux | grep nginx
```

### Entender ps aux

```
USER  PID %CPU %MEM    VSZ   RSS TTY  STAT START   TIME COMMAND
root    1  0.0  0.1 169836 13000 ?    Ss   Jan01   0:03 /sbin/init
│       │   │    │      │     │   │    │
│       │   │    │      │     │   │    └── Estado del proceso
│       │   │    │      │     │   └── Terminal
│       │   │    │      │     └── Memoria fisica (KB)
│       │   │    │      └── Memoria virtual (KB)
│       │   │    └── % de memoria
│       │   └── % de CPU
│       └── Process ID
└── Usuario que lo ejecuta
```

### Estados de Proceso (STAT)

| Estado | Significado |
|--------|-------------|
| R | Running (ejecutando) |
| S | Sleeping (esperando) |
| D | Uninterruptible sleep (I/O) |
| Z | Zombie (terminado pero no limpiado) |
| T | Stopped (detenido) |

---

## Monitoreo en Tiempo Real

### top

```bash
top

# Atajos en top:
# k - Matar proceso (pide PID)
# r - Renice (cambiar prioridad)
# M - Ordenar por memoria
# P - Ordenar por CPU
# q - Salir
```

### htop (mejor interfaz)

```bash
htop

# Navegacion con flechas
# F9 - Matar proceso
# F6 - Ordenar
# F5 - Vista de arbol
```

---

## Matar Procesos

### kill

```bash
# Terminar proceso (graceful)
kill PID

# Forzar terminacion
kill -9 PID

# Por nombre
killall firefox
pkill -f "python script"
```

### Señales Comunes

| Señal | Numero | Efecto |
|-------|--------|--------|
| SIGTERM | 15 | Terminar (default) |
| SIGKILL | 9 | Matar forzado |
| SIGSTOP | 19 | Pausar |
| SIGCONT | 18 | Continuar |

---

## Servicios (systemd)

### Ver Estado

```bash
# Estado de servicio
systemctl status ssh

# Listar servicios
systemctl list-units --type=service

# Solo activos
systemctl list-units --type=service --state=running
```

### Controlar Servicios

```bash
# Iniciar
sudo systemctl start nginx

# Detener
sudo systemctl stop nginx

# Reiniciar
sudo systemctl restart nginx

# Recargar config (sin reiniciar)
sudo systemctl reload nginx

# Habilitar al inicio
sudo systemctl enable nginx

# Deshabilitar
sudo systemctl disable nginx
```

---

## Conexiones de Red por Proceso

### netstat

```bash
# Conexiones con PID
netstat -tulnp

# Solo TCP establecidas
netstat -tnp
```

### ss (mas moderno)

```bash
# Todas las conexiones
ss -tulnp

# Solo TCP
ss -tnp

# Conexiones establecidas
ss -tnp state established

# Proceso especifico
ss -tnp | grep :22
```

### lsof

```bash
# Archivos abiertos por proceso
lsof -p PID

# Conexiones de red
lsof -i

# Puerto especifico
lsof -i :80

# Proceso por nombre
lsof -c nginx
```

---

## Background y Foreground

```bash
# Ejecutar en background
comando &

# Mover a background
Ctrl+Z
bg

# Traer a foreground
fg

# Ver jobs
jobs
```

---

## Relevancia SOC

### Procesos Sospechosos

```bash
# Procesos con conexiones de red
ss -tnp

# Procesos de root inusuales
ps aux | grep ^root

# Procesos sin terminal (posible backdoor)
ps aux | awk '$7 == "?" {print}'

# Procesos con alto CPU
ps aux --sort=-%cpu | head

# Procesos recientes
ps aux --sort=-start_time | head
```

### Indicadores de Compromiso

```
✓ Procesos con nombres raros o aleatorios
✓ Shells ejecutados por servicios web (www-data con /bin/bash)
✓ Conexiones a IPs externas desde procesos internos
✓ Procesos crypto-mining (alto CPU)
✓ Servicios escuchando en puertos inusuales
```

### Comandos de Investigacion

```bash
# Que proceso usa el puerto 4444?
ss -tnlp | grep :4444
lsof -i :4444

# Conexiones de un proceso
lsof -p PID -i

# Archivos abiertos por proceso
lsof -p PID

# Directorio de trabajo del proceso
ls -l /proc/PID/cwd

# Ejecutable del proceso
ls -l /proc/PID/exe

# Variables de entorno
cat /proc/PID/environ | tr '\0' '\n'
```

---

## Preguntas de Repaso

1. **Como ves todos los procesos con detalles?**
2. **Como encuentras que proceso usa el puerto 80?**
3. **Cual es la diferencia entre kill y kill -9?**
