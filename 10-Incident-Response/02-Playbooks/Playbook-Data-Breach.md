---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 10
status: not-started
difficulty: advanced
tags:
  - playbook
  - data-breach
  - exfiltration
  - incident-response
---

# Playbook: Data Breach

## Resumen

> [!abstract] En una frase
> Procedimiento para responder a incidentes de exfiltracion o exposicion de datos sensibles, incluyendo aspectos tecnicos, legales y de comunicacion.

---

## Metadata

```
Tipo: Data Breach / Data Exfiltration
Severidad Default: CRITICA
Tiempo Estimado: Dias a semanas
Owner: IR Lead + Legal + CISO
Version: 1.0
```

---

## Definicion de Data Breach

```
Un data breach ocurre cuando:
- Datos sensibles son accedidos sin autorizacion
- Datos son copiados/transferidos fuera del control
- Datos son expuestos publicamente
- Hay evidencia de exfiltracion

Tipos de datos sensibles:
- PII (Personal Identifiable Information)
- PHI (Protected Health Information)
- Datos financieros (tarjetas, cuentas)
- Propiedad intelectual
- Credenciales
- Datos de clientes
```

---

## Flujo General

```
┌─────────────────────────────────────────────────────────────┐
│                      DATA BREACH RESPONSE                    │
└─────────────────────────────────────────────────────────────┘

  DETECTAR     CONTENER      INVESTIGAR    NOTIFICAR    REMEDIAR
     │            │              │             │            │
     ▼            ▼              ▼             ▼            ▼
 ┌───────┐   ┌────────┐    ┌─────────┐   ┌────────┐   ┌────────┐
 │Alerta │   │Aislar  │    │Alcance  │   │Legal   │   │Cerrar  │
 │Intel  │ → │Bloquear│ →  │Timeline │ → │Regulad.│ → │Gaps    │
 │Report │   │Preserv │    │Datos    │   │Afectad.│   │Monit.  │
 └───────┘   └────────┘    └─────────┘   └────────┘   └────────┘
                 │                            │
                 │     INVOLUCRAR LEGAL       │
                 └─────────INMEDIATAMENTE─────┘
```

---

## Fase 0: Activacion

```
⚠️ CRITICO: Data Breach requiere escalacion inmediata

□ 0.1 Notificar INMEDIATAMENTE:
      - IR Lead
      - CISO
      - Legal
      - (No comunicar externamente aun)

□ 0.2 Establecer War Room:
      - Canal de comunicacion dedicado
      - Reuniones regulares
      - Documentacion centralizada

□ 0.3 Preservar TODO:
      - No borrar logs
      - No modificar sistemas
      - Iniciar chain of custody
```

---

## Fase 1: Deteccion

### Fuentes de Deteccion

```
Internas:
- DLP alerts (Data Loss Prevention)
- SIEM anomaly detection
- EDR data access alerts
- Network egress anomalies
- User behavior analytics

Externas:
- Threat intel (datos en dark web)
- Customer/partner notification
- Law enforcement contact
- Media report
- Researcher disclosure
```

### Indicadores de Exfiltracion

```
Red Flags:
□ Large data transfers outbound
□ Uploads a cloud storage no autorizado
□ Email con attachments masivos
□ Conexiones a IPs sospechosas
□ Uso de herramientas de exfil (rclone, mega)
□ Compresion de archivos unusual
□ Access a datos fuera de rol
□ Access masivo a file shares
```

---

## Fase 2: Contencion

```
□ 2.1 Detener exfiltracion activa:

      Red:
      - Bloquear IPs destino
      - Bloquear dominios de exfil
      - Considerar desconectar segmento

      Endpoint:
      - Aislar sistemas sospechosos
      - Bloquear herramientas de exfil

      Cuenta:
      - Deshabilitar cuentas comprometidas
      - Revocar accesos

□ 2.2 Preservar evidencia:
      - Memory dumps
      - Disk images
      - Network captures
      - Log snapshots

      ⚠️ Mantener chain of custody rigurosa

□ 2.3 NO alertar al atacante si aun esta activo:
      - Contencion silenciosa si posible
      - No cambiar passwords masivamente aun
      - Monitorear sus acciones
```

---

## Fase 3: Investigacion

### Determinar Alcance

```
□ 3.1 Que datos fueron afectados?

      - Tipo de datos (PII, financiero, IP, etc)
      - Volumen de registros
      - Sensibilidad/clasificacion
      - Regulaciones aplicables

□ 3.2 Cuantos registros?

      - Numero de individuos afectados
      - Numero de registros
      - Categorias de datos por registro

□ 3.3 Fue acceso, copia o exfiltracion?

      Acceso: Vieron los datos
      Copia: Copiaron localmente
      Exfiltracion: Sacaron de la red
      Publicacion: Estan disponibles publicamente
```

### Timeline

```
□ 3.4 Construir timeline completo:

      - Primera actividad maliciosa
      - Punto de entrada
      - Movimiento lateral
      - Acceso a datos
      - Exfiltracion
      - Deteccion

□ 3.5 Determinar dwell time:

      Dwell time = Tiempo desde compromiso hasta deteccion
      Importante para determinar ventana de exposicion
```

### Atribucion

```
□ 3.6 Quien fue el atacante?

      - Externo malicioso (APT, crimen)
      - Insider malicioso
      - Insider negligente
      - Partner/third party

      Nota: Atribucion exacta puede ser dificil
```

---

## Fase 4: Evaluacion Legal/Regulatoria

```
□ 4.1 Determinar obligaciones de notificacion:

      GDPR (EU):
      - 72 horas a autoridad
      - "Sin demora" a afectados si alto riesgo

      HIPAA (US Healthcare):
      - 60 dias a HHS
      - Notificacion a afectados

      State Laws (US):
      - Varian por estado
      - California, New York mas estrictos

      PCI DSS:
      - Notificar a card brands
      - Forensic investigation requerida

□ 4.2 Trabajar con Legal para:
      - Determinar jurisdicciones aplicables
      - Timeline de notificaciones
      - Contenido de notificaciones
      - Preparar para posible litigio
```

---

## Fase 5: Notificaciones

### Orden Tipico

```
1. Reguladores (si requerido)
   - Dentro de timeline legal

2. Law Enforcement (si aplica)
   - FBI, policia local
   - Puede ayudar en investigacion

3. Afectados (individuos)
   - Contenido claro y util
   - Que paso, que hacer

4. Clientes/Partners
   - Si sus datos afectados
   - Plan de accion

5. Publico/Media
   - Solo si necesario
   - Mensaje preparado por PR
```

### Template Notificacion a Afectados

```
Estimado [Nombre],

Le escribimos para informarle de un incidente de
seguridad que afecto sus datos personales.

Que paso:
[Descripcion breve del incidente]

Que informacion fue afectada:
[Lista de tipos de datos]

Que estamos haciendo:
[Acciones de la empresa]

Que puede hacer usted:
- Monitorear sus cuentas
- [Servicios ofrecidos: credit monitoring, etc]
- Reportar actividad sospechosa

Para mas informacion:
[Telefono, email, website]

Lamentamos este incidente...
```

---

## Fase 6: Remediacion

```
□ 6.1 Cerrar vulnerabilidades:
      - Parchear punto de entrada
      - Eliminar accesos no autorizados
      - Corregir misconfigurations

□ 6.2 Eliminar persistence:
      - Todos los backdoors
      - Cuentas creadas por atacante
      - Malware instalado

□ 6.3 Mejorar controles:
      - DLP enhancement
      - Segmentacion de datos
      - Access controls
      - Monitoring

□ 6.4 Ofrecer servicios a afectados:
      - Credit monitoring
      - Identity protection
      - Dedicated support line
```

---

## Fase 7: Post-Incidente

```
□ 7.1 Documentacion completa:
      - Forensic report
      - Timeline
      - Alcance final
      - Acciones tomadas
      - Costos

□ 7.2 Lessons learned:
      - Como se pudo prevenir?
      - Como detectar mas rapido?
      - Que funciono bien?
      - Que mejorar?

□ 7.3 Implementar mejoras:
      - Actualizar IR plan
      - Nuevos controles
      - Training adicional
      - Simulacros futuros

□ 7.4 Monitoreo continuo:
      - Watching para datos en dark web
      - Alertas de uso fraudulento
      - Seguimiento con afectados
```

---

## Consideraciones Especiales

### Ransomware con Exfiltracion

```
Trend actual: Ransomware + Data theft

1. Cifran datos (ransomware tradicional)
2. Exfiltran antes de cifrar
3. Amenazan publicar si no pagan

Respuesta:
- Tratar como data breach + ransomware
- Asumir exfiltracion si ransomware moderno
- Notificar aun si recuperan de backup
```

### Insider Threat

```
Si el breach es por insider:

□ Involucrar HR inmediatamente
□ Documentar para posible accion legal
□ Considerar forensics independiente
□ Preservar evidencia con rigor
□ No alertar al insider si investigacion activa
```

---

## Metricas a Documentar

```
Tiempo:
- Time to detect
- Time to contain
- Time to notify
- Total incident duration

Impacto:
- Numero de registros afectados
- Tipos de datos
- Numero de individuos
- Costo estimado

Response:
- Recursos utilizados
- Vendors involucrados
- Acciones tomadas
```

---

## Preguntas de Repaso

1. **Quien debe ser notificado inmediatamente en un data breach?**
2. **Que determina las obligaciones de notificacion?**
3. **Cual es la diferencia entre acceso y exfiltracion?**
