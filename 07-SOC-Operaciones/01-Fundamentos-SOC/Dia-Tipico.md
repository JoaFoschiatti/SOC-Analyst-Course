---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - operaciones
  - workflow
---

# Dia Tipico en el SOC

## Resumen

> [!abstract] En una frase
> Un dia tipico de un SOC Analyst consiste en monitorear alertas, realizar triaje, investigar incidentes, documentar hallazgos y colaborar con el equipo en un ciclo continuo.

---

## Turnos en el SOC

### Estructura 24/7

```
Modelos comunes:

8 horas x 3 turnos:
- Mañana: 06:00 - 14:00
- Tarde: 14:00 - 22:00
- Noche: 22:00 - 06:00

12 horas x 2 turnos:
- Dia: 06:00 - 18:00
- Noche: 18:00 - 06:00
- Rotacion: 4 dias on, 4 dias off

On-call:
- Horario normal + disponibilidad
- Escalar cuando hay incidente mayor
```

### Rotacion

```
Beneficios de rotar turnos:
- Experiencia variada (noches tienen diferentes alertas)
- Equidad entre analistas
- Evitar fatigue en turnos dificiles

Desafios:
- Disruption del sueño
- Vida personal afectada
- Necesidad de handoff efectivo
```

---

## Inicio del Turno

### Handoff (15-30 min)

```
Recibir del turno anterior:
□ Incidentes activos
□ Alertas pendientes de investigar
□ Cambios en el ambiente
□ Tareas en progreso
□ Escalaciones pendientes
□ Problemas con herramientas

Preguntas clave:
- "Hay algo critico que deba saber?"
- "Algun incidente activo?"
- "Herramientas funcionando normal?"
```

### Setup Personal (10-15 min)

```
□ Abrir SIEM dashboard
□ Revisar email de alertas
□ Verificar sistema de tickets
□ Conectar comunicaciones (Slack/Teams)
□ Revisar threat intel del dia
□ Cafe/prepararse mentalmente
```

---

## Ciclo de Trabajo Principal

### Loop de Monitoreo

```
    ┌──────────────────────────────┐
    │                              │
    ▼                              │
┌────────┐                         │
│ MONITOR├──► Nueva alerta? ──No──►│
│ QUEUE  │         │               │
└────────┘        Yes              │
                   │               │
                   ▼               │
            ┌─────────────┐        │
            │   TRIAJE    │        │
            │ (5-15 min)  │        │
            └──────┬──────┘        │
                   │               │
         ┌─────────┴─────────┐     │
         ▼                   ▼     │
    ┌─────────┐        ┌─────────┐ │
    │   FP    │        │Incidente│ │
    │ Cerrar  │        │  Real   │ │
    └────┬────┘        └────┬────┘ │
         │                  │      │
         │                  ▼      │
         │          ┌─────────────┐│
         │          │ INVESTIGAR  ││
         │          │ (30-60 min) ││
         │          └──────┬──────┘│
         │                 │       │
         │    ┌────────────┴───────┼───┐
         │    ▼                    │   ▼
         │ ┌─────────┐             │ ┌─────────┐
         │ │Contener/│             │ │ Escalar │
         │ │Resolver │             │ │ (Tier 2)│
         │ └────┬────┘             │ └─────────┘
         │      │                  │
         └──────┴──────────────────┘
                │
                ▼
         ┌─────────────┐
         │ DOCUMENTAR  │
         │   Cerrar    │
         └─────────────┘
```

---

## Triaje de Alertas

### Proceso (5-15 min por alerta)

```
1. LEER la alerta
   - Que tipo de alerta es?
   - Que sistema/usuario afectado?
   - Cuando ocurrio?

2. CONTEXTO inicial
   - Es este usuario/sistema conocido?
   - Hay alertas relacionadas?
   - Es horario normal?

3. VERIFICAR
   - La actividad es legitima?
   - Hay IOCs conocidos?
   - Patrones de ataque?

4. DECIDIR
   - Falso positivo → Cerrar con nota
   - Verdadero positivo → Investigar/Escalar
   - Incierto → Investigar mas
```

### Ejemplo: Alerta de Login Sospechoso

```
ALERTA: Multiple Failed Logins
Usuario: jsmith
Sistema: DC01
Tiempo: 03:45 AM
Intentos fallidos: 15 en 5 minutos

TRIAJE:
1. Usuario jsmith - es empleado real? SI
2. DC01 - es un Domain Controller? SI (critico)
3. 03:45 AM - horario normal? NO (red flag)
4. 15 intentos - patron de brute force? POSIBLE

VERIFICAR:
- IP origen? → 192.168.1.50 (interno)
- Otros eventos del usuario? → Nada reciente
- Usuario reporto problemas de password? → Verificar

DECISION:
→ Posible brute force interno
→ Escalar a Tier 2 + notificar al usuario
```

---

## Investigacion

### Proceso Basico (30-60 min)

```
1. AMPLIAR contexto
   - Timeline completa
   - Todos los eventos relacionados
   - Otros sistemas afectados

2. BUSCAR IOCs
   - Hashes maliciosos
   - IPs/dominios sospechosos
   - Patrones de C2

3. DETERMINAR alcance
   - Cuantos sistemas afectados?
   - Que datos comprometidos?
   - Atacante aun presente?

4. DOCUMENTAR
   - Hallazgos
   - Timeline
   - Evidencia
   - Recomendaciones
```

### Herramientas de Investigacion

```
SIEM Queries:
- Buscar actividad del usuario
- Timeline de eventos
- Correlacion cross-source

EDR Console:
- Procesos ejecutados
- Conexiones de red
- Archivos creados/modificados

Threat Intel:
- VirusTotal (hashes, IPs)
- AbuseIPDB (reputacion IP)
- URLScan (dominios)

Logs adicionales:
- Proxy (navegacion)
- Email (phishing?)
- DNS (resolucion)
```

---

## Documentacion

### Cada Alerta Requiere

```
TICKET/CASO:
- ID unico
- Timestamp de alerta
- Categoria/tipo
- Severidad
- Estado (abierto/cerrado)

INVESTIGACION:
- Pasos realizados
- Queries ejecutados
- Evidencia encontrada
- Conclusion

RESOLUCION:
- Accion tomada
- Razon de cierre
- Si es FP: por que?
- Si es incidente: que se hizo?
```

### Template de Documentacion

```
=== ALERT INVESTIGATION ===

Alert ID: ALT-2025-001234
Time: 2025-01-15 10:30:00 UTC
Type: Failed Login Anomaly
Severity: Medium
Analyst: jdoe

SUMMARY:
User jsmith had 15 failed logins to DC01 at 03:45 AM.

INVESTIGATION:
1. Verified user is active employee
2. Checked source IP: 192.168.1.50 (internal workstation)
3. No prior failed logins in past 30 days
4. User confirmed via phone: forgot password

CONCLUSION:
False Positive - User forgot password after vacation

ACTION:
- Closed as FP
- Password reset provided
- No further action needed

Status: CLOSED
Close Reason: False Positive - User Error
```

---

## Tareas Adicionales

### Entre Alertas

```
- Revisar threat intel feeds
- Leer sobre nuevas vulnerabilidades
- Actualizar playbooks
- Tuning de reglas (reducir FPs)
- Training y aprendizaje
- Proyectos de mejora
```

### Reuniones Tipicas

```
Daily Standup (15 min):
- Que paso ayer?
- Que hay para hoy?
- Algun blocker?

Weekly Review (1 hr):
- Metricas de la semana
- Incidentes significativos
- Mejoras propuestas

Monthly Report:
- Estadisticas del mes
- Tendencias
- Logros y areas de mejora
```

---

## Fin del Turno

### Handoff al Siguiente (15-30 min)

```
INFORMAR:
□ Incidentes activos (status, next steps)
□ Alertas sin revisar
□ Tickets en progreso
□ Problemas de herramientas
□ Cualquier cosa inusual

ASEGURAR:
□ Documentacion actualizada
□ No dejar trabajo a medias sin nota
□ Escalaciones pendientes comunicadas
```

### Salida

```
□ Verificar inbox de tickets vacio
□ Actualizar status en herramienta
□ Logout de sistemas
□ Handoff completado y confirmado
```

---

## Dia Tipico: Ejemplo

```
08:00 - Llegada, handoff de turno nocturno
08:30 - Setup, revisar emails
09:00 - Triaje de 5 alertas en queue
10:00 - Investigar alerta de phishing
11:00 - Documentar hallazgos, escalar a Tier 2
11:30 - Standup del equipo
12:00 - Almuerzo
13:00 - Continuar triaje (3 FPs)
14:00 - Incidente de malware detectado
14:30 - Contener endpoint afectado
15:00 - Documentar incidente
15:30 - Revisar threat intel
16:00 - Handoff a turno tarde
```

---

## Tips para Eficiencia

```
1. Prioriza correctamente
   - Criticos primero
   - FPs rapidos, investigaciones despues

2. Usa templates
   - No reescribir lo mismo
   - Consistencia en documentacion

3. Conoce tus herramientas
   - Shortcuts de SIEM
   - Queries frecuentes guardados

4. Toma notas
   - Patterns que observas
   - Cosas para investigar despues

5. Comunica proactivamente
   - No esperar a que pregunten
   - Escalar a tiempo
```

---

## Preguntas de Repaso

1. **Que informacion se incluye en un handoff de turno?**
2. **Cuales son los pasos basicos del triaje de alertas?**
3. **Por que es critica la documentacion en el SOC?**

