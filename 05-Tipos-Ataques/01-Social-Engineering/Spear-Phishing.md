---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - spear-phishing
  - apt
---

# Spear Phishing

## Resumen

> [!abstract] En una frase
> Spear phishing es un ataque de phishing altamente personalizado dirigido a una persona u organizacion especifica, usando informacion previa para aumentar credibilidad.

---

## Diferencia con Phishing Masivo

| Aspecto | Phishing Masivo | Spear Phishing |
|---------|-----------------|----------------|
| Objetivo | Miles de personas | Individuo/organizacion |
| Personalizacion | Generica | Alta (nombre, cargo, proyectos) |
| Investigacion | Ninguna | Extensa (OSINT) |
| Esfuerzo | Bajo | Alto |
| Tasa de exito | 0.1-1% | 10-30% |
| Usado por | Criminales comunes | APTs, criminales sofisticados |

---

## Proceso del Atacante

### 1. Reconocimiento (OSINT)

```
LinkedIn:
- Nombre completo y cargo
- Conexiones (reporta a quien)
- Publicaciones (proyectos actuales)
- Habilidades (tecnologias usadas)

Redes Sociales:
- Intereses personales
- Eventos asistidos
- Viajes

Sitio Web Empresa:
- Estructura organizacional
- Partners y clientes
- Noticias recientes

Otras fuentes:
- Presentaciones publicas
- GitHub (emails en commits)
- Breach databases
```

### 2. Construccion del Pretexto

```
Basado en recon:

"Hola Maria,

Soy Juan del equipo de TI. Segun veo trabajas en el
proyecto de migracion a Azure que mencionaste en LinkedIn.

Necesitamos que actualices tus credenciales para el nuevo
sistema. Puedes hacerlo en: portal-azure-empresa.com

Saludos,
Juan"

Credibilidad alta por:
- Nombre correcto
- Referencia a proyecto real
- Pretexto plausible
```

### 3. Entrega

```
Via mas comun: Email corporativo
Otras vias:
- LinkedIn InMail
- WhatsApp/SMS
- Llamada telefonica (vishing)
- Documento compartido (Drive, OneDrive)
```

### 4. Explotacion

```
Objetivos del spear phishing:

1. Credenciales
   └─ Phishing page personalizada

2. Malware
   └─ Documento con macro
   └─ Link a drive con ejecutable

3. BEC (Business Email Compromise)
   └─ Transferencia de fondos
   └─ Cambio de datos bancarios
```

---

## Business Email Compromise (BEC)

### Escenario Tipico

```
Atacante investiga:
- CEO: Juan Martinez
- CFO: Maria Garcia
- Emails: jmartinez@empresa.com, mgarcia@empresa.com

Email falsificado:
From: Juan Martinez <jmartinez@empresa-secure.com>
                              ↑ dominio similar
To: Maria Garcia <mgarcia@empresa.com>
Subject: Urgente - Transferencia confidencial

"Maria, necesito que hagas una transferencia de $50,000
al proveedor nuevo. Es confidencial por la adquisicion.
Adjunto datos bancarios. Hazlo hoy por favor."
```

### Variantes de BEC

| Tipo | Descripcion |
|------|-------------|
| CEO Fraud | Suplantar CEO para pedir transferencias |
| Invoice Fraud | Factura falsa de proveedor conocido |
| Account Compromise | Email real comprometido |
| Attorney Impersonation | Suplantar abogado/legal |
| Data Theft | Pedir datos de empleados (W2, nominas) |

---

## Indicadores Especificos

### Red Flags en Spear Phishing

```
✓ Remitente externo imitando interno
✓ Urgencia inusual de ejecutivo
✓ Solicitud de saltarse procedimientos
✓ Pedido de confidencialidad
✓ Datos bancarios nuevos
✓ Comunicacion fuera de canales normales
```

### Analisis de Headers

```
From: CEO Name <ceo@empresa.com>    ← Puede ser spoofed
Return-Path: <attacker@evil.com>     ← Revela origen real
Reply-To: <attacker@gmail.com>       ← A donde van respuestas

Authentication-Results:
  spf=fail                           ← No paso SPF
  dkim=fail                          ← No paso DKIM
  dmarc=fail                         ← No paso DMARC
```

---

## Protecciones

### Tecnicas

```
Email Security:
- SPF, DKIM, DMARC configurados
- Anti-spoofing rules
- External email banners
- Link/attachment sandboxing
- Lookalike domain detection

Proceso:
- Verificacion out-of-band para transferencias
- Multiples aprobadores para montos altos
- Confirmacion telefonica de cambios bancarios
```

### Humanas

```
Security Awareness:
- Entrenamiento especifico de BEC
- Simulaciones de spear phishing
- Cultura de verificar requests inusuales
- Canales para reportar sospechas
```

---

## Relevancia SOC

### Deteccion

```
Alertas utiles:
- Email de dominio lookalike
- Fallo de DMARC
- External sender with internal display name
- Email con keywords (wire transfer, urgent, confidential)
- Primer email de remitente desconocido a VIP
```

### Investigacion

```
1. Verificar legitimidad del remitente
   - Llamar por telefono a supuesto remitente
   - Verificar dominio (whois, edad)

2. Analizar email completo
   - Headers (spoofing?)
   - Links/attachments

3. Determinar alcance
   - Otros destinatarios?
   - Alguien respondio?
   - Alguien hizo click?

4. Contener
   - Bloquear remitente
   - Alertar potenciales victimas
   - Si hubo transferencia: contactar banco
```

### Metricas

```
- Emails de spear phishing detectados
- Tiempo de deteccion
- Usuarios que cayeron en simulaciones
- Usuarios que reportaron correctamente
- Perdidas financieras evitadas
```

### MITRE ATT&CK

```
T1566.001 - Spearphishing Attachment
T1566.002 - Spearphishing Link
T1566.003 - Spearphishing via Service

Pre-ATT&CK:
T1591 - Gather Victim Org Information
T1589 - Gather Victim Identity Information
```

---

## Caso Real: Crelan Bank (2016)

```
Ataque:
- BEC contra banco belga
- Emails suplantando CEO
- Multiples transferencias

Resultado:
- $75.8 millones robados
- CEO despedido
- Cambio de procedimientos

Leccion:
- Verificacion out-of-band es critica
- No hay "too urgent to verify"
```

---

## Preguntas de Repaso

1. **Que informacion busca un atacante en reconocimiento?**
2. **Que es BEC y como funciona?**
3. **Como verificas un pedido sospechoso de un ejecutivo?**

