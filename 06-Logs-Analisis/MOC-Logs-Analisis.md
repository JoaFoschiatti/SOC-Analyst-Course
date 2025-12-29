---
type: moc
module: 06-Logs-Analisis
tags:
  - moc
  - logs
  - analisis
  - fase-2
---

# Logs y Analisis

> [!info] Descripcion
> Los logs son la fuente principal de informacion para un SOC Analyst. Este modulo te enseña donde encontrar logs, como leerlos y como correlacionar eventos de diferentes fuentes.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Identificar los logs principales de Linux
- [ ] Analizar Windows Event Logs
- [ ] Conocer Event IDs criticos para seguridad
- [ ] Parsear logs con expresiones regulares
- [ ] Correlacionar eventos de multiples fuentes

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "06-Logs-Analisis"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Linux Logs

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[06-Logs-Analisis/01-Linux-Logs/Syslog\|Syslog]] | Sistema de logging Linux |
| 1.2 | [[06-Logs-Analisis/01-Linux-Logs/Auth-Log\|Auth.log]] | Logs de autenticacion |
| 1.3 | [[06-Logs-Analisis/01-Linux-Logs/Otros-Logs-Linux\|Otros Logs Linux]] | kern.log, dpkg.log, etc. |
| 1.4 | [[06-Logs-Analisis/01-Linux-Logs/Journalctl\|Journalctl]] | Logs con systemd |

### 2. Windows Logs

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[06-Logs-Analisis/02-Windows-Logs/Event-Logs-Estructura\|Estructura Event Logs]] | Canales y categorias |
| 2.2 | [[06-Logs-Analisis/02-Windows-Logs/Security-Log\|Security Log]] | Eventos de seguridad |
| 2.3 | [[06-Logs-Analisis/02-Windows-Logs/Event-IDs-Criticos\|Event IDs Criticos]] | Los mas importantes para SOC |
| 2.4 | [[06-Logs-Analisis/02-Windows-Logs/PowerShell-Logging\|PowerShell Logging]] | Script block logging |
| 2.5 | [[06-Logs-Analisis/02-Windows-Logs/Sysmon\|Sysmon]] | Logging avanzado |

### 3. Network Logs

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[06-Logs-Analisis/03-Network-Logs/Firewall-Logs\|Firewall Logs]] | pfSense, iptables |
| 3.2 | [[06-Logs-Analisis/03-Network-Logs/Web-Server-Logs\|Web Server Logs]] | Apache, Nginx, IIS |
| 3.3 | [[06-Logs-Analisis/03-Network-Logs/Proxy-Logs\|Proxy Logs]] | Squid, Bluecoat |

### 4. Correlacion

| # | Leccion | Descripcion |
|---|---------|-------------|
| 4.1 | [[06-Logs-Analisis/04-Correlacion/Regex-Para-Logs\|Regex para Logs]] | Expresiones regulares |
| 4.2 | [[06-Logs-Analisis/04-Correlacion/Correlacion-Eventos\|Correlacion de Eventos]] | Unir fuentes |
| 4.3 | [[06-Logs-Analisis/04-Correlacion/Timeline-Analysis\|Timeline Analysis]] | Crear lineas de tiempo |

---

## Event IDs Criticos Windows

### Autenticacion

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| 4624 | Login exitoso | Alta |
| 4625 | Login fallido | Alta |
| 4634 | Logoff | Media |
| 4648 | Login con credenciales explicitas | Alta |
| 4672 | Privilegios especiales asignados | Alta |

### Cuentas

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| 4720 | Cuenta creada | Alta |
| 4722 | Cuenta habilitada | Media |
| 4724 | Intento reset password | Alta |
| 4728 | Miembro añadido a grupo | Alta |
| 4732 | Miembro añadido a grupo local | Alta |

### Procesos

| Event ID | Descripcion | Importancia |
|----------|-------------|-------------|
| 4688 | Nuevo proceso creado | Alta |
| 4689 | Proceso terminado | Media |
| 1 (Sysmon) | Process Create | Critica |

---

## Linux Logs Importantes

| Log | Ubicacion | Contenido |
|-----|-----------|-----------|
| Syslog | `/var/log/syslog` | Mensajes generales |
| Auth | `/var/log/auth.log` | Autenticacion |
| Kernel | `/var/log/kern.log` | Mensajes del kernel |
| Apache | `/var/log/apache2/access.log` | Accesos web |

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-1-Basico/Lab-013-Analizar-Auth-Log\|Lab 013]] | Analizar auth.log |
| [[Labs/Nivel-1-Basico/Lab-014-Windows-Event-IDs\|Lab 014]] | Buscar Event IDs |
| [[Labs/Nivel-2-Intermedio/Lab-022-Correlacion-Logs\|Lab 022]] | Correlacionar eventos |

---

## Recursos

- [[Recursos/Cheatsheets/Windows-Event-IDs\|Cheatsheet: Windows Event IDs]]
- [[Recursos/Cheatsheets/Linux-Logs-Locations\|Cheatsheet: Ubicacion Logs Linux]]
- [[Recursos/Cheatsheets/Regex-Cheatsheet\|Cheatsheet: Regex]]

---

## Siguiente Modulo

Continua con: [[07-SOC-Operaciones/MOC-SOC-Operaciones|SOC Operaciones]]
