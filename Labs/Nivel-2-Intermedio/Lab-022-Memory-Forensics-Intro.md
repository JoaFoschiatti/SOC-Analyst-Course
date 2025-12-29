---
created: 2025-01-01
type: lab
level: 2
lab-number: 22
estimated-time: 75min
status: not-started
tags:
  - lab
  - memory
  - forensics
  - volatility
---

# Lab 022: Introduccion a Memory Forensics

## Objetivo

Aprender los fundamentos de analisis de memoria con Volatility.

---

## Prerequisitos

- Volatility 3 instalado
- Memory dump de ejemplo
- Python 3

---

## Parte 1: Preparacion

### Instalar Volatility 3

```bash
# Clonar repositorio
git clone https://github.com/volatilityfoundation/volatility3.git
cd volatility3

# Instalar dependencias
pip3 install -r requirements.txt

# Verificar
python3 vol.py --help
```

### Obtener Memory Dump

```
Fuentes de dumps de practica:
- DFIR.training
- CTF memory dumps
- Volatility samples

O crear propio (en VM):
# Windows
winpmem_mini.exe memory.raw

# Linux
sudo dd if=/dev/mem of=memory.raw
# O usar LiME
```

---

## Parte 2: Identificar Perfil

### Ejercicio 2.1: Informacion del dump

```bash
# Volatility 3 detecta automatico
python3 vol.py -f memory.raw windows.info

# Ver OS version
python3 vol.py -f memory.raw banners
```

### Salida esperada

```
Variable        Value
Kernel Base     0xf8000...
DTB             0x1ab000
Symbols         file://...
Is64Bit         True
IsPAE           False
layer_name      primary
memory_layer    WindowsIntel32e
KdVersionBlock  0xf8000...
Major/Minor     10.0
MachineType     34404
```

---

## Parte 3: Listar Procesos

### Ejercicio 3.1: Lista de procesos

```bash
# Procesos activos
python3 vol.py -f memory.raw windows.pslist

# Con mas detalle
python3 vol.py -f memory.raw windows.pstree

# Procesos ocultos (scan)
python3 vol.py -f memory.raw windows.psscan
```

### Salida ejemplo

```
PID     PPID    ImageFileName    Offset(V)    Threads Handles
4       0       System           0x...        120     1200
88      4       Registry         0x...        4       0
356     4       smss.exe         0x...        2       30
544     356     csrss.exe        0x...        10      400
600     356     wininit.exe      0x...        1       80
...
```

### Ejercicio 3.2: Buscar procesos sospechosos

```
Indicadores:
- Nombre similar a sistema (svchost vs svhost)
- PID/PPID inconsistentes
- Proceso oculto (en psscan pero no pslist)
- Path inusual
- Tiempo de inicio anomalo
```

### Tarea

1. Lista todos los procesos
2. Crea arbol de procesos
3. Identifica procesos sospechosos

---

## Parte 4: Analizar Conexiones de Red

### Ejercicio 4.1: Conexiones activas

```bash
# Conexiones TCP
python3 vol.py -f memory.raw windows.netstat

# Netscan (mas completo)
python3 vol.py -f memory.raw windows.netscan
```

### Salida ejemplo

```
Offset          Proto   LocalAddr       LocalPort   ForeignAddr     ForeignPort State   PID Owner
0x...           TCPv4   192.168.1.10    49235       1.2.3.4         443         ESTABLISHED 1234 chrome.exe
0x...           TCPv4   192.168.1.10    49240       5.6.7.8         80          ESTABLISHED 2468 malware.exe
0x...           UDPv4   0.0.0.0         137         *               *                   4    System
```

### Ejercicio 4.2: Correlacionar conexiones

```bash
# Conexiones de proceso especifico
python3 vol.py -f memory.raw windows.netscan | grep "malware.exe"

# Conexiones a IP especifica
python3 vol.py -f memory.raw windows.netscan | grep "1.2.3.4"
```

### Tarea

1. Lista todas las conexiones ESTABLISHED
2. Identifica conexiones a IPs externas
3. Correlaciona con procesos

---

## Parte 5: DLLs y Handles

### Ejercicio 5.1: DLLs de un proceso

```bash
# Listar DLLs
python3 vol.py -f memory.raw windows.dlllist --pid 1234

# Buscar DLLs sin path (injected)
python3 vol.py -f memory.raw windows.malfind --pid 1234
```

### Ejercicio 5.2: Handles abiertos

```bash
# Handles de un proceso
python3 vol.py -f memory.raw windows.handles --pid 1234

# Filtrar por tipo
python3 vol.py -f memory.raw windows.handles --pid 1234 | grep "File"
python3 vol.py -f memory.raw windows.handles --pid 1234 | grep "Key"
```

### Tarea

1. Lista DLLs de proceso sospechoso
2. Hay DLLs desde paths inusuales?
3. Que archivos tiene abiertos?

---

## Parte 6: Command Lines

### Ejercicio 6.1: Ver command lines

```bash
# Command lines de todos los procesos
python3 vol.py -f memory.raw windows.cmdline
```

### Salida ejemplo

```
PID     Process      Args
4       System
544     csrss.exe    %SystemRoot%\system32\csrss.exe ObjectDirectory=...
1234    powershell.exe   powershell.exe -enc SQBFAFgA...
2468    cmd.exe      cmd.exe /c whoami
```

### Ejercicio 6.2: Decodificar PowerShell

```python
# Decodificar Base64 de PowerShell
import base64
encoded = "SQBFAFgA..."
decoded = base64.b64decode(encoded).decode('utf-16-le')
print(decoded)
```

### Tarea

1. Extrae todos los command lines
2. Busca PowerShell encoded
3. Decodifica comandos Base64

---

## Parte 7: Detectar Inyeccion

### Ejercicio 7.1: Malfind

```bash
# Buscar inyeccion de codigo
python3 vol.py -f memory.raw windows.malfind

# Proceso especifico
python3 vol.py -f memory.raw windows.malfind --pid 1234
```

### Indicadores de inyeccion

```
- Regiones con permisos PAGE_EXECUTE_READWRITE
- Codigo ejecutable sin backing file
- Headers MZ/PE en regiones no mapeadas
```

### Ejercicio 7.2: Dumpar region sospechosa

```bash
# Dump de regiones sospechosas
python3 vol.py -f memory.raw windows.malfind --pid 1234 --dump

# Analizar dump
file dump.1234.0x1000.dmp
strings dump.1234.0x1000.dmp
```

### Tarea

1. Ejecuta malfind en todos los procesos
2. Identifica inyecciones
3. Extrae y analiza codigo inyectado

---

## Parte 8: Registro y Servicios

### Ejercicio 8.1: Registry

```bash
# Hives de registry
python3 vol.py -f memory.raw windows.registry.hivelist

# Printkey
python3 vol.py -f memory.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run"
```

### Ejercicio 8.2: Servicios

```bash
# Listar servicios
python3 vol.py -f memory.raw windows.svcscan

# Buscar servicios sospechosos
python3 vol.py -f memory.raw windows.svcscan | grep -E "(RUNNING|AUTO_START)"
```

### Tarea

1. Busca keys de Run
2. Hay entradas de persistence?
3. Lista servicios sospechosos

---

## Parte 9: Extraer Archivos

### Ejercicio 9.1: File scan

```bash
# Buscar archivos en memoria
python3 vol.py -f memory.raw windows.filescan

# Filtrar por extension
python3 vol.py -f memory.raw windows.filescan | grep -i ".exe"

# Dump de archivo
python3 vol.py -f memory.raw windows.dumpfiles --virtaddr 0x...
```

### Ejercicio 9.2: Extraer ejecutable de proceso

```bash
# Dumpar ejecutable
python3 vol.py -f memory.raw windows.pslist --dump --pid 1234

# Hash del dump
sha256sum pid.1234.exe
```

### Tarea

1. Busca archivos .exe en memoria
2. Extrae ejecutable sospechoso
3. Calcula hash y busca en VT

---

## Ejercicio Final: Investigacion Completa

### Scenario

Memory dump de host sospechoso de infeccion por malware.

```
Investigar:
1. Procesos sospechosos
2. Conexiones de red
3. Inyeccion de codigo
4. Persistence mechanisms
5. Command lines
6. Extraer malware
```

### Workflow

```bash
# 1. Info del sistema
python3 vol.py -f memory.raw windows.info

# 2. Procesos
python3 vol.py -f memory.raw windows.pstree > processes.txt

# 3. Conexiones
python3 vol.py -f memory.raw windows.netscan > network.txt

# 4. Command lines
python3 vol.py -f memory.raw windows.cmdline > cmdlines.txt

# 5. Inyecciones
python3 vol.py -f memory.raw windows.malfind > injections.txt

# 6. Persistence
python3 vol.py -f memory.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run"
```

### Reporte

```markdown
# Memory Forensics Report

## System Information
- OS: Windows 10 x64
- Capture Time: [timestamp]
- Memory Size: [size]

## Suspicious Processes
| PID | Name | PPID | Suspicious Indicators |
|-----|------|------|----------------------|
| 2468 | malware.exe | 1234 | Unusual path, C2 connection |

## Network Connections
| PID | Process | Remote IP | Port | Verdict |
|-----|---------|-----------|------|---------|
| 2468 | malware.exe | 1.2.3.4 | 443 | C2 Server |

## Code Injection
- Process: svchost.exe (PID 876)
- Region: 0x1000
- Indicators: PAGE_EXECUTE_READWRITE

## Persistence
- Registry: HKCU\...\Run\Malware = C:\Users\...\malware.exe

## IOCs Extracted
- Hash: abc123...
- C2: 1.2.3.4
- Domain: evil.com

## Timeline
[Reconstruccion de eventos]

## Conclusion
[Assessment y recomendaciones]
```

---

## Verificacion

Responde:
1. Diferencia entre pslist y psscan?
2. Que indica PAGE_EXECUTE_READWRITE?
3. Como extraes un ejecutable de memoria?
4. Donde buscas persistence en registry?

---

## Cheatsheet Volatility 3

```bash
# Basico
vol.py -f mem.raw windows.info
vol.py -f mem.raw windows.pslist
vol.py -f mem.raw windows.pstree

# Red
vol.py -f mem.raw windows.netscan
vol.py -f mem.raw windows.netstat

# Malware
vol.py -f mem.raw windows.malfind
vol.py -f mem.raw windows.cmdline
vol.py -f mem.raw windows.dlllist --pid X

# Files
vol.py -f mem.raw windows.filescan
vol.py -f mem.raw windows.dumpfiles --virtaddr 0x...

# Registry
vol.py -f mem.raw windows.registry.hivelist
vol.py -f mem.raw windows.registry.printkey --key "path"
```
