---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - phishing
  - social-engineering
---

# Phishing

## Resumen

> [!abstract] En una frase
> Phishing es un ataque de ingenieria social donde el atacante se hace pasar por una entidad legitima para robar credenciales, datos o instalar malware.

---

## Tipos de Phishing

### Email Phishing (Masivo)

```
Caracteristicas:
- Enviado a miles de personas
- Mensaje generico
- "Estimado cliente"
- Bajo esfuerzo por victima

Objetivo: Numeros - si 0.1% cae, es exitoso
```

### Spear Phishing

```
Caracteristicas:
- Dirigido a persona especifica
- Investigacion previa de la victima
- Menciona nombre, empresa, proyecto
- Alto esfuerzo, alto impacto

Objetivo: Acceso a organizacion especifica
```

### Whaling

```
Caracteristicas:
- Spear phishing a ejecutivos
- CEO, CFO, directores
- Temas de alto nivel (M&A, legal)

Objetivo: Transferencias, datos estrategicos
```

### Clone Phishing

```
Caracteristicas:
- Copia de email legitimo recibido antes
- Reemplaza links/attachments
- "Version actualizada del documento"

Objetivo: Explotar confianza en email previo
```

### Vishing (Voice Phishing)

```
Llamada telefonica suplantando:
- Banco
- Soporte tecnico
- Gobierno (IRS, AFIP)

Objetivo: Datos, acceso remoto, dinero
```

### Smishing (SMS Phishing)

```
SMS con link malicioso:
"Su paquete esta retenido, confirme: bit.ly/xxx"
"Banco: Movimiento sospechoso, verifique: xxx"

Objetivo: Robo de credenciales moviles
```

---

## Anatomia de un Phishing Email

```
┌─────────────────────────────────────────────────────────────┐
│ From: security@micros0ft-support.com        [Typosquatting]│
│ To: usuario@empresa.com                                     │
│ Subject: Urgent: Your account will be suspended             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Dear Customer,                        [Generico]            │
│                                                             │
│ We detected unusual activity in your account.               │
│ If you don't verify your identity within 24 hours,          │
│ your account will be permanently suspended.   [Urgencia]    │
│                                                             │
│ Click here to verify: [Login Now]                           │
│                       ↓                                     │
│   Muestra: https://microsoft.com/security                   │
│   Real:    https://evil.com/steal-creds     [Link falso]   │
│                                                             │
│ Microsoft Security Team                                     │
│ [Logo de Microsoft copiado]            [Branding falso]    │
└─────────────────────────────────────────────────────────────┘
```

---

## Indicadores de Phishing

### En el Remitente

```
✓ Dominio similar pero diferente (micros0ft.com)
✓ Dominio no relacionado (microsoft@gmail.com)
✓ Display name vs email real diferente
✓ Reply-to diferente de From
```

### En el Contenido

```
✓ Urgencia artificial ("24 horas", "inmediatamente")
✓ Amenazas ("su cuenta sera suspendida")
✓ Errores gramaticales/ortograficos
✓ Saludo generico ("Estimado usuario")
✓ Solicitud de datos sensibles
✓ Demasiado bueno para ser verdad
```

### En los Links

```
✓ URL diferente de texto mostrado
✓ Dominios typosquatting
✓ URLs acortadas (bit.ly, tinyurl)
✓ HTTP en vez de HTTPS
✓ Subdominio engañoso (microsoft.evil.com)
```

### En los Adjuntos

```
✓ Extensiones dobles (.pdf.exe)
✓ Macros en documentos Office
✓ Archivos comprimidos con password
✓ Nombres urgentes ("factura_urgente.doc")
```

---

## Herramientas de Analisis

### Analizar Headers

```bash
# Ver headers completos en cliente de email
# Outlook: Archivo → Propiedades
# Gmail: Mostrar original

# Headers importantes:
Received: (cadena de servidores)
Return-Path: (donde van bounces)
Reply-To: (puede diferir de From)
X-Originating-IP: (IP del remitente)
Authentication-Results: (SPF, DKIM, DMARC)
```

### Analizar URLs

```bash
# VirusTotal
https://www.virustotal.com/gui/home/url

# URLScan.io (screenshot sin visitar)
https://urlscan.io

# Expandir URLs cortas
https://checkshorturl.com
curl -sIL https://bit.ly/xxx | grep -i location
```

### Analizar Adjuntos

```bash
# Hash y VirusTotal
sha256sum archivo.doc
# Buscar hash en virustotal.com

# Sandbox online
https://app.any.run
https://hybrid-analysis.com
```

---

## Phishing Pages

### Caracteristicas de Sitio Falso

```
✓ Dominio similar (paypa1.com, micr0soft.com)
✓ Certificado DV (facil de obtener)
✓ Solo pagina de login (nada mas funciona)
✓ Redirecciona al sitio real despues de robar creds
✓ Kit de phishing reutilizable
```

### Detectar

```bash
# Whois del dominio
whois evil-login.com
# Registrado hace dias = sospechoso

# Certificate Transparency
https://crt.sh/?q=%.paypal.com
# Ver certificados similares recientes
```

---

## Relevancia SOC

### Flujo de Analisis

```
1. Usuario reporta email sospechoso
2. Examinar headers (remitente real)
3. Analizar URLs (sin hacer click)
4. Analizar adjuntos en sandbox
5. Verificar si otros usuarios recibieron
6. Bloquear IOCs
7. Comunicar a afectados
```

### IOCs a Extraer

```
✓ Dominio/IP del remitente
✓ URLs en el email
✓ Dominio de phishing page
✓ Hashes de adjuntos
✓ Subject lines para buscar mas
```

### Acciones de Respuesta

```
Inmediato:
- Bloquear remitente/dominio
- Bloquear URLs en proxy
- Alertar usuarios

Si alguien hizo click:
- Reset de password
- Revisar actividad de cuenta
- Scan de endpoint

Si hay compromiso:
- Contener cuenta
- Investigar lateral movement
- IR completo
```

### MITRE ATT&CK

```
Tactic: Initial Access
Technique: T1566 - Phishing
  T1566.001 - Spearphishing Attachment
  T1566.002 - Spearphishing Link
  T1566.003 - Spearphishing via Service
```

---

## Preguntas de Repaso

1. **Que diferencia phishing de spear phishing?**
2. **Cuales son 3 indicadores de email phishing?**
3. **Como analizas una URL sospechosa sin hacer click?**

