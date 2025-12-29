---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 5
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - permisos
  - seguridad
---

# Permisos en Linux

## Resumen

> [!abstract] En una frase
> Linux usa un sistema de permisos de lectura, escritura y ejecucion (rwx) para controlar quien puede acceder a cada archivo.

---

## Entender Permisos

### Ver Permisos

```bash
ls -l archivo.txt
-rw-r--r-- 1 alice users 1234 Jan 1 10:00 archivo.txt
│└┬┘└┬┘└┬┘
│ │  │  └── Otros (everyone else)
│ │  └── Grupo (users)
│ └── Propietario (alice)
└── Tipo (- archivo, d directorio)
```

### Significado de rwx

| Permiso | Archivo | Directorio |
|---------|---------|------------|
| r (read) | Leer contenido | Listar contenido |
| w (write) | Modificar | Crear/eliminar archivos |
| x (execute) | Ejecutar | Entrar (cd) |

### Representacion Numerica

```
r = 4
w = 2
x = 1

Ejemplos:
rwx = 4+2+1 = 7
rw- = 4+2+0 = 6
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4
```

### Permisos Comunes

| Numero | Simbolico | Uso |
|--------|-----------|-----|
| 755 | rwxr-xr-x | Ejecutables, directorios |
| 644 | rw-r--r-- | Archivos normales |
| 600 | rw------- | Archivos privados |
| 700 | rwx------ | Directorios privados |
| 777 | rwxrwxrwx | Todos pueden todo (PELIGROSO) |

---

## Cambiar Permisos

### chmod - Change Mode

```bash
# Modo numerico
chmod 755 script.sh
chmod 644 archivo.txt
chmod 600 secreto.txt

# Modo simbolico
chmod u+x script.sh      # Agregar ejecucion a propietario
chmod g-w archivo.txt    # Quitar escritura a grupo
chmod o-rwx privado.txt  # Quitar todo a otros
chmod a+r publico.txt    # Agregar lectura a todos

# Recursivo
chmod -R 755 directorio/
```

### Simbolos chmod

| Simbolo | Significado |
|---------|-------------|
| u | User (propietario) |
| g | Group |
| o | Others |
| a | All (todos) |
| + | Agregar permiso |
| - | Quitar permiso |
| = | Establecer exacto |

---

## Cambiar Propietario

### chown - Change Owner

```bash
# Cambiar propietario
sudo chown alice archivo.txt

# Cambiar propietario y grupo
sudo chown alice:developers archivo.txt

# Recursivo
sudo chown -R alice:alice directorio/
```

### chgrp - Change Group

```bash
sudo chgrp developers archivo.txt
```

---

## Permisos Especiales

### SUID (Set User ID)

Ejecuta con permisos del propietario:

```bash
ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root ... /usr/bin/passwd
    │
    └── 's' en lugar de 'x' = SUID

# Ver archivos SUID
find / -perm -u+s -type f 2>/dev/null
```

> [!warning] SUID y Seguridad
> Archivos SUID como root pueden ser vectores de escalacion de privilegios.

### SGID (Set Group ID)

Ejecuta con permisos del grupo:

```bash
ls -l archivo
-rwxr-sr-x  # 's' en grupo = SGID
```

### Sticky Bit

En directorios, solo el propietario puede eliminar:

```bash
ls -ld /tmp
drwxrwxrwt  # 't' al final = sticky bit
```

---

## Permisos por Defecto

### umask

Define permisos por defecto para nuevos archivos:

```bash
umask
# 0022

# Nuevos archivos: 666 - 022 = 644 (rw-r--r--)
# Nuevos directorios: 777 - 022 = 755 (rwxr-xr-x)
```

---

## Relevancia SOC

### Permisos Sospechosos

```bash
# Archivos con permisos 777 (muy permisivos)
find / -perm 777 -type f 2>/dev/null

# Archivos SUID (escalacion privilegios)
find / -perm -u+s -type f 2>/dev/null

# Archivos SGID
find / -perm -g+s -type f 2>/dev/null

# Archivos de root escribibles por otros
find / -user root -perm -o+w -type f 2>/dev/null

# Ejecutables en /tmp
find /tmp -perm -u+x -type f 2>/dev/null
```

### Indicadores de Compromiso

```
✓ SUID binaries en ubicaciones inusuales
✓ Archivos 777 en /etc o /var
✓ Cambios recientes en permisos de archivos criticos
✓ Scripts ejecutables en /tmp
✓ Archivos de root modificables por usuarios normales
```

### Archivos Criticos a Verificar

```bash
# Permisos correctos para archivos sensibles
ls -l /etc/passwd      # Deberia ser 644
ls -l /etc/shadow      # Deberia ser 640 o 600
ls -l /etc/sudoers     # Deberia ser 440
ls -l ~/.ssh/          # Deberia ser 700
ls -l ~/.ssh/id_rsa    # Deberia ser 600
```

---

## Preguntas de Repaso

1. **Que significa el permiso 755?**
2. **Que es SUID y por que es riesgoso?**
3. **Como buscas archivos con permisos 777?**
