---
created: 2025-01-01
type: lab
level: 1
lab-number: 4
estimated-time: 45min
status: not-started
tags:
  - lab
  - windows
  - event-viewer
  - logs
---

# Lab 004: Windows Event Viewer

## Objetivo

Aprender a navegar Event Viewer y encontrar eventos de seguridad criticos.

---

## Prerequisitos

- VM Windows 10/11
- Acceso administrativo

---

## Parte 1: Abrir Event Viewer

```
Metodo 1: Win+R → eventvwr.msc
Metodo 2: Click derecho Start → Event Viewer
Metodo 3: Search → "Event Viewer"
```

### Estructura

```
Event Viewer
├── Custom Views
├── Windows Logs
│   ├── Application
│   ├── Security
│   ├── Setup
│   ├── System
│   └── Forwarded Events
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            ├── PowerShell
            ├── Sysmon
            └── ...
```

---

## Parte 2: Explorar Security Log

### Ejercicio 2.1: Ver eventos de login

```
1. Windows Logs → Security
2. Buscar Event ID 4624 (Successful Logon)
3. Click en un evento
4. Ver detalles:
   - Subject (quien)
   - Logon Type (como)
   - Network Information (desde donde)
```

### Logon Types Comunes

```
2  - Interactive (local)
3  - Network (share/remote)
7  - Unlock
10 - RemoteInteractive (RDP)
11 - CachedInteractive
```

### Tarea

1. Encuentra tu ultimo login exitoso
2. Identifica el Logon Type
3. Anota la IP de origen (si Network/RDP)

---

## Parte 3: Filtrar Eventos

### Ejercicio 3.1: Crear filtro

```
1. Click derecho en Security → Filter Current Log
2. En Event IDs poner: 4624,4625
3. Click OK

Esto muestra solo logins exitosos y fallidos.
```

### Ejercicio 3.2: Buscar logins fallidos

```
1. Filtrar por Event ID: 4625
2. Revisar eventos
3. Notar:
   - Failure Reason
   - Account Name
   - Source IP
```

### Tarea

1. Cuenta cuantos logins fallidos hay en la ultima hora
2. Identifica si hay multiples desde misma IP

---

## Parte 4: PowerShell Logging

### Ejercicio 4.1: Habilitar logging (si no esta)

```powershell
# Como Admin en PowerShell:
# Verificar politica
Get-ExecutionPolicy

# Ejecutar comando para generar log
Get-Process
Get-Service
```

### Ejercicio 4.2: Ver logs PowerShell

```
Applications and Services Logs →
Microsoft → Windows → PowerShell → Operational

Event IDs:
4103 - Module logging
4104 - Script block logging
```

### Tarea

1. Ejecuta `whoami` en PowerShell
2. Busca el evento en los logs
3. Verifica que el comando quedo registrado

---

## Parte 5: Crear Vista Custom

### Ejercicio 5.1: Vista de seguridad

```
1. Custom Views → Click derecho → Create Custom View
2. Nombre: "Security Events"
3. Log: Security
4. Event IDs: 4624,4625,4648,4672,4720,4726
5. OK
```

### Event IDs Importantes

```
4624 - Logon exitoso
4625 - Logon fallido
4648 - Logon con credenciales explicitas
4672 - Privilegios especiales asignados
4720 - Usuario creado
4726 - Usuario eliminado
4732 - Usuario agregado a grupo
```

---

## Parte 6: Exportar Eventos

### Ejercicio 6.1: Guardar log

```
1. Click derecho en log → Save All Events As
2. Formato: EVTX (nativo) o CSV
3. Guardar

Para analisis externo:
- CSV para Excel/SIEM
- EVTX para forense
```

---

## Parte 7: Linea de Comandos

### Ejercicio 7.1: wevtutil

```cmd
# Listar logs
wevtutil el

# Ver ultimos 10 eventos de Security
wevtutil qe Security /c:10 /f:text

# Exportar log
wevtutil epl Security C:\temp\security.evtx
```

### Ejercicio 7.2: PowerShell

```powershell
# Ultimos 20 eventos de Security
Get-WinEvent -LogName Security -MaxEvents 20

# Filtrar por ID
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4624} -MaxEvents 10

# Ver detalles
Get-WinEvent -FilterHashtable @{LogName='Security';ID=4625} -MaxEvents 5 |
  Format-List TimeCreated, Message
```

### Tarea

1. Usa PowerShell para encontrar los ultimos 10 logins exitosos
2. Exporta el resultado a un archivo

---

## Verificacion

Responde:
1. Que Event ID indica login fallido?
2. Que significa Logon Type 10?
3. Donde encuentras logs de PowerShell?
4. Como exportas eventos para analisis?

---

## Event IDs de Referencia

```
Autenticacion:
4624 - Logon Success
4625 - Logon Failure
4634 - Logoff
4648 - Explicit Credentials

Cuentas:
4720 - Account Created
4722 - Account Enabled
4726 - Account Deleted
4732 - Member Added to Group
4756 - Member Added to Universal Group

Privilegios:
4672 - Special Privileges Assigned
4673 - Privileged Service Called

Procesos:
4688 - Process Created
4689 - Process Terminated
```
