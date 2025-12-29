---
created: 2025-01-01
type: lab
level: 2
lab-number: 19
estimated-time: 60min
status: not-started
tags:
  - lab
  - phishing
  - email
  - analisis
---

# Lab 019: Analisis Avanzado de Phishing

## Objetivo

Realizar analisis completo de emails de phishing incluyendo headers, URLs y attachments.

---

## Prerequisitos

- Email client o archivo .eml/.msg
- Acceso a herramientas online (urlscan, VT)
- VM aislada para attachments

---

## Parte 1: Obtener Email de Practica

### Fuentes

```
PhishTank:
- phishtank.com (URLs de phishing)

Phishing Email Samples:
- github.com search "phishing samples"

Tu organizacion:
- Emails reportados por usuarios
```

### Estructura de Email

```
Headers → Metadatos del email
Body → Contenido visible
Attachments → Archivos adjuntos
```

---

## Parte 2: Analisis de Headers

### Ejercicio 2.1: Ver headers completos

```
Outlook: Abrir email → File → Properties → Internet Headers
Gmail: Open email → Three dots → Show original
```

### Ejercicio 2.2: Headers criticos

```
Return-Path: <sender@domain.com>
Received: from mail.attacker.com (1.2.3.4)
        by mail.victim.com (5.6.7.8)
Received: from [internal] by mail.attacker.com
From: "Trusted Name" <fake@spoofed.com>
Reply-To: attacker@evil.com
To: victim@company.com
Subject: Urgent: Your account
Date: Mon, 1 Jan 2024 10:00:00 +0000
Message-ID: <unique@id>
MIME-Version: 1.0
Content-Type: multipart/mixed;
X-Mailer: Evil Mailer 1.0
```

### Ejercicio 2.3: Trazar ruta del email

```
Received headers (leer de abajo hacia arriba):
1. Origen del email
2. Servidores intermedios
3. Servidor de destino

Verificar:
- IPs reales vs declaradas
- Dominios en From vs Received
- Timestamps consistentes
```

### Tarea

1. Extrae todos los Received headers
2. Identifica la IP origen real
3. Compara From con Return-Path

---

## Parte 3: Verificacion de Autenticacion

### Ejercicio 3.1: SPF (Sender Policy Framework)

```
Header: Received-SPF: pass/fail/softfail/neutral

Verificar manualmente:
dig TXT domain.com | grep spf

Resultado:
v=spf1 include:_spf.google.com ~all
```

### Ejercicio 3.2: DKIM (DomainKeys)

```
Header: DKIM-Signature: v=1; d=domain.com; s=selector; ...

Authentication-Results:
    dkim=pass header.d=domain.com

Verificar:
- d= coincide con From domain?
- Resultado pass o fail?
```

### Ejercicio 3.3: DMARC

```
Header: Authentication-Results: dmarc=pass/fail

Verificar policy:
dig TXT _dmarc.domain.com
```

### Tarea

1. Verifica SPF del email
2. Verifica DKIM signature
3. El email pasa autenticacion?

---

## Parte 4: Analisis del Cuerpo

### Ejercicio 4.1: Indicadores visuales

```
Buscar:
□ Urgencia excesiva ("Act now!", "Account suspended")
□ Errores gramaticales/ortograficos
□ Logos de baja calidad
□ Saludos genericos ("Dear Customer")
□ Inconsistencias de formato
□ Footer incorrecto o faltante
```

### Ejercicio 4.2: HTML vs Text

```
Ver source HTML:
- Links ocultos
- Tracking pixels
- Redirects

Buscar:
<a href="http://evil.com">http://legitimate.com</a>
<img src="http://tracker.com/pixel.gif" width="1" height="1">
```

### Tarea

1. Lista todos los indicadores sospechosos
2. Compara texto visible vs HTML
3. Hay tracking pixels?

---

## Parte 5: Analisis de URLs

### Ejercicio 5.1: Extraer URLs

```python
# Regex para URLs
import re
urls = re.findall(r'https?://[^\s<>"{}|\\^`\[\]]+', email_body)
```

### Ejercicio 5.2: Analizar cada URL

```
Para cada URL verificar:

1. Dominio real
   - Hover para ver destino real
   - Expandir shortened URLs (unshorten.it)

2. Typosquatting
   - microsoft.com vs micros0ft.com
   - google.com vs googIe.com (I vs l)

3. Subdomain tricks
   - login.microsoft.com.evil.com
   - microsoft.com.phishing.xyz

4. Path manipulation
   - evil.com/microsoft.com/login
```

### Ejercicio 5.3: Verificacion online

```
1. VirusTotal: virustotal.com
   - Pegar URL
   - Ver detecciones

2. URLScan: urlscan.io
   - Submit URL
   - Ver screenshot sin visitar
   - Ver redirects

3. PhishTank: phishtank.com
   - Verificar si ya reportado

4. Google Safe Browsing
   - transparencyreport.google.com/safe-browsing
```

### Tarea

1. Lista todas las URLs del email
2. Verifica cada una en VirusTotal
3. Usa urlscan para ver destino real

---

## Parte 6: Analisis de Attachments

### Ejercicio 6.1: Tipos peligrosos

```
Alto riesgo:
- .exe, .dll, .scr (ejecutables)
- .js, .vbs, .ps1 (scripts)
- .doc/.docm, .xls/.xlsm (macros)
- .pdf (puede tener scripts)
- .zip, .rar (oculta contenido)
- .iso, .img (bypass de Mark of the Web)
- .html, .hta (puede ejecutar codigo)

Tecnicas de evasion:
- Doble extension: document.pdf.exe
- Extension oculta: document.pdf         .exe
- Caracteres unicode: document.fdp (reversed)
```

### Ejercicio 6.2: Analisis seguro

```
⚠️ NUNCA abrir en sistema real

1. Calcular hash sin abrir
   certutil -hashfile attachment.exe SHA256

2. Buscar hash en VirusTotal
   - Ya conocido?
   - Detecciones?

3. Submit a sandbox
   - Any.Run
   - Hybrid Analysis
   - Joe Sandbox
```

### Ejercicio 6.3: Analisis de documentos Office

```
Herramientas:
- olevba (oletools): Extrae VBA macros
- oleobj: Extrae OLE objects

Comandos:
olevba suspicious.docm
oleobj suspicious.docm
```

### Tarea

1. Identifica tipo de attachment
2. Calcula y busca hash en VT
3. Si es documento, extrae macros

---

## Parte 7: Documentar Hallazgos

### Template de Reporte

```markdown
# Phishing Email Analysis Report

## Email Metadata
- **Date Received**: [date]
- **From (Display)**: [name]
- **From (Address)**: [email]
- **Reply-To**: [email]
- **Subject**: [subject]
- **Message-ID**: [id]

## Authentication
| Check | Result | Details |
|-------|--------|---------|
| SPF | Pass/Fail | [details] |
| DKIM | Pass/Fail | [details] |
| DMARC | Pass/Fail | [details] |

## Origin Analysis
- **Sending IP**: [ip]
- **Sending Server**: [server]
- **Geolocation**: [country/city]
- **IP Reputation**: [clean/malicious]

## Body Analysis
### Indicators Found
- [x] Urgency language
- [x] Generic greeting
- [ ] Grammar errors
- [x] Suspicious links

### URLs Extracted
| URL | Reputation | Verdict |
|-----|------------|---------|
| http://evil.com/login | VT: 10/90 | Malicious |

## Attachment Analysis
- **Filename**: invoice.xlsm
- **Type**: Excel with macros
- **Size**: 45KB
- **SHA256**: abc123...
- **VT Detection**: 15/60

## IOCs
### Network
- Domain: evil.com
- IP: 1.2.3.4
- URL: http://evil.com/phish

### Email
- Sender: attacker@evil.com
- Subject pattern: "Urgent Invoice"

### Files
- Filename: invoice.xlsm
- SHA256: [hash]

## Verdict
**MALICIOUS** - Phishing email targeting credentials

## Recommended Actions
1. Block sender domain
2. Block URLs
3. Search for similar emails
4. Alert potential victims
```

---

## Ejercicio Final: Analisis Completo

### Scenario

Usuario reporta email sospechoso de "IT Support" pidiendo verificar credenciales.

```
Analiza:
1. Headers (autenticacion, origen)
2. Body (indicadores, URLs)
3. Attachments (si hay)
4. Crea reporte completo
5. Extrae IOCs
6. Recomienda acciones
```

---

## Verificacion

Responde:
1. Que header muestra el servidor origen real?
2. Como detectas typosquatting?
3. Que es DKIM y que valida?
4. Por que es peligroso un archivo .xlsm?

---

## Herramientas Utiles

```
Online:
- MXToolbox Header Analyzer
- VirusTotal
- URLScan.io
- PhishTank
- Any.Run

Offline:
- oletools (olevba, oleobj)
- Didier Stevens tools
- PhishTool
```
