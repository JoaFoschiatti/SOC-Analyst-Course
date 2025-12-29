---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 5
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - triage
  - alertas
  - proceso
---

# Triage de Alertas

## Resumen

> [!abstract] En una frase
> El triage es el proceso de clasificar rapidamente las alertas de seguridad para determinar su severidad, validez y urgencia, permitiendo priorizar los recursos del SOC en las amenazas reales.

---

## Que es Triage

```
Triage = Clasificacion rapida

Objetivo:
- Determinar si la alerta es real o falso positivo
- Asignar prioridad correcta
- Decidir si escalar o cerrar
- Minimizar tiempo de respuesta

No es:
- Investigacion profunda
- Respuesta a incidentes
- Root cause analysis
```

---

## Por Que es Critico

```
Sin triage efectivo:
✗ Alertas criticas ignoradas
✗ Tiempo perdido en FPs
✗ Analistas abrumados
✗ Atacantes pasan desapercibidos

Con buen triage:
✓ Prioridades claras
✓ Respuesta rapida a lo importante
✓ Menos fatigue de analistas
✓ Mejor uso de recursos
```

---

## Proceso de Triage

### Vision General

```
    ALERTA NUEVA
         │
         ▼
┌─────────────────┐
│  1. LEER       │ → Entender la alerta (2 min)
└────────┬────────┘
         ▼
┌─────────────────┐
│  2. CONTEXTO   │ → Informacion adicional (3 min)
└────────┬────────┘
         ▼
┌─────────────────┐
│  3. VERIFICAR  │ → Validar actividad (5 min)
└────────┬────────┘
         ▼
┌─────────────────┐
│  4. CLASIFICAR │ → FP/TP/Incierto
└────────┬────────┘
         ▼
┌─────────────────┐
│  5. ACTUAR     │ → Cerrar/Investigar/Escalar
└─────────────────┘

Tiempo total: 10-15 min por alerta
```

---

## Paso 1: Leer la Alerta

### Que Observar

```
Campos criticos:
□ Tipo de alerta (nombre/categoria)
□ Severidad asignada
□ Timestamp
□ Sistema/IP afectado
□ Usuario involucrado
□ Descripcion/detalle

Preguntas iniciales:
- Que tipo de ataque indica?
- Es un sistema critico?
- Es un usuario VIP/admin?
- Cuando ocurrio?
```

### Ejemplo

```
ALERT: Suspicious PowerShell Execution
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Severity: High
Time: 2025-01-15 10:30:45 UTC
Host: WKS-FINANCE-01
User: CORP\asmith
Source: Sysmon Event 1

Details:
Process: powershell.exe
CommandLine: powershell -enc JABjAGwA...
Parent: WINWORD.EXE

PRIMERA IMPRESION:
- PowerShell encoded desde Word = red flag
- Usuario de finanzas
- Posible macro maliciosa
```

---

## Paso 2: Contexto

### Informacion a Buscar

```
Sobre el Usuario:
□ Es empleado activo?
□ Departamento/rol?
□ Historial de alertas previas?
□ Horario normal de trabajo?

Sobre el Sistema:
□ Que tipo de sistema es?
□ Es critico para el negocio?
□ Tiene software sensible?
□ Alertas previas en este host?

Sobre la Red:
□ Ubicacion (interno/externo)?
□ Segmento de red?
□ Acceso a sistemas criticos?
```

### Donde Buscar Contexto

```
SIEM:
- Historial del usuario (ultimos 30 dias)
- Historial del host
- Alertas correlacionadas

Asset Inventory:
- Detalles del sistema
- Owner del sistema
- Criticidad

Directory/HR:
- Validar usuario activo
- Departamento
- Manager
```

---

## Paso 3: Verificar

### Preguntas de Validacion

```
Es actividad legitima?
□ Software autorizado haciendo esto?
□ Usuario tiene razon para esta accion?
□ Horario normal para este usuario?
□ Ubicacion normal?

Hay IOCs conocidos?
□ Hashes maliciosos?
□ IPs/dominios en blocklist?
□ Patrones de ataque conocidos?

Hay comportamiento anomalo?
□ Primera vez que ocurre?
□ Diferente a baseline?
□ Multiples indicadores juntos?
```

### Verificacion Rapida

```bash
# Verificar hash en VirusTotal
# (usar API o web)

# Verificar IP reputation
# AbuseIPDB, VirusTotal, GreyNoise

# Buscar actividad relacionada en SIEM
index=sysmon host="WKS-FINANCE-01"
| where _time > relative_time(now(), "-1h")
| table _time, EventCode, Image, CommandLine

# Verificar si usuario tiene otras alertas
index=alerts user="asmith" earliest=-7d
| stats count by alert_name
```

---

## Paso 4: Clasificar

### Categorias

```
TRUE POSITIVE (TP):
- La alerta detecta actividad maliciosa real
- Requiere respuesta

FALSE POSITIVE (FP):
- La alerta es incorrecta
- Actividad legitima mal clasificada
- Cerrar y documentar

BENIGN TRUE POSITIVE (BTP):
- Alerta correcta, pero actividad autorizada
- Ej: Pentest programado, IT usando tool

SUSPICIOUS / REQUIRES INVESTIGATION:
- No concluyente
- Necesita analisis mas profundo
```

### Decision Matrix

```
                    Alta Confianza    Baja Confianza
                    ─────────────────────────────────
Parece Malicioso │  TP → Escalar   │ Investigar mas │
                 │                  │                │
Parece Legitimo  │  FP → Cerrar    │ Verificar con  │
                 │                  │ usuario/IT     │
                 ─────────────────────────────────────
```

---

## Paso 5: Actuar

### Si es Falso Positivo

```
1. Documentar razon del FP
2. Cerrar ticket/alerta
3. Considerar tuning de regla si es frecuente
4. Agregar a whitelist si aplica

Ejemplo:
"Cerrado como FP - Script de backup autorizado
ejecutando PowerShell encoded. Agregado a
exclusion list ticket #1234"
```

### Si es True Positive

```
Severidad BAJA:
- Investigar tu mismo
- Seguir playbook
- Documentar y cerrar

Severidad MEDIA:
- Investigar con urgencia
- Considerar escalar si complejo
- Iniciar respuesta basica

Severidad ALTA/CRITICA:
- Escalar inmediatamente
- Notificar SOC Lead/Manager
- Iniciar containment si obvio
```

### Si Requiere Investigacion

```
1. Asignar para investigacion profunda
2. Documentar hallazgos iniciales
3. Marcar prioridad correcta
4. Continuar con siguiente alerta

"Requiere investigacion - PowerShell sospechoso
desde Word. Posible malware. Verificar si usuario
abrio attachment reciente. Asignado para Tier 2"
```

---

## Prioridad de Alertas

### Factores de Prioridad

```
AUMENTA prioridad:
+ Sistema critico (DC, servidor de pagos)
+ Usuario privilegiado (admin, ejecutivo)
+ IOC confirmado (hash conocido malicioso)
+ Multiples indicadores juntos
+ Horario anomalo
+ Actividad de exfiltracion

REDUCE prioridad:
- Sistema de prueba/desarrollo
- Actividad en horario normal
- Usuario con historial de FPs similares
- Un solo indicador debil
```

### Niveles de Severidad

```
CRITICAL (P1):
- Responder en < 15 min
- Sistemas core comprometidos
- Exfiltracion activa
- Ransomware ejecutando

HIGH (P2):
- Responder en < 1 hora
- Malware detectado
- Compromiso confirmado
- Movimiento lateral

MEDIUM (P3):
- Responder en < 4 horas
- Actividad sospechosa
- Requiere investigacion
- Posible reconocimiento

LOW (P4):
- Responder en < 24 horas
- Anomalias menores
- Policy violations
- Info-level alerts
```

---

## Tipos de Alertas Comunes

### Network Based

```
- IDS/IPS alerts
- Firewall blocks
- C2 traffic detected
- DNS anomalies
- Port scanning

Verificar:
- Source/destination
- Frequency
- Known bad indicators
```

### Endpoint Based

```
- Malware detection
- Suspicious process
- Privilege escalation
- Persistence mechanisms
- File modifications

Verificar:
- Process tree
- File hashes
- User context
```

### Authentication

```
- Brute force
- Impossible travel
- Unusual login times
- Failed MFA
- Password spray

Verificar:
- Source IP/location
- Success after failures
- User is active employee
```

---

## Errores Comunes

```
❌ NO HAGAS:
- Cerrar sin documentar
- Asumir FP sin verificar
- Ignorar por alta carga
- Escalar todo sin triaje
- Pasar mucho tiempo en una alerta

✓ SI HAZ:
- Documentar cada decision
- Verificar antes de cerrar
- Priorizar correctamente
- Pedir ayuda si dudas
- Mantener ritmo constante
```

---

## Metricas de Triage

```
Importantes para medir:
- Tiempo promedio de triaje
- % de FPs vs TPs
- Tiempo hasta escalacion
- Alertas procesadas por turno
- Backlog de alertas
```

---

## Preguntas de Repaso

1. **Cuales son los 5 pasos del proceso de triage?**
2. **Que factores aumentan la prioridad de una alerta?**
3. **Cual es la diferencia entre TP, FP y BTP?**

