---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 9
status: not-started
difficulty: beginner
tags:
  - concepto
  - windows
  - arquitectura
---

# Arquitectura de Windows

## Resumen

> [!abstract] En una frase
> Windows tiene una arquitectura en capas con kernel mode y user mode, donde el Registry centraliza la configuracion y los servicios corren como procesos del sistema.

---

## Capas de Windows

```
┌─────────────────────────────────────────────────────────┐
│                     APLICACIONES                         │
│            (Notepad, Chrome, Word, etc.)                │
├─────────────────────────────────────────────────────────┤
│                    SUBSISTEMAS                           │
│              (Win32, .NET, WSL, etc.)                   │
├─────────────────────────────────────────────────────────┤  USER MODE
│              SERVICIOS DE WINDOWS                        │  ─────────
│         (Windows Update, Defender, etc.)                │
├─────────────────────────────────────────────────────────┤
│                    NTDLL.DLL                             │
│            (Interfaz User → Kernel)                     │
╞═════════════════════════════════════════════════════════╡
│                 EXECUTIVE SERVICES                       │  KERNEL MODE
│     (I/O, Security, Memory, Process Manager)            │  ───────────
├─────────────────────────────────────────────────────────┤
│                      KERNEL                              │
│              (ntoskrnl.exe - Nucleo)                    │
├─────────────────────────────────────────────────────────┤
│            HAL (Hardware Abstraction Layer)              │
├─────────────────────────────────────────────────────────┤
│                     HARDWARE                             │
└─────────────────────────────────────────────────────────┘
```

---

## Componentes Clave

### Procesos del Sistema

| Proceso | Funcion | Sospechoso si... |
|---------|---------|------------------|
| System | Kernel | Mas de 1 instancia |
| smss.exe | Session Manager | No es hijo de System |
| csrss.exe | Client Server Runtime | Ubicacion incorrecta |
| wininit.exe | Windows Init | Multiple instancias |
| services.exe | Service Control Manager | No en System32 |
| lsass.exe | Local Security Authority | Multiples instancias |
| svchost.exe | Service Host | Sin parametro -k |
| explorer.exe | Shell de usuario | Corre como SYSTEM |

### Rutas Legitimas

```
C:\Windows\System32\         # Procesos del sistema
C:\Windows\SysWOW64\         # 32-bit en 64-bit
C:\Program Files\            # Aplicaciones 64-bit
C:\Program Files (x86)\      # Aplicaciones 32-bit
C:\Users\<usuario>\          # Datos de usuario
```

---

## Sistema de Archivos

### NTFS - New Technology File System

Caracteristicas importantes para SOC:
- **Permisos ACL** - Control granular de acceso
- **Alternate Data Streams (ADS)** - Datos ocultos en archivos
- **$MFT** - Master File Table (forense)
- **Timestamps MACE** - Modified, Accessed, Created, Entry

### Directorios Importantes

```
C:\Windows\                  # Sistema operativo
C:\Windows\System32\         # Binarios del sistema
C:\Windows\Temp\             # Archivos temporales
C:\Users\                    # Perfiles de usuario
C:\ProgramData\              # Datos de aplicaciones
C:\Windows\Prefetch\         # Cache de ejecucion
```

---

## Registry (Registro)

Base de datos jerarquica de configuracion:

```
HKEY_LOCAL_MACHINE (HKLM)    # Config del sistema
├── SOFTWARE                  # Programas instalados
├── SYSTEM                    # Config de hardware/servicios
├── SAM                       # Cuentas de usuario
└── SECURITY                  # Politicas de seguridad

HKEY_CURRENT_USER (HKCU)     # Config del usuario actual
├── SOFTWARE                  # Preferencias de apps
└── Environment              # Variables de entorno

HKEY_USERS (HKU)             # Todos los usuarios
HKEY_CLASSES_ROOT (HKCR)     # Asociaciones de archivo
HKEY_CURRENT_CONFIG (HKCC)   # Config de hardware actual
```

---

## Servicios de Windows

### Ver Servicios

```cmd
# Lista de servicios
services.msc

# Desde CMD
sc query
sc query state= all

# PowerShell
Get-Service
Get-Service | Where-Object {$_.Status -eq "Running"}
```

### Estados de Servicios

| Estado | Significado |
|--------|-------------|
| Running | En ejecucion |
| Stopped | Detenido |
| Paused | Pausado |
| Start Pending | Iniciando |

---

## Cuentas de Usuario

### Tipos de Cuentas

| Cuenta | SID | Uso |
|--------|-----|-----|
| SYSTEM | S-1-5-18 | Servicios del sistema |
| Administrator | S-1-5-21-...-500 | Admin local |
| Guest | S-1-5-21-...-501 | Invitado |
| Users | S-1-5-32-545 | Grupo usuarios normales |

### Grupos Importantes

- **Administrators** - Control total
- **Users** - Usuarios estandar
- **Remote Desktop Users** - Acceso RDP
- **Backup Operators** - Backup de archivos
- **Event Log Readers** - Leer logs

---

## Relevancia SOC

### Procesos Sospechosos

```powershell
# Procesos corriendo desde ubicaciones inusuales
Get-Process | Where-Object {$_.Path -notlike "C:\Windows\*" -and $_.Path -notlike "C:\Program Files*"}

# Multiples instancias de procesos unicos
Get-Process | Group-Object ProcessName | Where-Object {$_.Count -gt 1}
```

### Indicadores de Compromiso

```
✓ Procesos del sistema fuera de System32
✓ svchost.exe sin parametro -k
✓ Multiples lsass.exe
✓ explorer.exe corriendo como SYSTEM
✓ Nombres con typos (svch0st.exe, lsas.exe)
✓ Procesos con PID muy alto sin justificacion
```

### Herramientas de Investigacion

- **Task Manager** - Vista basica de procesos
- **Process Explorer** - Vista detallada (Sysinternals)
- **Process Monitor** - Actividad en tiempo real
- **Autoruns** - Programas de inicio

---

## Preguntas de Repaso

1. **Que proceso maneja la autenticacion de usuarios?**
2. **Donde deberia estar ubicado csrss.exe?**
3. **Que es svchost.exe y por que hay multiples instancias?**

