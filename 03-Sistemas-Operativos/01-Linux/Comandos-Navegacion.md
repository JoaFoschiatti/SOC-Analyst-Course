---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - comandos
---

# Comandos de Navegacion Linux

## Resumen

> [!abstract] En una frase
> Los comandos de navegacion te permiten moverte por el sistema de archivos, listar contenidos y encontrar archivos.

---

## pwd - Print Working Directory

Muestra donde estas:

```bash
pwd
# /home/usuario
```

---

## cd - Change Directory

```bash
# Ir a directorio especifico
cd /var/log

# Ir a home
cd ~
cd

# Subir un nivel
cd ..

# Subir dos niveles
cd ../..

# Ir al anterior
cd -

# Ir a ruta con espacios
cd "Mis Documentos"
cd Mis\ Documentos
```

---

## ls - List

```bash
# Listar basico
ls

# Lista larga (permisos, tamaño, fecha)
ls -l

# Incluir ocultos
ls -a

# Combinado
ls -la

# Tamaños legibles
ls -lh

# Ordenar por tiempo (nuevo primero)
ls -lt

# Ordenar por tamaño
ls -lS

# Recursivo
ls -R

# Solo directorios
ls -d */

# Con colores
ls --color
```

### Entender ls -l

```
-rw-r--r-- 1 alice users 4096 Jan 15 10:30 archivo.txt
│├──┼──┼──│   │     │     │      │          │
││  │  │  │   │     │     │      │          └── Nombre
││  │  │  │   │     │     │      └── Fecha modificacion
││  │  │  │   │     │     └── Tamaño en bytes
││  │  │  │   │     └── Grupo
││  │  │  │   └── Propietario
││  │  │  └── Permisos otros
││  │  └── Permisos grupo
││  └── Permisos propietario
│└── Tipo (- archivo, d directorio)
└── Links
```

---

## find - Buscar Archivos

```bash
# Por nombre
find /home -name "*.txt"

# Ignorar mayusculas
find /home -iname "*.TXT"

# Por tipo
find /var -type f          # Archivos
find /var -type d          # Directorios

# Por tamaño
find / -size +100M         # Mayor a 100MB
find / -size -1k           # Menor a 1KB

# Por tiempo de modificacion
find /var -mtime -1        # Modificado hace menos de 1 dia
find /tmp -mmin -30        # Modificado hace menos de 30 min

# Por permisos
find / -perm 777           # Permisos 777
find / -perm -u+s          # SUID bit

# Por propietario
find /home -user alice

# Ejecutar comando en resultados
find /tmp -name "*.log" -exec rm {} \;
find /var/log -name "*.log" -exec grep "error" {} \;

# Combinar condiciones
find /home -name "*.txt" -size +1M -mtime -7
```

---

## locate - Busqueda Rapida

Usa base de datos indexada (mas rapido que find):

```bash
# Buscar archivo
locate passwd

# Actualizar base de datos
sudo updatedb

# Ignorar mayusculas
locate -i documento
```

---

## which / whereis - Encontrar Comandos

```bash
# Donde esta un comando
which python
# /usr/bin/python

# Mas informacion
whereis python
# python: /usr/bin/python /usr/lib/python /usr/share/man/man1/python.1.gz
```

---

## tree - Ver Estructura

```bash
# Arbol de directorio
tree /var/log

# Limitar profundidad
tree -L 2 /var

# Solo directorios
tree -d /home

# Incluir ocultos
tree -a
```

---

## Wildcards (Comodines)

| Wildcard | Significado | Ejemplo |
|----------|-------------|---------|
| * | Cualquier cosa | *.txt |
| ? | Un caracter | archivo?.txt |
| [abc] | a, b, o c | [abc].txt |
| [0-9] | Rango numerico | log[0-9].txt |
| [!abc] | Excepto a,b,c | [!0-9]*.txt |

```bash
# Todos los .log
ls *.log

# Archivos que empiezan con a
ls a*

# Archivos con un caracter antes de .txt
ls ?.txt

# Archivos log1.txt a log9.txt
ls log[1-9].txt
```

---

## Relevancia SOC

### Buscar Archivos Sospechosos

```bash
# Archivos modificados en ultima hora
find / -mmin -60 -type f 2>/dev/null

# Archivos con SUID (privilegios elevados)
find / -perm -u+s -type f 2>/dev/null

# Ejecutables en /tmp
find /tmp -type f -executable

# Archivos ocultos en home
find /home -name ".*" -type f

# Archivos grandes (posible exfiltracion)
find /home -size +100M -type f
```

### Buscar Evidencia

```bash
# Archivos de log recientes
find /var/log -mtime -1

# Archivos de configuracion modificados
find /etc -mtime -7 -type f

# Scripts en ubicaciones sospechosas
find /tmp /var/tmp /dev/shm -name "*.sh"
```

---

## Preguntas de Repaso

1. **Como listas todos los archivos incluyendo ocultos?**
2. **Como buscas archivos modificados en las ultimas 24 horas?**
3. **Cual es la diferencia entre find y locate?**
