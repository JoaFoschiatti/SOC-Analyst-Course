---
created: 2025-01-01
type: lesson
module: 07-SOC-Operaciones
lesson: 7
status: not-started
difficulty: beginner
tags:
  - concepto
  - soc
  - documentacion
  - proceso
---

# Documentacion en el SOC

## Resumen

> [!abstract] En una frase
> La documentacion en el SOC es fundamental para la continuidad operacional, el analisis forense, el cumplimiento regulatorio y la mejora continua de los procesos de seguridad.

---

## Por Que Documentar

```
PARA EL SOC:
✓ Continuidad entre turnos
✓ Referencia para casos similares
✓ Metricas y reporting
✓ Mejora de procesos
✓ Training de nuevos analistas

PARA LA ORGANIZACION:
✓ Cumplimiento regulatorio
✓ Evidencia legal
✓ Auditorias
✓ Due diligence
✓ Seguro cibernetico

PARA TI:
✓ Cubrir tu trabajo
✓ Demostrar diligencia
✓ Recordar casos pasados
✓ Desarrollo profesional
```

---

## Que Documentar

### Tipos de Documentacion

```
OPERACIONAL:
- Tickets/casos de alertas
- Investigaciones
- Incidentes
- Cambios realizados
- Handoffs de turno

PROCEDIMENTAL:
- Playbooks
- Runbooks
- Politicas
- Guias de escalacion
- Contactos

TECNICA:
- Arquitectura de seguridad
- Inventario de assets
- Configuraciones
- Reglas de deteccion
- IOCs/blocklists
```

---

## Documentacion de Alertas

### Campos Esenciales

```
Metadata:
□ ID unico del ticket
□ Timestamp de la alerta
□ Timestamp de investigacion
□ Analista asignado
□ Estado (abierto/cerrado)
□ Severidad

Detalles de la alerta:
□ Nombre/tipo de alerta
□ Fuente (SIEM, EDR, etc)
□ Sistemas afectados
□ Usuarios involucrados
□ IOCs detectados

Investigacion:
□ Pasos realizados
□ Queries ejecutados
□ Hallazgos
□ Evidencia recopilada

Resolucion:
□ Clasificacion final (TP/FP/BTP)
□ Acciones tomadas
□ Razon de cierre
□ Recomendaciones
```

### Template de Ticket

```
═══════════════════════════════════════════
TICKET: ALT-2025-001234
═══════════════════════════════════════════

ALERTA
------
Nombre: Suspicious PowerShell Execution
Fuente: Sysmon Event 1 via Splunk
Severidad: High
Timestamp: 2025-01-15 10:30:45 UTC

SISTEMAS AFECTADOS
------------------
Host: WKS-FINANCE-01 (192.168.10.25)
User: CORP\asmith
Process: powershell.exe

INVESTIGACION
-------------
[10:45] Revisada alerta inicial
[10:47] Verificado usuario activo en AD - Confirmado
[10:50] Buscado historial del host - Sin alertas previas
[10:52] Analizado command line:
        - Base64 encoded
        - Decodificado: IEX download cradle
        - URL: hxxp://evil[.]com/payload.ps1
[10:55] Verificado URL en VirusTotal - 15/90 detecciones
[10:58] Buscado conexiones de red - Confirmado callout

HALLAZGOS
---------
- PowerShell ejecutado desde Word macro
- Descarga de script malicioso
- Conexion a C2 confirmada: 45.33.32.156

CLASIFICACION: TRUE POSITIVE - Malware

ACCIONES TOMADAS
----------------
1. Aislado endpoint via EDR
2. Bloqueado dominio evil[.]com en proxy
3. Bloqueado IP 45.33.32.156 en firewall
4. Escalado a IR Team (INC-2025-0089)

CIERRE
------
Status: Escalado a IR
Analista: jdoe
Tiempo de resolucion: 35 minutos
```

---

## Documentacion de Incidentes

### Estructura de Caso IR

```
1. EXECUTIVE SUMMARY
   - Que paso (una parrafo)
   - Impacto
   - Status actual

2. TIMELINE
   - Cronologia completa de eventos
   - Desde deteccion hasta resolucion

3. SISTEMAS AFECTADOS
   - Lista completa
   - Criticidad de cada uno

4. INDICADORES DE COMPROMISO
   - Hashes
   - IPs/Dominios
   - TTPs observados

5. ANALISIS TECNICO
   - Root cause
   - Vectores de ataque
   - Tecnicas utilizadas

6. ACCIONES DE RESPUESTA
   - Contencion
   - Erradicacion
   - Recuperacion

7. EVIDENCIA
   - Logs preservados
   - Imagenes forenses
   - Capturas de pantalla

8. LECCIONES APRENDIDAS
   - Que funciono
   - Que no funciono
   - Mejoras necesarias

9. RECOMENDACIONES
   - Corto plazo
   - Largo plazo
```

### Timeline de Incidente

```
TIMELINE - INC-2025-0089
═════════════════════════════════════════════════════════════

DATE/TIME (UTC)     | EVENT                    | SOURCE
────────────────────┼──────────────────────────┼────────────
2025-01-15 09:22:00 | Phishing email received  | Mail logs
2025-01-15 10:25:00 | User clicks link         | Proxy
2025-01-15 10:26:00 | Malicious doc downloaded | Proxy
2025-01-15 10:27:00 | Macro executed           | Sysmon
2025-01-15 10:28:00 | PowerShell download      | Sysmon
2025-01-15 10:30:00 | C2 connection            | Firewall
2025-01-15 10:30:45 | ALERT triggered          | SIEM
2025-01-15 10:45:00 | SOC begins investigation | Ticket
2025-01-15 10:58:00 | Endpoint isolated        | EDR
2025-01-15 11:00:00 | Escalated to IR          | Ticket
2025-01-15 11:30:00 | Forensic image started   | IR Team
2025-01-15 14:00:00 | User interviewed         | IR Team
2025-01-15 16:00:00 | Analysis complete        | IR Team
2025-01-15 17:00:00 | Remediation started      | IT Team
2025-01-16 09:00:00 | System rebuilt           | IT Team
2025-01-16 10:00:00 | Incident closed          | IR Team
```

---

## Playbooks y Runbooks

### Playbook

```
Documento de alto nivel para responder a tipo de incidente.

PLAYBOOK: Phishing Response
═══════════════════════════════════════════

OBJETIVO:
Responder a emails de phishing reportados o detectados

SCOPE:
- Phishing emails con links
- Phishing emails con attachments
- BEC (Business Email Compromise)

FASES:

1. DETECCION
   - Reporte de usuario
   - Alerta de email gateway
   - Alerta de proxy

2. ANALISIS
   - Identificar sender
   - Analizar links/attachments
   - Determinar si hubo clicks
   - Identificar otros destinatarios

3. CONTENCION
   - Bloquear sender
   - Bloquear URLs/dominios
   - Quarantine email en todos los buzones

4. ERRADICACION
   - Eliminar email de todos los buzones
   - Scan de endpoints que clickearon

5. RECUPERACION
   - Verificar no hay compromiso
   - Restablecer acceso si fue bloqueado

6. POST-INCIDENTE
   - Documentar
   - Comunicar a usuarios afectados
   - Training si aplica

ESCALACION:
- Si hay ejecucion de malware → Malware Playbook
- Si hay compromiso de credenciales → Account Takeover Playbook
```

### Runbook

```
Instrucciones paso a paso para una tarea especifica.

RUNBOOK: Bloquear Dominio en Proxy
═══════════════════════════════════════════

PREREQUISITOS:
- Acceso a consola de proxy (Zscaler/BlueCoat)
- Ticket aprobado para el bloqueo

PASOS:

1. Logear a consola de proxy
   URL: https://admin.proxy.company.com
   Credenciales: Ver Keeper

2. Navegar a Policy > URL Categories

3. Seleccionar "Custom Blocked"

4. Click "Add URL"

5. Ingresar dominio:
   - Formato: *.evil.com
   - Agregar variaciones si aplica

6. Click "Save"

7. Verificar propagacion:
   - Esperar 5 minutos
   - Test desde workstation

8. Documentar en ticket:
   - Dominio bloqueado
   - Timestamp
   - Razon

ROLLBACK:
Si se bloqueo por error:
1. Remover de "Custom Blocked"
2. Save
3. Documentar error
```

---

## Buenas Practicas

### Escritura Efectiva

```
✓ Ser conciso pero completo
✓ Usar bullets/listas
✓ Timestamps en UTC
✓ Evitar jerga innecesaria
✓ Incluir comandos/queries exactos
✓ Screenshots cuando aplique
✓ Redactar como si alguien mas lo leyera

✗ Evitar:
- Narrativas largas sin estructura
- Asunciones no documentadas
- Informacion incompleta
- Opinions sin evidencia
```

### Tiempo Real vs Post-Incidente

```
DURANTE:
- Notas rapidas
- Timestamps
- Acciones tomadas
- Evidencia capturada
- "Good enough for now"

DESPUES:
- Limpiar y estructurar
- Completar gaps
- Agregar contexto
- Review por peers
- Lecciones aprendidas
```

---

## Herramientas de Documentacion

```
Ticketing:
- ServiceNow
- Jira
- TheHive

Wiki/Knowledge Base:
- Confluence
- Notion
- Obsidian
- MediaWiki

Templates:
- Google Docs/Sheets
- Word/Excel
- Markdown files

Evidence:
- Screenshots (Snipping Tool, Greenshot)
- Screen recording
- Export de logs
```

---

## Retencion de Documentacion

```
Tipo                    Retencion Tipica
─────────────────────────────────────────
Tickets de alertas      1-3 años
Incidentes mayores      7+ años (o indefinido)
Logs de investigacion   1-3 años
Playbooks               Vigente + 1 año
Evidencia forense       Depende de legal
Auditorias              7+ años
```

---

## Preguntas de Repaso

1. **Que campos esenciales debe tener un ticket de alerta?**
2. **Cual es la diferencia entre playbook y runbook?**
3. **Por que es importante documentar en tiempo real durante un incidente?**

