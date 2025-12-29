---
created: 2025-01-01
type: lab
level: 1
lab-number: 2
estimated-time: 45min
status: not-started
tags:
  - lab
  - linux
  - comandos
  - basico
---

# Lab 002: Comandos Linux Basicos

## Objetivo

Practicar comandos esenciales de Linux para navegacion, archivos, y logs.

---

## Prerequisitos

- VM con Linux (Ubuntu/Kali)
- Acceso a terminal

---

## Parte 1: Navegacion

### Ejercicio 1.1: Explorar el sistema

```bash
# Ver directorio actual
pwd

# Listar contenido
ls -la

# Cambiar a /var/log
cd /var/log

# Volver a home
cd ~

# Ver estructura de /etc
ls -la /etc | head -20
```

### Tarea

1. Navega a `/var/log`
2. Lista todos los archivos (incluyendo ocultos)
3. Encuentra el archivo de log mas grande
4. Vuelve a tu home directory

---

## Parte 2: Archivos y Directorios

### Ejercicio 2.1: Crear estructura

```bash
# Crear directorio de practica
mkdir -p ~/lab-linux/logs
mkdir -p ~/lab-linux/scripts

# Crear archivos
touch ~/lab-linux/notas.txt
echo "Hola mundo" > ~/lab-linux/archivo1.txt

# Copiar archivo
cp ~/lab-linux/archivo1.txt ~/lab-linux/archivo2.txt

# Mover archivo
mv ~/lab-linux/archivo2.txt ~/lab-linux/logs/

# Ver contenido
cat ~/lab-linux/archivo1.txt
```

### Tarea

1. Crea un directorio `~/soc-practice`
2. Dentro crea subdirectorios: `evidence`, `logs`, `reports`
3. Crea un archivo `notes.txt` en cada subdirectorio
4. Lista la estructura con `tree` o `ls -R`

---

## Parte 3: Busqueda

### Ejercicio 3.1: Usar find

```bash
# Buscar archivos por nombre
find /var/log -name "*.log" 2>/dev/null

# Buscar archivos modificados hoy
find /var/log -mtime 0 2>/dev/null

# Buscar archivos de cierto tamano
find /var -size +10M 2>/dev/null | head
```

### Ejercicio 3.2: Usar grep

```bash
# Buscar texto en archivo
grep "error" /var/log/syslog

# Case insensitive
grep -i "error" /var/log/syslog

# Con contexto
grep -B2 -A2 "error" /var/log/syslog

# Recursivo
grep -r "password" /etc/ 2>/dev/null
```

### Tarea

1. Encuentra todos los archivos `.conf` en `/etc`
2. Busca la palabra "root" en `/etc/passwd`
3. Encuentra archivos modificados en la ultima hora en tu home

---

## Parte 4: Permisos

### Ejercicio 4.1: Entender permisos

```bash
# Ver permisos
ls -la /etc/passwd

# Interpretar:
# -rw-r--r-- = file, owner rw, group r, others r

# Cambiar permisos
chmod 755 ~/lab-linux/scripts/
chmod 644 ~/lab-linux/notas.txt

# Cambiar propietario (como root)
# chown user:group archivo
```

### Tarea

1. Crea un script `test.sh` en `~/lab-linux/scripts`
2. Dale permisos de ejecucion
3. Verificar que puedes ejecutarlo

---

## Parte 5: Procesos

### Ejercicio 5.1: Ver procesos

```bash
# Lista de procesos
ps aux

# Top interactivo
top
# (q para salir)

# Procesos por nombre
ps aux | grep sshd

# Arbol de procesos
pstree
```

### Tarea

1. Encuentra el PID del proceso que mas CPU consume
2. Lista todos los procesos de tu usuario
3. Identifica cuantos procesos hay corriendo

---

## Parte 6: Logs

### Ejercicio 6.1: Leer logs

```bash
# Ver ultimas lineas
tail /var/log/syslog

# Seguir en tiempo real
tail -f /var/log/syslog
# (Ctrl+C para salir)

# Ver primeras lineas
head /var/log/syslog

# Ver con less (navegable)
less /var/log/syslog
# (q para salir)
```

### Ejercicio 6.2: Filtrar logs

```bash
# Buscar errores en syslog
grep -i "error\|fail\|warn" /var/log/syslog | tail -20

# Auth logs
sudo cat /var/log/auth.log | grep "Failed"
```

### Tarea

1. Encuentra los ultimos 5 intentos de login fallido
2. Cuenta cuantas lineas tiene `/var/log/syslog`
3. Busca eventos de hoy en auth.log

---

## Verificacion

Responde:
1. Que comando muestra el directorio actual?
2. Como haces un archivo ejecutable?
3. Como sigues un log en tiempo real?
4. Que comando busca texto dentro de archivos?

---

## Comandos Aprendidos

```
pwd, ls, cd           - Navegacion
mkdir, touch, cp, mv  - Archivos
find, grep            - Busqueda
chmod, chown          - Permisos
ps, top               - Procesos
cat, head, tail, less - Ver archivos
```
