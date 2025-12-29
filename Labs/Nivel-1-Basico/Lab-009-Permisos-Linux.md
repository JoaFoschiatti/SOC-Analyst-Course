---
created: 2025-01-01
type: lab
level: 1
lab-number: 9
estimated-time: 40min
status: not-started
tags:
  - lab
  - linux
  - permisos
  - seguridad
---

# Lab 009: Permisos en Linux

## Objetivo

Entender y manipular permisos de archivos en Linux para analisis de seguridad.

---

## Prerequisitos

- VM Linux
- Acceso como usuario normal y root

---

## Parte 1: Entender Permisos

### Ejercicio 1.1: Ver permisos

```bash
# Crear directorio de practica
mkdir ~/lab-permisos
cd ~/lab-permisos

# Crear archivos
touch archivo1.txt
echo "contenido" > archivo2.txt
mkdir carpeta1

# Ver permisos
ls -l
```

### Salida ejemplo

```
-rw-r--r-- 1 user group    0 Jan  1 10:00 archivo1.txt
-rw-r--r-- 1 user group   10 Jan  1 10:00 archivo2.txt
drwxr-xr-x 2 user group 4096 Jan  1 10:00 carpeta1
```

### Desglose

```
-rw-r--r--
│└┬┘└┬┘└┬┘
│ │  │  └── Others (otros)
│ │  └───── Group (grupo)
│ └──────── User/Owner (propietario)
└────────── Type (- file, d directory, l link)

r = read (4)
w = write (2)
x = execute (1)
```

---

## Parte 2: Notacion Octal

### Ejercicio 2.1: Calcular valores

```
Permisos → Octal:

rwx = 4+2+1 = 7
rw- = 4+2+0 = 6
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4
--- = 0+0+0 = 0

Ejemplos comunes:
rwxr-xr-x = 755
rw-r--r-- = 644
rwx------ = 700
rw-rw-r-- = 664
```

### Tarea

Calcula el valor octal de:
1. rwxrwxrwx
2. rw-------
3. r-xr-x---

---

## Parte 3: chmod - Cambiar Permisos

### Ejercicio 3.1: Usando octal

```bash
# Dar permisos completos al owner
chmod 700 archivo1.txt
ls -l archivo1.txt

# Permisos tipicos de archivo
chmod 644 archivo1.txt
ls -l archivo1.txt

# Permisos tipicos de script
chmod 755 script.sh
ls -l script.sh
```

### Ejercicio 3.2: Usando simbolico

```bash
# Agregar permiso
chmod u+x archivo1.txt    # user + execute
chmod g+w archivo1.txt    # group + write
chmod o-r archivo1.txt    # others - read

# Multiples permisos
chmod u+rwx archivo1.txt
chmod go-rwx archivo1.txt

# Todos
chmod a+r archivo1.txt    # all + read
```

### Tarea

1. Crea archivo `script.sh` con permisos 644
2. Hazlo ejecutable solo para el owner
3. Quita todos los permisos para others

---

## Parte 4: chown - Cambiar Propietario

### Ejercicio 4.1: Cambiar owner

```bash
# Ver propietario actual
ls -l archivo1.txt

# Cambiar owner (requiere root)
sudo chown root archivo1.txt
ls -l archivo1.txt

# Cambiar owner y grupo
sudo chown root:root archivo1.txt

# Solo cambiar grupo
sudo chgrp users archivo1.txt
```

### Tarea

1. Crea archivo como tu usuario
2. Cambia owner a root
3. Verifica el cambio

---

## Parte 5: Permisos Especiales

### Ejercicio 5.1: SUID

```bash
# SUID - ejecutar como owner
# Ejemplo: passwd siempre ejecuta como root

ls -l /usr/bin/passwd
# -rwsr-xr-x → la 's' indica SUID

# Buscar archivos SUID
find / -perm -4000 2>/dev/null | head -20
```

### Ejercicio 5.2: SGID

```bash
# SGID - ejecutar como grupo
ls -l /usr/bin/wall
# -rwxr-sr-x → 's' en grupo indica SGID

# Buscar archivos SGID
find / -perm -2000 2>/dev/null | head -20
```

### Ejercicio 5.3: Sticky Bit

```bash
# Sticky bit - solo owner puede borrar
ls -ld /tmp
# drwxrwxrwt → 't' indica sticky bit

# Crear directorio con sticky bit
mkdir test_sticky
chmod 1777 test_sticky
ls -ld test_sticky
```

### Tarea

1. Lista 5 archivos SUID del sistema
2. Por que passwd tiene SUID?
3. Por que /tmp tiene sticky bit?

---

## Parte 6: Buscar Permisos Peligrosos

### Ejercicio 6.1: World-writable files

```bash
# Archivos que cualquiera puede escribir
find /etc -perm -002 2>/dev/null

# Archivos world-writable fuera de /tmp
find / -perm -002 -type f ! -path "/tmp/*" ! -path "/var/tmp/*" 2>/dev/null
```

### Ejercicio 6.2: Archivos sin owner

```bash
# Archivos sin usuario valido
find / -nouser 2>/dev/null

# Archivos sin grupo valido
find / -nogroup 2>/dev/null
```

### Ejercicio 6.3: Configuraciones peligrosas

```bash
# Archivos .ssh con permisos incorrectos
find ~/.ssh -type f -perm /077 2>/dev/null

# Scripts ejecutables en /tmp
find /tmp -type f -executable 2>/dev/null

# Archivos SUID de usuario (no root)
find / -perm -4000 ! -uid 0 2>/dev/null
```

### Tarea

1. Busca archivos world-writable en /var
2. Encuentra scripts ejecutables en /tmp
3. Lista archivos SUID que no son de root

---

## Parte 7: Permisos para SOC

### Ejercicio 7.1: Analisis de seguridad

```bash
# Verificar permisos de archivos criticos
ls -l /etc/passwd    # Debe ser 644
ls -l /etc/shadow    # Debe ser 640 o 600
ls -l /etc/sudoers   # Debe ser 440

# SSH config
ls -l ~/.ssh/id_rsa  # Debe ser 600
ls -l ~/.ssh/authorized_keys  # Debe ser 600 o 644
```

### Ejercicio 7.2: Script de auditoria basico

```bash
#!/bin/bash
# Auditoria de permisos

echo "=== SUID Files ==="
find /usr/bin -perm -4000 2>/dev/null

echo ""
echo "=== World-Writable Files ==="
find /etc -perm -002 2>/dev/null

echo ""
echo "=== Critical File Permissions ==="
ls -l /etc/passwd /etc/shadow /etc/sudoers 2>/dev/null
```

### Tarea

1. Verifica permisos de /etc/passwd
2. Verifica permisos de /etc/shadow
3. Algun archivo tiene permisos incorrectos?

---

## Ejercicio Final: Investigacion

### Scenario

Un atacante pudo modificar archivos del sistema. Investiga:

```bash
# Buscar archivos modificados recientemente
find /etc -mtime -1 -type f 2>/dev/null

# Buscar archivos con permisos inusuales
find /usr/bin -perm -4000 -mtime -7 2>/dev/null

# Verificar archivos criticos
stat /etc/passwd
stat /etc/shadow
```

### Preguntas

1. Que archivos se modificaron en las ultimas 24h?
2. Hay nuevos archivos SUID?
3. Cambiaron los permisos de archivos criticos?

---

## Verificacion

Responde:
1. Que significa rwxr-xr-- en octal?
2. Que hace el bit SUID?
3. Como buscas archivos world-writable?
4. Por que /etc/shadow no debe ser world-readable?

---

## Cheatsheet

```bash
# Ver permisos
ls -l file
stat file

# Cambiar permisos
chmod 755 file
chmod u+x file
chmod go-w file

# Cambiar owner
chown user:group file

# Buscar permisos
find / -perm -4000    # SUID
find / -perm -2000    # SGID
find / -perm -002     # World-writable

# Permisos comunes
644 = rw-r--r--  # Archivos normales
755 = rwxr-xr-x  # Directorios/scripts
600 = rw-------  # Archivos privados
700 = rwx------  # Directorios privados
```
