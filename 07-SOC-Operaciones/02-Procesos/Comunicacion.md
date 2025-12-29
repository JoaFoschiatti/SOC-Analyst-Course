---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 8
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - comunicacion
  - soft-skills
---

# Comunicacion en el SOC

## Resumen

> [!abstract] En una frase
> La comunicacion efectiva es una habilidad critica en el SOC, permitiendo coordinacion durante incidentes, colaboracion con otros equipos, y presentacion clara de hallazgos tecnicos a audiencias diversas.

---

## Por Que es Importante

```
Comunicacion pobre:
✗ Incidentes mal manejados
✗ Informacion perdida entre turnos
✗ Confusion sobre responsabilidades
✗ Ejecutivos desinformados
✗ Usuarios frustrados

Comunicacion efectiva:
✓ Respuesta coordinada
✓ Decisiones informadas
✓ Confianza del negocio
✓ Colaboracion fluida
✓ Menos estres
```

---

## Tipos de Comunicacion

### Interna (SOC Team)

```
- Handoffs de turno
- Actualizaciones de incidentes
- Consultas tecnicas
- Escalaciones
- Daily standups
```

### Cross-Team

```
- IT Operations
- Network Team
- Development
- Help Desk
- Management
```

### Externa

```
- Usuarios finales
- Ejecutivos (C-level)
- Legal
- Vendors
- Reguladores
- Law enforcement
```

---

## Comunicacion Durante Incidentes

### Principios

```
1. CLARIDAD
   - Un mensaje, un objetivo
   - Evitar ambiguedad
   - Confirmar entendimiento

2. URGENCIA APROPIADA
   - Critico = inmediato
   - Alto = dentro de 1 hora
   - No crear panico innecesario

3. CANAL CORRECTO
   - Chat para rapido
   - Email para registro
   - Llamada para urgente/complejo

4. AUDIENCIA
   - Adaptar lenguaje
   - Tecnico vs ejecutivo
   - Need-to-know
```

### Flujo de Comunicacion

```
    ┌─────────────────────────────────────┐
    │           INCIDENTE                  │
    └──────────────┬──────────────────────┘
                   │
         ┌─────────┴─────────┐
         ▼                   ▼
    ┌─────────┐        ┌─────────────┐
    │ INTERNO │        │   EXTERNO   │
    │  (SOC)  │        │ (Stakeholders)│
    └────┬────┘        └──────┬──────┘
         │                    │
    ┌────┴────┐         ┌─────┴─────┐
    │Real-time│         │  Updates   │
    │  chat   │         │ regulares  │
    └─────────┘         └───────────┘
```

---

## Canales de Comunicacion

### Chat (Slack/Teams)

```
Usar para:
✓ Actualizaciones rapidas
✓ Preguntas simples
✓ Coordinacion en tiempo real
✓ Alertas informativas

No usar para:
✗ Decisiones importantes (no queda registro formal)
✗ Informacion sensible
✗ Comunicacion con externos

Tips:
- Usar threads para mantener orden
- Menciones (@) para urgente
- Canales especificos por incidente
- No spam al canal general
```

### Email

```
Usar para:
✓ Comunicacion formal
✓ Registro permanente
✓ Stakeholders externos
✓ Reportes y resumes

No usar para:
✗ Comunicacion urgente (no se lee rapido)
✗ Conversaciones largas

Tips:
- Subject claro y descriptivo
- TL;DR al inicio
- Bullet points
- Action items claros
- CC apropiados
```

### Llamadas/Video

```
Usar para:
✓ Incidentes criticos
✓ Discusiones complejas
✓ Cuando email/chat no funciona
✓ War room durante crisis

Tips:
- Agenda clara
- Alguien toma notas
- Resumen al final
- Follow-up por escrito
```

### Ticketing System

```
Usar para:
✓ Documentacion oficial
✓ Tracking de acciones
✓ Escalaciones formales
✓ Metricas

Siempre:
- Actualizar status
- Documentar acciones
- Asignar responsables
- Timestamps
```

---

## Comunicacion con Diferentes Audiencias

### Con Tecnicos (IT, Dev)

```
Puedes:
✓ Usar jerga tecnica
✓ Mostrar logs/evidencia
✓ Discutir detalles de implementacion
✓ Compartir IOCs directamente

Ejemplo:
"El EDR detecto beacon.exe (hash: abc123)
haciendo callout a 45.33.32.156:443.
El parent process es WINWORD.EXE.
Necesitamos aislar WKS-FINANCE-01."
```

### Con Management

```
Evitar:
✗ Demasiado detalle tecnico
✗ Jerga sin explicar
✗ Incertidumbre sin plan

Incluir:
✓ Impacto al negocio
✓ Status (contenido/no contenido)
✓ Acciones tomadas/pendientes
✓ Recursos necesarios
✓ Timeline estimado

Ejemplo:
"Detectamos un incidente de malware afectando
1 workstation en Finanzas. El sistema fue
aislado inmediatamente. Estamos investigando
si hay otros sistemas afectados. No hay
evidencia de exfiltracion de datos. Esperamos
tener analisis completo en 2 horas."
```

### Con Ejecutivos (C-Level)

```
Formato:
- 30 segundos max verbal
- 1 parrafo escrito
- Bottom line first

Enfocarse en:
- Que paso (alto nivel)
- Impacto al negocio
- Estamos en control? (si/no)
- Que necesitamos de ellos

Ejemplo:
"Tenemos un incidente de seguridad activo.
Un empleado clickeo un link de phishing y
malware se instalo en su laptop. El sistema
esta aislado, no hay propagacion confirmada.
El equipo de IR esta investigando. Esperamos
resolucion en 4 horas. No se requiere accion
ejecutiva en este momento."
```

### Con Usuarios

```
Ser:
✓ Empatico (no es su culpa)
✓ Claro (que deben hacer)
✓ Tranquilizador (estamos manejando)

Evitar:
✗ Culpar
✗ Tecnicismos
✗ Crear panico

Ejemplo:
"Hola Maria, soy Juan del equipo de seguridad.
Detectamos actividad inusual en tu computadora
y por precaucion la hemos desconectado
temporalmente. No te preocupes, esto es
para proteger tu informacion. IT te contactara
para darte una laptop temporal mientras
revisamos la tuya. Tienes alguna pregunta?"
```

---

## Templates de Comunicacion

### Notificacion de Incidente

```
Subject: [SECURITY] Incidente en Progreso - [Nombre]

Severidad: [Critical/High/Medium]
Status: [Activo/Contenido/Resuelto]
Impacto: [Descripcion breve]

RESUMEN:
[1-2 oraciones de que paso]

SISTEMAS AFECTADOS:
- [lista]

ACCIONES TOMADAS:
- [lista]

PROXIMOS PASOS:
- [lista]

TIMELINE ESTIMADO:
[cuando esperamos resolucion/update]

Contacto: [nombre, telefono/chat]
Proxima actualizacion: [hora]
```

### Actualizacion de Incidente

```
Subject: RE: [SECURITY] Update #2 - [Nombre del Incidente]

STATUS: [Activo/Contenido/Resuelto]

CAMBIOS DESDE ULTIMO UPDATE:
- [que es nuevo]

STATUS ACTUAL:
- [donde estamos]

PROXIMOS PASOS:
- [que sigue]

Proxima actualizacion: [hora]
```

### Cierre de Incidente

```
Subject: RE: [SECURITY] CERRADO - [Nombre del Incidente]

El incidente ha sido resuelto.

RESUMEN:
[que paso]

IMPACTO FINAL:
[sistemas/usuarios afectados]

ROOT CAUSE:
[causa raiz identificada]

ACCIONES DE REMEDIACION:
[que se hizo]

MEJORAS IMPLEMENTADAS:
[cambios para prevenir recurrencia]

El reporte completo estara disponible en [ubicacion].
```

---

## Comunicacion en Crisis

### War Room

```
Establecer cuando:
- Incidente critico
- Multiples equipos involucrados
- Coordinacion compleja necesaria

Roles:
- Incident Commander (lidera)
- Scribe (documenta)
- Technical Lead (decisiones tecnicas)
- Comms Lead (comunicacion externa)

Reglas:
- Solo esenciales en el room
- Actualizaciones cada 30 min
- Una persona habla a la vez
- Decisiones se documentan inmediato
```

### Cadencia de Updates

```
Critico:
- Interno: cada 30 min
- Ejecutivos: cada 1-2 horas
- Afectados: cuando hay cambio

Alto:
- Interno: cada 1 hora
- Management: cada 2-4 horas

Medio/Bajo:
- Segun avance
- Daily summary si aplica
```

---

## Errores Comunes

```
❌ NO HAGAS:

1. Comunicar sin verificar
   "Creo que..." → Verificar primero

2. Over-communicate tecnicamente
   No todos entienden "lateral movement via PSExec"

3. Under-communicate urgencia
   Critico debe sonar critico

4. Olvidar actualizar
   Silencio crea ansiedad

5. Prometer timelines irreales
   "Estara listo en 1 hora" → Mejor ser conservador

6. Culpar a usuarios
   "El usuario fue el problema" → No ayuda

7. Comunicar publicamente sin autorizacion
   Nunca hablar con prensa sin PR/Legal
```

---

## Desarrollo de Habilidades

```
Para mejorar:
1. Practica explicando tecnico a no-tecnicos
2. Lee tus emails antes de enviar
3. Pide feedback de comunicacion
4. Observa como comunican los seniors
5. Aprende a resumir (elevator pitch)
6. Mejora presentaciones

Recursos:
- Toastmasters (public speaking)
- Cursos de comunicacion ejecutiva
- Feedback de peers
```

---

## Preguntas de Repaso

1. **Como adaptas tu comunicacion para ejecutivos vs tecnicos?**
2. **Que canales usas para diferentes tipos de comunicacion?**
3. **Cual es la cadencia apropiada de updates durante un incidente critico?**

