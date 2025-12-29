---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - escalacion
  - proceso
---

# Escalacion

## Resumen

> [!abstract] En una frase
> La escalacion es el proceso de transferir un incidente o alerta a un nivel superior de expertise o autoridad cuando se requiere atencion adicional, recursos o decision ejecutiva.

---

## Tipos de Escalacion

### Funcional (Horizontal)

```
Transferir a otro equipo con expertise especifico:

SOC → IR Team (incidente confirmado)
SOC → Forensics (analisis profundo)
SOC → IT (problema de infraestructura)
SOC → Network Team (issue de red)

Ejemplo:
"Detectamos exfiltracion de datos.
Escalando a IR Team para contencion y forense."
```

### Jerarquica (Vertical)

```
Escalar hacia arriba en la cadena de mando:

Tier 1 → Tier 2 (complejidad tecnica)
Tier 2 → Tier 3 (amenaza avanzada)
Tier 3 → SOC Manager (decision ejecutiva)
SOC Manager → CISO (incidente mayor)

Ejemplo:
"Multiples sistemas comprometidos.
Escalando a SOC Manager para activar plan IR."
```

---

## Cuando Escalar

### Criterios de Escalacion

```
SIEMPRE ESCALAR:
✓ Compromiso confirmado de sistemas criticos
✓ Ransomware/malware activo
✓ Exfiltracion de datos
✓ Acceso a datos regulados (PII, PCI, HIPAA)
✓ Amenaza a la continuidad del negocio
✓ Multiples sistemas afectados
✓ Atacante aun activo (hands-on-keyboard)

CONSIDERAR ESCALAR:
? Incierto sobre severidad
? Excede tu nivel tecnico
? Requiere acceso/permisos que no tienes
? Fuera de horario laboral y es urgente
? Necesitas una segunda opinion
```

### Cuando NO Escalar

```
NO ES ESCALACION:
✗ Cerrar FP obvio
✗ Incidente menor que puedes manejar
✗ Para evitar trabajo
✗ Por inseguridad (mejor preguntar primero)

SI ES FP, CIERRA:
Si tienes confianza alta de que es FP,
documenta y cierra. No escales FPs.
```

---

## Matriz de Escalacion

### Por Severidad

```
┌───────────┬─────────────┬──────────────┬───────────────┐
│ Severidad │ Tiempo Max  │ Escalar a    │ Notificar     │
├───────────┼─────────────┼──────────────┼───────────────┤
│ CRITICAL  │ 15 min      │ SOC Manager  │ CISO, IT Dir  │
│ HIGH      │ 1 hora      │ Tier 2/3     │ SOC Manager   │
│ MEDIUM    │ 4 horas     │ Tier 2       │ SOC Lead      │
│ LOW       │ 24 horas    │ Solo si req  │ -             │
└───────────┴─────────────┴──────────────┴───────────────┘
```

### Por Tipo de Incidente

```
┌────────────────────┬──────────────────────────────────┐
│ Tipo               │ Escalar a                        │
├────────────────────┼──────────────────────────────────┤
│ Malware activo     │ Tier 2 + IR Team                 │
│ Phishing exitoso   │ Tier 2 + Email Security          │
│ Brute force DC     │ Tier 2 + AD Team                 │
│ Data exfil         │ SOC Manager + Legal + DPO        │
│ Ransomware         │ CISO + IR + Legal + Exec         │
│ APT/Nation state   │ CISO + Legal + posible LE        │
└────────────────────┴──────────────────────────────────┘
```

---

## Proceso de Escalacion

### Pasos

```
1. CONFIRMAR necesidad de escalar
   - Revisar criterios
   - Documentar razon

2. PREPARAR informacion
   - Resumen del incidente
   - Timeline
   - Sistemas afectados
   - Acciones tomadas
   - Que se necesita

3. CONTACTAR
   - Usar canal apropiado
   - Urgente: llamada/chat
   - Normal: ticket/email

4. TRANSFERIR
   - Handoff completo de informacion
   - Responder preguntas
   - Confirmar recepcion

5. DOCUMENTAR
   - Registrar escalacion en ticket
   - Timestamp
   - A quien se escalo
   - Razon
```

---

## Informacion para Escalar

### Template de Escalacion

```
ESCALACION DE INCIDENTE
═══════════════════════════════════════════

RESUMEN:
[Una frase describiendo el incidente]

SEVERIDAD: [Critical/High/Medium/Low]
TICKET/CASE ID: [numero]

TIMELINE:
- [timestamp] Primera alerta
- [timestamp] Acciones realizadas
- [timestamp] Escalacion

SISTEMAS AFECTADOS:
- [hostname/IP]
- [hostname/IP]

USUARIOS AFECTADOS:
- [username]

IOCS IDENTIFICADOS:
- [hashes, IPs, dominios]

ACCIONES TOMADAS:
1. [accion]
2. [accion]

POR QUE ESCALO:
[razon clara]

QUE NECESITO:
- [recursos, permisos, decisiones]

CONTACTO:
[tu nombre, extension, disponibilidad]
```

### Ejemplo

```
ESCALACION DE INCIDENTE
═══════════════════════════════════════════

RESUMEN:
Ransomware activo en servidor de archivos FILESRV01

SEVERIDAD: CRITICAL
TICKET/CASE ID: INC-2025-0042

TIMELINE:
- 14:30 UTC - EDR alerta: Ransomware detected
- 14:32 UTC - Verificado, archivos siendo cifrados
- 14:35 UTC - Aislado FILESRV01 de la red
- 14:40 UTC - Escalando

SISTEMAS AFECTADOS:
- FILESRV01 (192.168.10.50)
- Posiblemente otros via SMB

USUARIOS AFECTADOS:
- Departamento Finanzas (30 usuarios)

IOCS IDENTIFICADOS:
- Hash: a1b2c3d4... (LockBit 3.0)
- Extension: .locked

ACCIONES TOMADAS:
1. Aislado servidor via EDR
2. Snapshot de memoria iniciado
3. Bloqueado cuenta svc_backup (posible vector)

POR QUE ESCALO:
- Ransomware activo requiere IR Team
- Posible propagacion lateral
- Decisiones de negocio requeridas

QUE NECESITO:
- IR Team para analisis forense
- Decision sobre restore vs pago (exec)
- Comunicacion a usuarios afectados

CONTACTO:
John Doe, ext 1234, en turno hasta 22:00
```

---

## Canales de Escalacion

### Por Urgencia

```
CRITICO (respuesta inmediata):
- Llamada telefonica
- Chat directo (Slack/Teams)
- War room si existe
- PagerDuty/OpsGenie

URGENTE (respuesta en 1 hora):
- Chat de equipo
- Ticket priority alta
- Email con flag urgente

NORMAL:
- Ticket con asignacion
- Email
- Mencion en daily standup
```

### Fuera de Horario

```
On-Call Escalation:
1. Intentar contactar on-call (PagerDuty)
2. Si no responde en 15 min, segundo contacto
3. Si critico, escalar a manager backup
4. Documentar intentos de contacto

Thresholds fuera de horario:
- Solo CRITICAL y HIGH
- MEDIUM/LOW pueden esperar
```

---

## Escalacion a Externos

### Cuando Involucrar

```
Legal:
- Breach de datos personales
- Regulaciones (GDPR, HIPAA)
- Posible demanda
- Ransomware (decision de pago)

Law Enforcement:
- Atacante identificado
- Perdida financiera significativa
- Amenaza a seguridad fisica
- Requerido por regulacion

CERT/CSIRT Nacional:
- Ataque a infraestructura critica
- Amenaza de estado-nacion
- Vulnerabilidad zero-day

Vendor/Proveedor:
- Producto comprometido
- Necesitan investigar
- Parche urgente requerido
```

### Como Involucrar

```
Legal:
- Via CISO/GC (General Counsel)
- No contactar directamente
- Documentar todo para ellos

Law Enforcement:
- Via CISO/Legal
- Preparar documentacion
- Preservar evidencia

Vendors:
- Canales de soporte
- Escalacion a TAM si tienes
- Documentar todo
```

---

## Errores de Escalacion

```
SUB-ESCALACION (muy poco):
❌ "No quiero molestar"
❌ "Puedo manejarlo yo"
❌ "Probablemente no es importante"
→ Resultado: Incidentes se agravan

SOBRE-ESCALACION (mucho):
❌ Escalar todo sin triaje
❌ Escalar para evitar responsabilidad
❌ Escalar sin informacion
→ Resultado: Alert fatigue arriba

ESCALACION POBRE:
❌ Sin contexto suficiente
❌ Sin acciones tomadas
❌ Sin urgencia clara
→ Resultado: Retraso en respuesta
```

---

## Cultura de Escalacion

```
Un buen SOC tiene cultura de:

"Mejor escalar de mas que de menos"
- No hay penalidad por escalar
- El juicio se desarrolla con tiempo
- Es mejor pedir ayuda

"Escalacion no es debilidad"
- Es trabajo en equipo
- Es profesionalismo
- Es proteger a la organizacion

"Documentacion es clave"
- Cada escalacion documentada
- Lecciones aprendidas
- Mejora continua
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre escalacion funcional y jerarquica?**
2. **Que informacion debe incluirse en una escalacion?**
3. **Cuando se debe involucrar a Legal o Law Enforcement?**

