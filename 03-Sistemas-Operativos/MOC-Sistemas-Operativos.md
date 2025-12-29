---
type: moc
module: 03-Sistemas-Operativos
tags:
  - moc
  - linux
  - windows
  - fase-1
---

# Sistemas Operativos

> [!info] Descripcion
> Dominar Linux y Windows es esencial para un SOC Analyst. Necesitas navegar filesystems, ejecutar comandos, entender permisos, y saber donde encontrar logs y artefactos de seguridad.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Navegar el filesystem de Linux con confianza
- [ ] Ejecutar comandos esenciales en Linux
- [ ] Entender permisos y usuarios en Linux
- [ ] Usar CMD y PowerShell en Windows
- [ ] Navegar el Registry de Windows
- [ ] Identificar ubicaciones criticas de logs

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "03-Sistemas-Operativos"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Linux

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[03-Sistemas-Operativos/01-Linux/Introduccion-Linux\|Introduccion a Linux]] | Distribuciones, filosofia |
| 1.2 | [[03-Sistemas-Operativos/01-Linux/Filesystem-Linux\|Filesystem Linux]] | Estructura de directorios |
| 1.3 | [[03-Sistemas-Operativos/01-Linux/Comandos-Navegacion\|Comandos de Navegacion]] | cd, ls, pwd, find |
| 1.4 | [[03-Sistemas-Operativos/01-Linux/Comandos-Archivos\|Comandos de Archivos]] | cat, grep, head, tail |
| 1.5 | [[03-Sistemas-Operativos/01-Linux/Permisos-Linux\|Permisos en Linux]] | chmod, chown, rwx |
| 1.6 | [[03-Sistemas-Operativos/01-Linux/Usuarios-Grupos\|Usuarios y Grupos]] | Gestion de cuentas |
| 1.7 | [[03-Sistemas-Operativos/01-Linux/Procesos-Servicios\|Procesos y Servicios]] | ps, top, systemctl |
| 1.8 | [[03-Sistemas-Operativos/01-Linux/Logs-Linux\|Logs en Linux]] | syslog, auth.log, journalctl |

### 2. Windows

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[03-Sistemas-Operativos/02-Windows/Arquitectura-Windows\|Arquitectura Windows]] | Estructura del SO |
| 2.2 | [[03-Sistemas-Operativos/02-Windows/CMD-Esencial\|CMD Esencial]] | Comandos basicos CMD |
| 2.3 | [[03-Sistemas-Operativos/02-Windows/PowerShell-Basico\|PowerShell Basico]] | Introduccion a PowerShell |
| 2.4 | [[03-Sistemas-Operativos/02-Windows/PowerShell-Comandos\|PowerShell Comandos]] | Cmdlets utiles para SOC |
| 2.5 | [[03-Sistemas-Operativos/02-Windows/Registry-Windows\|Registry Windows]] | Estructura y claves importantes |
| 2.6 | [[03-Sistemas-Operativos/02-Windows/Event-Viewer\|Event Viewer]] | Navegando Event Logs |
| 2.7 | [[03-Sistemas-Operativos/02-Windows/Ubicaciones-Criticas\|Ubicaciones Criticas]] | Carpetas importantes para forense |

---

## Comandos Linux Esenciales

```bash
# Navegacion
pwd                    # Directorio actual
ls -la                 # Listar con detalles
cd /path              # Cambiar directorio
find / -name "file"   # Buscar archivo

# Archivos
cat file.txt          # Ver contenido
grep "pattern" file   # Buscar patron
head -n 20 file       # Primeras lineas
tail -f /var/log/auth.log  # Seguir log

# Permisos
chmod 755 file        # Cambiar permisos
chown user:group file # Cambiar propietario

# Procesos
ps aux                # Listar procesos
top                   # Monitor en tiempo real
kill -9 PID           # Terminar proceso
```

## Comandos Windows Esenciales

```powershell
# PowerShell
Get-Process                    # Listar procesos
Get-Service                    # Listar servicios
Get-EventLog -LogName Security # Ver logs seguridad
Get-ChildItem -Recurse         # Listar recursivo
Select-String -Pattern "error" # Grep de Windows

# CMD
ipconfig /all         # Configuracion de red
netstat -ano          # Conexiones de red
tasklist              # Listar procesos
systeminfo            # Info del sistema
```

---

## Ubicaciones Importantes

### Linux

| Path | Contenido |
|------|-----------|
| `/var/log/` | Logs del sistema |
| `/etc/passwd` | Usuarios del sistema |
| `/etc/shadow` | Hashes de contraseñas |
| `/home/` | Directorios de usuarios |
| `/tmp/` | Archivos temporales |

### Windows

| Path | Contenido |
|------|-----------|
| `C:\Windows\System32\config\` | Registry hives |
| `C:\Windows\System32\winevt\Logs\` | Event logs |
| `C:\Users\<user>\AppData\` | Datos de aplicaciones |
| `C:\Windows\Prefetch\` | Prefetch files |
| `C:\$MFT` | Master File Table |

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-1-Basico/Lab-006-Linux-Navegacion\|Lab 006]] | Navegacion en Linux |
| [[Labs/Nivel-1-Basico/Lab-007-Linux-Logs\|Lab 007]] | Analizar logs Linux |
| [[Labs/Nivel-1-Basico/Lab-008-PowerShell-Basico\|Lab 008]] | Comandos PowerShell |
| [[Labs/Nivel-1-Basico/Lab-009-Event-Viewer\|Lab 009]] | Explorar Event Viewer |

---

## Recursos

- [[Recursos/Cheatsheets/Linux-Commands\|Cheatsheet: Linux Commands]]
- [[Recursos/Cheatsheets/PowerShell-Commands\|Cheatsheet: PowerShell Commands]]
- [[Recursos/Cheatsheets/Windows-Artifacts\|Cheatsheet: Windows Artifacts]]

---

## Siguiente Modulo

Continua con: [[04-Seguridad-Fundamentos/MOC-Seguridad-Fundamentos|Seguridad Fundamentos]]
