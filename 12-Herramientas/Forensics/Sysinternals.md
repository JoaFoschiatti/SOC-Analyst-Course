---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 6
status: not-started
difficulty: beginner
tags:
  - herramienta
  - sysinternals
  - windows
  - forensics
---

# Sysinternals Suite

## Resumen

> [!abstract] En una frase
> Sysinternals es una suite de herramientas de Microsoft para analisis profundo de Windows, esenciales para troubleshooting, forense y respuesta a incidentes.

---

## Herramientas Clave

```
Para SOC/IR:
- Process Explorer: Task Manager avanzado
- Process Monitor: Monitorea todo en tiempo real
- Autoruns: Persistence mechanisms
- TCPView: Conexiones de red
- Sysmon: Event logging avanzado
- Strings: Extraer strings
- Handle: Ver handles abiertos
- PsExec: Ejecucion remota
```

---

## Process Explorer

### Que Hace

```
Task Manager con esteroides:
- Arbol de procesos
- DLLs cargadas
- Handles abiertos
- Performance metrics
- Verificacion VirusTotal
- Strings en memoria
```

### Uso Basico

```
1. Ejecutar procexp.exe (como Admin)
2. Ver arbol de procesos
3. Click en proceso para detalles
4. Tabs: Performance, Threads, TCP/IP, etc.
```

### Funciones Utiles

```
Find DLL:
Ctrl+F → Buscar DLL o handle

Verificar con VirusTotal:
Options → VirusTotal.com → Check VirusTotal.com
(Columna VT aparece con detecciones)

Ver Strings:
Click derecho → Properties → Strings tab

Ver conexiones:
View → Show Lower Pane → TCP/IP

Identificar proceso de ventana:
Dragging crosshair sobre ventana
```

---

## Process Monitor

### Que Hace

```
Monitorea en tiempo real:
- File system activity
- Registry activity
- Process activity
- Thread activity
- Network activity (basico)

Captura TODOS los eventos del sistema
```

### Filtros Esenciales

```
Process Name is malware.exe
Operation is CreateFile
Path contains AppData
Result is ACCESS DENIED
```

### Workflow Malware

```
1. Iniciar Procmon
2. Configurar filtros
3. Ejecutar malware
4. Detener captura
5. Analizar eventos

Filtro recomendado:
Process Name is malware.exe
Excluir procesos del sistema
```

### Guardar y Analizar

```
File → Save → PML format
File → Export → CSV (para scripts)
```

---

## Autoruns

### Que Hace

```
Muestra TODOS los puntos de persistencia:
- Registry Run keys
- Scheduled tasks
- Services
- Drivers
- Winlogon
- Explorer extensions
- Browser helpers
- Codecs
- Y muchos mas...
```

### Uso

```
1. Ejecutar autoruns.exe (como Admin)
2. Esperar scan completo
3. Revisar cada tab

Colores:
- Amarillo: Unsigned
- Rojo: VirusTotal detections
- Rosa: No existe el archivo

Hide Microsoft entries:
Options → Hide Microsoft Entries
(Ver solo third-party)
```

### Tabs Importantes

```
Logon: Startup programs
Explorer: Shell extensions
Scheduled Tasks: Tareas programadas
Services: Servicios Windows
Drivers: Kernel drivers
```

---

## TCPView

### Que Hace

```
Muestra conexiones de red en tiempo real:
- TCP connections
- UDP endpoints
- Listening ports
- Remote addresses
```

### Columnas

```
Process: Proceso responsable
PID: Process ID
Protocol: TCP/UDP
Local Address: IP:Puerto local
Remote Address: IP:Puerto remoto
State: Estado de conexion
```

### Uso en IR

```
Identificar:
- Conexiones C2
- Beaconing
- Exfiltracion
- Servicios escuchando

Click derecho:
- Kill connection
- Close process
- Copy
```

---

## Sysmon

### Que Hace

```
Logging avanzado de eventos:
- Process creation (Event 1)
- Network connections (Event 3)
- File creation time changes (Event 2)
- Driver loads (Event 6)
- Image loads (Event 7)
- CreateRemoteThread (Event 8)
- RawAccessRead (Event 9)
- Process access (Event 10)
- File create (Event 11)
- Registry events (12, 13, 14)
- DNS queries (Event 22)
```

### Instalacion

```cmd
sysmon -i sysmonconfig.xml
sysmon -c sysmonconfig.xml  # Update config
sysmon -u  # Uninstall
```

### Configuracion Recomendada

```
SwiftOnSecurity config:
github.com/SwiftOnSecurity/sysmon-config

Modular config:
github.com/olafhartong/sysmon-modular
```

### Ver Eventos

```
Event Viewer:
Applications and Services Logs → Microsoft → Windows → Sysmon
```

---

## Strings

### Que Hace

```
Extrae strings de archivos binarios:
- ASCII strings
- Unicode strings
```

### Uso

```cmd
strings malware.exe > strings.txt
strings -n 10 malware.exe  # Min 10 chars
```

---

## Handle

### Que Hace

```
Muestra handles abiertos por procesos:
- Files
- Registry keys
- Processes
- Threads
```

### Uso

```cmd
handle.exe
handle.exe -p malware.exe
handle.exe C:\path\to\file
```

---

## PsExec

### Que Hace

```
Ejecutar comandos remotamente:
- Sin instalar software
- Como otro usuario
- En system context
```

### Uso

```cmd
# Ejecutar cmd remoto
psexec \\target cmd

# Como SYSTEM
psexec -s cmd

# Copiar y ejecutar programa
psexec \\target -c program.exe

# Con credenciales
psexec \\target -u user -p pass cmd
```

### En IR

```
# Ejecutar herramientas remotamente
psexec \\target -c autoruns.exe -accepteula -a * -h

# Collect info
psexec \\target ipconfig /all > output.txt
```

---

## Descargar

```
Individualmente:
live.sysinternals.com/toolname.exe

Suite completa:
docs.microsoft.com/sysinternals
→ Download Sysinternals Suite

Direct:
\\live.sysinternals.com\tools\
```

---

## Preguntas de Repaso

1. **Que diferencia Process Explorer de Task Manager?**
2. **Que tab de Autoruns muestra scheduled tasks?**
3. **Que Event ID de Sysmon es process creation?**
