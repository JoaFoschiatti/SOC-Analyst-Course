---
created: 2025-01-01
completed:
type: lab
module: 05-Tipos-Ataques
lab_number: 012
status: not-started
difficulty: beginner
time_estimate: 1.5h
actual_time:
platform: Multiple
tags:
  - lab
  - hands-on
  - phishing
  - email
---

# Lab 012: Analizar Email de Phishing

## Objetivo

> [!target] Objetivo Principal
> Aprender a analizar headers de email, identificar indicadores de phishing, y extraer IOCs de un email sospechoso.

---

## Prerequisitos

### Conocimientos Requeridos
- [ ] [[05-Tipos-Ataques/01-Social-Engineering/Phishing|Phishing]]
- [ ] [[02-Redes/04-Protocolos/DNS|DNS]]

### Herramientas Necesarias
- [ ] Navegador web
- [ ] Acceso a internet
- [ ] (Opcional) Cliente de email con opcion "View Source"

### Ambiente
- [ ] Tu computadora

---

## Escenario

Recibiste un reporte de un usuario que recibio un email sospechoso pidiendole que verifique su cuenta. Debes analizarlo y determinar si es phishing.

---

## Instrucciones

### Paso 1: Examinar el Email Visualmente

Revisa estos elementos sin hacer clic en nada:

**Checklist Visual**:
- [ ] Remitente - Parece legitimo?
- [ ] Asunto - Usa urgencia o miedo?
- [ ] Saludo - Es generico ("Dear Customer") o personalizado?
- [ ] Cuerpo - Hay errores gramaticales?
- [ ] Link - Hover sobre el link, a donde va realmente?
- [ ] Adjuntos - Hay archivos adjuntos?

### Paso 2: Analizar Headers del Email

#### Obtener Headers

**Gmail**: Abrir email > 3 puntos > "Show original"
**Outlook**: Archivo > Propiedades > Internet headers

#### Headers Importantes

```
From: <email del remitente>
Reply-To: <puede ser diferente de From>
Return-Path: <origen real>
Received: <cadena de servidores>
X-Originating-IP: <IP del remitente>
Authentication-Results: <SPF, DKIM, DMARC>
```

#### Analizar Cadena de "Received"

Los headers "Received" se leen de abajo hacia arriba:

```
Received: from mail.suspicious.com (1.2.3.4)
         by mail.google.com ...
Received: from origin-server.attacker.com (5.6.7.8)
         by mail.suspicious.com ...
```

### Paso 3: Verificar Autenticacion

Busca en "Authentication-Results":

```
spf=pass       ✓ El servidor esta autorizado
spf=fail       ✗ Spoofing probable

dkim=pass      ✓ Email no fue modificado
dkim=fail      ✗ Email fue alterado

dmarc=pass     ✓ Pasa politica del dominio
dmarc=fail     ✗ No cumple politica
```

### Paso 4: Analizar URLs

**Herramientas online** (NO hagas clic directamente):

1. **VirusTotal** - virustotal.com
   - Pega la URL (no visites)
   - Ve reportes de engines

2. **URLScan.io** - urlscan.io
   - Escanea URLs de forma segura
   - Muestra screenshot de la pagina

3. **PhishTank** - phishtank.org
   - Verifica si la URL esta reportada

### Paso 5: Analizar Adjuntos (si hay)

**NUNCA abras adjuntos sospechosos directamente**

1. Sube a VirusTotal para analisis
2. Verifica el hash del archivo
3. Revisa la extension real (puede ser disfrazada)

```
Sospechoso: invoice.pdf.exe
Real extension: .exe (ejecutable!)
```

### Paso 6: Documentar IOCs

Extrae todos los indicadores:

```
# Email
Sender: fake@suspicious-domain.com
Reply-To: attacker@gmail.com
Subject: "Urgent: Verify your account"

# IPs
Originating IP: 1.2.3.4

# URLs
Malicious URL: http://login.company-secure.tk/verify

# Dominios
Domain: company-secure.tk

# Hashes (si hay adjuntos)
MD5: abc123...
SHA256: def456...
```

---

## Ejercicio Practico

Analiza este email de ejemplo:

```
From: security@micr0soft.com
Reply-To: support@gmail.com
Subject: Urgent: Your account will be suspended!

Dear Valued Customer,

We have detected unusual activity on your Microsoft account.
Your account will be suspended in 24 hours unless you verify
your identity immediately.

Click here to verify: http://microsoft-secure-login.tk/verify

Best regards,
Microsoft Security Team
```

---

## Preguntas del Lab

### Pregunta 1

**Que indicadores de phishing encuentras en el email de ejemplo?**

**Mi respuesta:**

### Pregunta 2

**El dominio del remitente es legitimo? Como lo verificas?**

**Mi respuesta:**

### Pregunta 3

**Que deberia hacer el usuario que recibio este email?**

**Mi respuesta:**

### Pregunta 4

**Lista los IOCs que extraerias para bloquear:**

**Mi respuesta:**

---

## Hallazgos

### Red Flags Identificados

| Indicador | Encontrado |
|-----------|------------|
| Dominio sospechoso | |
| Urgencia artificial | |
| Errores gramaticales | |
| Link a dominio diferente | |
| Reply-To diferente de From | |
| Saludo generico | |

### IOCs Extraidos

| Tipo | Valor | Accion |
|------|-------|--------|
| Dominio | | Bloquear |
| IP | | Bloquear |
| URL | | Bloquear |
| Email | | Bloquear |

---

## Checklist de Analisis de Phishing

```
[ ] 1. Revisar visualmente sin hacer clic
[ ] 2. Verificar remitente y Reply-To
[ ] 3. Analizar headers completos
[ ] 4. Verificar SPF/DKIM/DMARC
[ ] 5. Analizar URLs en sandbox (URLScan, VT)
[ ] 6. Analizar adjuntos en sandbox (VT)
[ ] 7. Documentar todos los IOCs
[ ] 8. Reportar al usuario
[ ] 9. Bloquear IOCs en herramientas de seguridad
```

---

## Herramientas Utiles

| Herramienta | Uso | URL |
|-------------|-----|-----|
| VirusTotal | Analisis archivos/URLs | virustotal.com |
| URLScan.io | Analisis URLs | urlscan.io |
| MXToolbox | Verificar headers | mxtoolbox.com/EmailHeaders.aspx |
| PhishTank | Base datos phishing | phishtank.org |
| AbuseIPDB | Reputacion IPs | abuseipdb.com |

---

## Recursos

- [[Recursos/Cheatsheets/Phishing-Analysis|Cheatsheet: Phishing Analysis]]
- [[10-Incident-Response/02-Playbooks/Playbook-Phishing|Playbook: Phishing]]

---

## Siguiente Lab

Continua con: [[Lab-013-Analizar-Auth-Log|Lab 013: Analizar auth.log]]
