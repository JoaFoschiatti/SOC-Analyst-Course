---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 7
status: not-started
difficulty: advanced
tags:
  - herramienta
  - volatility
  - memory
  - forensics
---

# Volatility

## Resumen

> [!abstract] En una frase
> Volatility es el framework de analisis de memoria mas usado, permitiendo extraer procesos, conexiones, malware y evidencia de memory dumps.

---

## Que es Memory Forensics

```
Analisis de RAM capturada:
- Procesos corriendo
- Conexiones de red
- Codigo inyectado
- Credenciales en memoria
- Comandos ejecutados
- Malware en memoria (fileless)

Volatil = Se pierde al apagar
Por eso: Capturar antes de shutdown
```

---

## Versiones

```
Volatility 2 (Legacy):
- Python 2
- Ampliamente documentado
- Muchos plugins

Volatility 3 (Actual):
- Python 3
- Mas rapido
- Syntax diferente
- Menos plugins (creciendo)

Esta leccion: Volatility 3
```

---

## Instalacion

```bash
# Clonar
git clone https://github.com/volatilityfoundation/volatility3.git

# Instalar
cd volatility3
pip3 install -r requirements.txt

# Ejecutar
python3 vol.py -h

# O instalar globalmente
pip3 install volatility3
vol -h
```

---

## Comandos Basicos

### Identificar Imagen

```bash
# Info del dump
vol -f memory.dmp windows.info

Output:
- OS Version
- Architecture
- DTB (Directory Table Base)
```

### Procesos

```bash
# Lista de procesos
vol -f memory.dmp windows.pslist

# Arbol de procesos
vol -f memory.dmp windows.pstree

# Procesos ocultos
vol -f memory.dmp windows.psscan
```

### Conexiones de Red

```bash
# Conexiones activas
vol -f memory.dmp windows.netstat

# Sockets
vol -f memory.dmp windows.netscan
```

### DLLs

```bash
# DLLs por proceso
vol -f memory.dmp windows.dlllist --pid 1234

# Todas las DLLs
vol -f memory.dmp windows.dlllist
```

---

## Plugins Importantes

### Deteccion de Malware

```bash
# Codigo inyectado
vol -f memory.dmp windows.malfind

# Hooks
vol -f memory.dmp windows.ssdt

# Drivers
vol -f memory.dmp windows.driverscan
```

### Comandos Ejecutados

```bash
# Command line de procesos
vol -f memory.dmp windows.cmdline

# Consoles (cmd history)
vol -f memory.dmp windows.consoles
```

### Registro

```bash
# Hives de registry
vol -f memory.dmp windows.registry.hivelist

# Print key
vol -f memory.dmp windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run"
```

### Archivos

```bash
# Files handles
vol -f memory.dmp windows.handles --pid 1234

# Filescan
vol -f memory.dmp windows.filescan

# Dump file
vol -f memory.dmp windows.dumpfiles --physaddr 0x12345678
```

---

## Workflow de Analisis

```
1. INFO
   vol -f dump.dmp windows.info

2. PROCESOS
   vol -f dump.dmp windows.pstree
   Buscar procesos sospechosos

3. RED
   vol -f dump.dmp windows.netstat
   Identificar conexiones C2

4. MALWARE
   vol -f dump.dmp windows.malfind
   Detectar inyeccion

5. COMMANDLINE
   vol -f dump.dmp windows.cmdline
   Ver que comandos ejecutaron

6. DUMP
   Extraer procesos/archivos sospechosos
```

---

## Detectar Malware

### malfind

```bash
vol -f memory.dmp windows.malfind

Detecta:
- Regiones de memoria con PAGE_EXECUTE_READWRITE
- Codigo inyectado
- Shellcode

Output sospechoso:
- MZ header en memoria de proceso
- Codigo ejecutable donde no deberia
```

### Procesos Sospechosos

```
Buscar:
- Proceso con nombre de sistema pero path incorrecto
- svchost.exe sin parent services.exe
- Procesos con nombres similares (scvhost, svch0st)
- Procesos sin parent visible
```

### Conexiones Sospechosas

```
Buscar en netstat:
- Puertos no estandar
- IPs externas de procesos de sistema
- Conexiones ESTABLISHED sospechosas
```

---

## Extraer Evidencia

### Dump de Proceso

```bash
# Dump proceso completo
vol -f memory.dmp windows.pslist --dump --pid 1234

# Output: pid.1234.dmp
```

### Dump de DLL/EXE

```bash
# Dump DLL especifica
vol -f memory.dmp windows.dlllist --dump --pid 1234
```

### Dump de Archivo

```bash
# Encontrar archivo
vol -f memory.dmp windows.filescan | grep "malware"

# Dump por offset
vol -f memory.dmp windows.dumpfiles --physaddr 0x12345678
```

---

## Capturar Memoria

### Windows

```
DumpIt:
- Ejecutar DumpIt.exe
- Crea dump en mismo directorio
- Rapido y simple

WinPmem:
- winpmem.exe output.raw

FTK Imager:
- GUI
- Mas features
```

### Linux

```bash
# LiME (Linux Memory Extractor)
insmod lime.ko "path=/tmp/mem.lime format=lime"

# /proc/mem (si accesible)
dd if=/dev/mem of=mem.raw
```

---

## Ejemplo Completo

```bash
# 1. Info basica
vol -f suspect.dmp windows.info

# 2. Procesos
vol -f suspect.dmp windows.pstree > processes.txt

# 3. Buscar sospechosos
cat processes.txt | grep -E "cmd|powershell|wscript"

# 4. Ver command line del sospechoso
vol -f suspect.dmp windows.cmdline --pid 1234

# 5. Conexiones
vol -f suspect.dmp windows.netstat | grep ESTABLISHED

# 6. Detectar inyeccion
vol -f suspect.dmp windows.malfind

# 7. Dump proceso malicioso
vol -f suspect.dmp windows.pslist --dump --pid 1234

# 8. Analizar dump extraido con strings/AV
strings pid.1234.dmp | grep -i "http"
```

---

## Preguntas de Repaso

1. **Por que es importante capturar memoria antes de shutdown?**
2. **Que detecta el plugin malfind?**
3. **Como extraes un proceso de un memory dump?**
