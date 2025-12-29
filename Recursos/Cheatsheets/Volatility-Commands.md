---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - volatility
  - memory
  - forensics
---

# Volatility Commands Cheatsheet

## Volatility 3

### Informacion del Sistema

```bash
# Info del dump
vol.py -f memory.raw windows.info

# Banners
vol.py -f memory.raw banners
```

### Procesos

```bash
# Lista de procesos
vol.py -f memory.raw windows.pslist

# Arbol de procesos
vol.py -f memory.raw windows.pstree

# Scan de procesos (incluye ocultos)
vol.py -f memory.raw windows.psscan

# Command lines
vol.py -f memory.raw windows.cmdline

# Procesos especifico
vol.py -f memory.raw windows.pslist --pid 1234
```

### DLLs y Modulos

```bash
# DLLs cargadas
vol.py -f memory.raw windows.dlllist

# DLLs de proceso especifico
vol.py -f memory.raw windows.dlllist --pid 1234

# Modulos del kernel
vol.py -f memory.raw windows.modules
```

### Red

```bash
# Conexiones de red
vol.py -f memory.raw windows.netscan

# Netstat style
vol.py -f memory.raw windows.netstat
```

### Malware Detection

```bash
# Buscar inyeccion de codigo
vol.py -f memory.raw windows.malfind

# Proceso especifico
vol.py -f memory.raw windows.malfind --pid 1234

# Dump de regiones sospechosas
vol.py -f memory.raw windows.malfind --dump
```

### Handles

```bash
# Handles de proceso
vol.py -f memory.raw windows.handles

# Filtrar por PID
vol.py -f memory.raw windows.handles --pid 1234
```

### Registry

```bash
# Lista de hives
vol.py -f memory.raw windows.registry.hivelist

# Imprimir key
vol.py -f memory.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run"
```

### Servicios

```bash
# Lista de servicios
vol.py -f memory.raw windows.svcscan
```

### Archivos

```bash
# Escanear archivos en memoria
vol.py -f memory.raw windows.filescan

# Dump de archivo
vol.py -f memory.raw windows.dumpfiles --virtaddr 0x...

# Dump de proceso (ejecutable)
vol.py -f memory.raw windows.pslist --dump --pid 1234
```

### Usuarios

```bash
# Hashes de passwords
vol.py -f memory.raw windows.hashdump

# LSA secrets
vol.py -f memory.raw windows.lsadump
```

## Volatility 2 (Legacy)

### Basicos

```bash
# Identificar perfil
vol.py -f memory.raw imageinfo

# Con perfil
vol.py -f memory.raw --profile=Win10x64 [plugin]
```

### Plugins comunes

```bash
# Procesos
vol.py -f memory.raw --profile=Win10x64 pslist
vol.py -f memory.raw --profile=Win10x64 pstree
vol.py -f memory.raw --profile=Win10x64 psscan

# Red
vol.py -f memory.raw --profile=Win10x64 netscan
vol.py -f memory.raw --profile=Win10x64 connections

# Malware
vol.py -f memory.raw --profile=Win10x64 malfind
vol.py -f memory.raw --profile=Win10x64 malsysproc

# DLLs
vol.py -f memory.raw --profile=Win10x64 dlllist -p 1234

# Dump
vol.py -f memory.raw --profile=Win10x64 procdump -p 1234 -D /output/
vol.py -f memory.raw --profile=Win10x64 memdump -p 1234 -D /output/
```

## Workflow de Investigacion

```bash
# 1. Identificar OS
vol.py -f memory.raw windows.info

# 2. Lista de procesos
vol.py -f memory.raw windows.pstree > processes.txt

# 3. Conexiones de red
vol.py -f memory.raw windows.netscan > network.txt

# 4. Command lines
vol.py -f memory.raw windows.cmdline > cmdlines.txt

# 5. Buscar inyeccion
vol.py -f memory.raw windows.malfind > injections.txt

# 6. Dump de sospechosos
vol.py -f memory.raw windows.pslist --dump --pid [PID]
```

## Indicadores a Buscar

```
PROCESOS:
- Nombres mal escritos (scvhost vs svchost)
- Procesos en paths incorrectos
- Procesos ocultos (psscan pero no pslist)
- Parent-child anomalo

RED:
- Conexiones a IPs externas
- Puertos no estandar
- Conexiones desde procesos inusuales

INYECCION:
- PAGE_EXECUTE_READWRITE
- MZ headers en regiones no mapeadas
- Codigo sin backing file

PERSISTENCE:
- Run keys con paths sospechosos
- Servicios nuevos/sospechosos
```

## Filtros Utiles

```bash
# Filtrar por PID
--pid 1234

# Dump output
--dump

# Output a archivo
> output.txt

# Grep en output
vol.py -f memory.raw windows.netscan | grep ESTABLISHED
```

## Perfiles Windows

```
Win10x64_xxxxx - Windows 10 64-bit
Win7SP1x64     - Windows 7 SP1 64-bit
Win2016x64     - Server 2016
Win2019x64     - Server 2019
```

## Linux Memory

```bash
# Linux plugins
vol.py -f memory.raw linux.bash
vol.py -f memory.raw linux.pslist
vol.py -f memory.raw linux.psaux
vol.py -f memory.raw linux.lsof
vol.py -f memory.raw linux.malfind
vol.py -f memory.raw linux.netstat
```
