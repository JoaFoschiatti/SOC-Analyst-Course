---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - filesystem
---

# Filesystem Linux

## Resumen

> [!abstract] En una frase
> El sistema de archivos Linux organiza todo en una estructura de arbol jerarquica comenzando desde la raiz (/), donde "todo es un archivo".

---

## Estructura Principal

```
/                              # Raiz - todo empieza aqui
│
├── bin/                       # Binarios esenciales (ls, cp, cat)
├── sbin/                      # Binarios del sistema (solo root)
│
├── etc/                       # Configuracion del sistema
│   ├── passwd                 # Usuarios del sistema
│   ├── shadow                 # Hashes de passwords
│   ├── hosts                  # Resolucion local de nombres
│   └── crontab                # Tareas programadas
│
├── home/                      # Directorios de usuarios
│   ├── alice/                 # Home de alice
│   └── bob/                   # Home de bob
│
├── root/                      # Home del usuario root
│
├── var/                       # Datos variables
│   ├── log/                   # ★ LOGS DEL SISTEMA ★
│   ├── www/                   # Archivos web
│   └── spool/                 # Colas (print, mail)
│
├── tmp/                       # Archivos temporales
│   └── (se borra al reiniciar)
│
├── usr/                       # Programas de usuario
│   ├── bin/                   # Binarios no esenciales
│   ├── lib/                   # Librerias
│   └── share/                 # Datos compartidos
│
├── opt/                       # Software opcional/terceros
│
├── dev/                       # Dispositivos (hardware)
│   ├── sda                    # Primer disco
│   ├── null                   # "Agujero negro"
│   └── random                 # Numeros aleatorios
│
├── proc/                      # Procesos (virtual)
│   └── [pid]/                 # Info de cada proceso
│
├── mnt/                       # Montajes temporales
└── media/                     # Medios removibles (USB)
```

---

## Directorios Criticos para SOC

### /var/log/ - Logs del Sistema

| Archivo | Contenido |
|---------|-----------|
| syslog | Mensajes generales |
| auth.log | Autenticacion (logins, sudo) |
| kern.log | Mensajes del kernel |
| apache2/access.log | Accesos web Apache |
| nginx/access.log | Accesos web Nginx |

### /etc/ - Configuracion

| Archivo | Contenido |
|---------|-----------|
| passwd | Lista de usuarios |
| shadow | Hashes de passwords |
| group | Grupos del sistema |
| hosts | DNS local |
| crontab | Tareas programadas |
| ssh/sshd_config | Config SSH |

### /home/ - Usuarios

Cada usuario tiene:
```
/home/usuario/
├── .bashrc            # Config de shell
├── .bash_history      # Historial de comandos
├── .ssh/              # Claves SSH
│   ├── authorized_keys
│   └── known_hosts
└── Desktop/
```

---

## Rutas Absolutas vs Relativas

### Absoluta

Comienza desde la raiz (/):
```bash
cd /home/alice/Documents
cat /var/log/auth.log
```

### Relativa

Desde donde estas:
```bash
cd Documents          # Entra a Documents en directorio actual
cat ../archivo.txt    # Sube un nivel y abre archivo
```

### Simbolos Especiales

| Simbolo | Significado |
|---------|-------------|
| / | Raiz |
| ~ | Home del usuario actual |
| . | Directorio actual |
| .. | Directorio padre |
| - | Directorio anterior |

```bash
cd ~          # Va a tu home
cd -          # Va al directorio anterior
ls .          # Lista directorio actual
ls ..         # Lista directorio padre
```

---

## Tipos de Archivos

```bash
ls -l
# -rw-r--r--  1 user group 1234 Jan 1 10:00 archivo.txt
# │
# └── Primer caracter indica tipo
```

| Caracter | Tipo |
|----------|------|
| - | Archivo regular |
| d | Directorio |
| l | Link simbolico |
| c | Character device |
| b | Block device |
| s | Socket |
| p | Pipe |

---

## Comandos de Navegacion

```bash
# Donde estoy
pwd

# Listar contenido
ls
ls -la         # Incluir ocultos, detalles
ls -lh         # Tamaños legibles

# Cambiar directorio
cd /var/log
cd ~           # Ir a home
cd -           # Ir a anterior

# Mostrar arbol
tree /var/log
tree -L 2      # Solo 2 niveles
```

---

## Archivos Ocultos

Comienzan con punto (.)

```bash
ls -a          # Mostrar ocultos
ls -la         # Ocultos con detalles

# Ejemplos
.bashrc        # Config de bash
.bash_history  # Historial
.ssh/          # Claves SSH
```

---

## Relevancia SOC

### Donde Buscar Evidencia

| Ubicacion | Evidencia |
|-----------|-----------|
| /var/log/ | Logs de actividad |
| /tmp/ | Malware temporal |
| ~/.bash_history | Comandos ejecutados |
| /etc/passwd | Usuarios sospechosos |
| /etc/crontab | Persistencia |
| ~/.ssh/ | Acceso remoto |

### Archivos Sospechosos

```
✓ Ejecutables en /tmp/
✓ Archivos ocultos en home
✓ Binarios en ubicaciones inusuales
✓ Archivos recientes en /dev/shm/
```

---

## Preguntas de Repaso

1. **Donde estan los logs de autenticacion?**
2. **Que contiene /etc/shadow?**
3. **Como listas archivos ocultos?**
