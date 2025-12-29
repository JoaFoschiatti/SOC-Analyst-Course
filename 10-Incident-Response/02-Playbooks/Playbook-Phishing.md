---
created: 2025-01-01
type: lesson
module: 10-Incident-Response
lesson: 7
status: not-started
difficulty: intermediate
tags:
  - playbook
  - phishing
  - email
  - incident-response
---

# Playbook: Phishing

## Resumen

> [!abstract] En una frase
> Procedimiento estandar para investigar y responder a emails de phishing reportados o detectados.

---

## Metadata

```
Tipo: Phishing Email
Severidad Default: Media (ajustar segun hallazgos)
Tiempo Estimado: 15-60 minutos
Owner: SOC Team
Version: 1.0
```

---

## Flujo General

```
┌─────────────┐
│   REPORTE   │
│  RECIBIDO   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  OBTENER    │
│   EMAIL     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  ANALIZAR   │
│   HEADERS   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  ANALIZAR   │
│    IOCs     │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────┐
│     USUARIO INTERACTUO?         │
├────────────┬────────────────────┤
│    SI      │        NO          │
│     ▼      │         ▼          │
│ CONTENER   │   BLOQUEAR IOCs    │
│ INVESTIGAR │   CERRAR TICKET    │
└────────────┴────────────────────┘
```

---

## Fase 1: Recepcion

```
□ 1.1 Registrar ticket con informacion inicial
      - Quien reporto
      - Fecha/hora del email
      - Asunto del email
      - Urgencia reportada

□ 1.2 Agradecer al usuario que reporto
      (fomenta futuros reportes)

□ 1.3 Solicitar email original si no incluido
      - Formato .eml o .msg preferido
      - Forward pierde headers
```

---

## Fase 2: Obtener Email Original

```
□ 2.1 Si usuario tiene email:
      - Exportar como .eml/.msg
      - O usar "View Source" / "Show Original"

□ 2.2 Si necesitas buscarlo:
      - Email gateway logs
      - O365/Google Admin console
      - SIEM (si ingesta email logs)

□ 2.3 Guardar copia del email original
      - Para evidencia
      - Para analisis posterior
```

---

## Fase 3: Analisis de Headers

```
□ 3.1 Extraer headers completos
      Herramientas: MXToolbox, Google Header Analyzer

□ 3.2 Verificar campos clave:

      From: (display name vs real address)
      ┌─────────────────────────────────────────┐
      │ "Microsoft Support" <hacker@evil.com>  │
      │         ↑ fake           ↑ real        │
      └─────────────────────────────────────────┘

      Return-Path: (donde van replies)
      Received: (ruta del email, de abajo a arriba)
      X-Originating-IP: (IP del sender)

□ 3.3 Verificar autenticacion:
      - SPF: Pass/Fail
      - DKIM: Pass/Fail
      - DMARC: Pass/Fail

      Si todos fallan → alta probabilidad phishing
```

---

## Fase 4: Analisis de Contenido

### URLs

```
□ 4.1 Extraer todas las URLs (visibles y ocultas)
      - Hover sobre links
      - View source para URLs ocultas

□ 4.2 Analizar cada URL:
      - urlscan.io (submit scan)
      - VirusTotal (URL check)
      - Verificar dominio en WHOIS
      - Fecha de registro reciente? → sospechoso

□ 4.3 Documentar:
      - URL completa
      - Dominio
      - Resultado de analisis
      - Clasificacion (malicioso/sospechoso/limpio)
```

### Attachments

```
□ 4.4 Extraer attachments SIN ABRIR

□ 4.5 Calcular hash:
      - SHA256 del archivo

□ 4.6 Verificar hash en:
      - VirusTotal
      - Hybrid Analysis
      - Any.Run

□ 4.7 Si no hay resultados, analizar en sandbox:
      - Subir a sandbox (cuidado con datos sensibles)
      - Observar comportamiento

□ 4.8 Documentar resultados
```

---

## Fase 5: Determinar Impacto

```
□ 5.1 Buscar en logs si email fue entregado a otros:
      - Email gateway: destinatarios
      - Mismo Message-ID

□ 5.2 Determinar interaccion:

      PREGUNTA: El usuario interactuo con el email?

      ┌─────────────────────────────────────────┐
      │ a) Solo leyo → Continuar monitoreo      │
      │ b) Clickeo link → Verificar navegacion  │
      │ c) Abrio attachment → ESCALAR           │
      │ d) Ingreso credenciales → ESCALAR       │
      └─────────────────────────────────────────┘

□ 5.3 Si hubo click, verificar en proxy logs:
      - Usuario accedio a URL maliciosa?
      - Hubo download?
```

---

## Fase 6: Contencion (si necesario)

```
Si usuario clickeo/abrio:

□ 6.1 Contactar usuario inmediatamente
      - Que hizo exactamente?
      - Ingreso credenciales?
      - Descargo algo?

□ 6.2 Si ingreso credenciales:
      - Forzar reset de password AHORA
      - Revocar sesiones activas
      - Habilitar MFA si no tiene
      - Revisar actividad reciente de cuenta

□ 6.3 Si descargo/ejecuto archivo:
      - Aislar endpoint via EDR
      - Escalar a → [[Playbook-Malware]]

□ 6.4 Bloquear IOCs:
      - Agregar sender a blocklist
      - Bloquear URLs en proxy
      - Bloquear dominio en DNS
```

---

## Fase 7: Remediacion

```
□ 7.1 Remover email de todos los buzones:
      O365: Search-Mailbox -DeleteContent
      Google: Admin console bulk delete

□ 7.2 Notificar a todos los destinatarios:
      - Email fue phishing
      - No clickear si no lo hicieron
      - Reportar si interactuaron

□ 7.3 Actualizar filtros:
      - Agregar regla en email gateway
      - Bloquear sender domain
      - Agregar a threat intel
```

---

## Fase 8: Documentacion y Cierre

```
□ 8.1 Documentar en ticket:
      - Timeline completo
      - IOCs encontrados
      - Usuarios afectados
      - Acciones tomadas

□ 8.2 Actualizar IOC database:
      - Sender addresses
      - URLs
      - File hashes
      - Dominios

□ 8.3 Clasificar incidente:
      - Phishing bloqueado (sin impacto)
      - Phishing con click (impacto menor)
      - Phishing con credential theft (impacto mayor)
      - Phishing con malware → otro playbook

□ 8.4 Cerrar ticket con resumen
```

---

## IOCs a Documentar

```
Email:
- Sender address
- Reply-to address
- Subject line
- X-Originating-IP

URLs:
- Full URL
- Domain
- IP de hosting

Attachments:
- Filename
- SHA256 hash
- File type

Infrastructure:
- C2 domains/IPs (si aplica)
```

---

## Criterios de Escalacion

```
Escalar a Tier 2 / IR si:
□ Multiples usuarios afectados
□ Ejecutivos targetados (BEC)
□ Credenciales confirmadas robadas
□ Malware ejecutado
□ Evidencia de APT/targeted attack
□ Data exfiltration sospechada
```

---

## Comandos Utiles

```powershell
# O365 - Buscar email por subject
Get-MessageTrace -SenderAddress "bad@evil.com" -StartDate (Get-Date).AddDays(-7) -EndDate (Get-Date)

# O365 - Eliminar de todos los buzones
Search-Mailbox -Identity "All Users" -SearchQuery 'Subject:"Urgent Invoice"' -DeleteContent

# Extraer URLs de archivo
strings suspicious.html | grep -E "https?://"
```

---

## Preguntas de Repaso

1. **Que verificas primero en los headers?**
2. **Que haces si el usuario ingreso credenciales?**
3. **Cuando escalas un phishing a Tier 2?**
