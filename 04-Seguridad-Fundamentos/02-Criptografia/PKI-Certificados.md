---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 9
status: not-started
difficulty: beginner
tags:
  - concepto
  - criptografia
  - pki
  - certificados
---

# PKI y Certificados Digitales

## Resumen

> [!abstract] En una frase
> PKI (Public Key Infrastructure) es el sistema que gestiona certificados digitales, permitiendo verificar la identidad de servidores, usuarios y organizaciones en Internet.

---

## El Problema de Confianza

```
Sin PKI:
Alice → "Soy el banco, aqui mi clave publica"
        ¿Como sabe Alice que realmente es el banco?

Con PKI:
Alice → Banco presenta certificado firmado por CA
        Alice confia en CA → Confia en certificado → Confia en banco
```

---

## Componentes de PKI

### Certificate Authority (CA)

Entidad de confianza que emite certificados.

```
Root CA (offline, muy protegida)
    │
    ├── Intermediate CA 1
    │       └── Emite certificados a sitios
    │
    └── Intermediate CA 2
            └── Emite certificados a sitios
```

### Certificado Digital

Documento electronico que vincula clave publica con identidad.

```
┌─────────────────────────────────────────┐
│           CERTIFICADO X.509             │
├─────────────────────────────────────────┤
│ Version: 3                              │
│ Serial Number: 12345                    │
│ Subject: CN=www.banco.com               │
│ Issuer: CN=DigiCert CA                  │
│ Valid From: 2025-01-01                  │
│ Valid To: 2026-01-01                    │
│ Public Key: [clave publica del servidor]│
│ Signature Algorithm: SHA256-RSA         │
│ Signature: [firma de la CA]             │
│ Extensions:                             │
│   - Subject Alternative Names           │
│   - Key Usage                           │
└─────────────────────────────────────────┘
```

### Certificate Revocation

Cuando un certificado se compromete:

- **CRL** (Certificate Revocation List): Lista de certificados revocados
- **OCSP** (Online Certificate Status Protocol): Consulta en tiempo real

---

## Cadena de Confianza

```
       ┌─────────────────┐
       │    ROOT CA      │  ← Pre-instalada en OS/browser
       │  (Self-signed)  │
       └────────┬────────┘
                │ firma
       ┌────────▼────────┐
       │ INTERMEDIATE CA │  ← Firmada por Root
       └────────┬────────┘
                │ firma
       ┌────────▼────────┐
       │  END ENTITY     │  ← Certificado del servidor
       │ (www.banco.com) │
       └─────────────────┘

Verificacion:
1. Browser recibe certificado del servidor
2. Verifica firma del Intermediate
3. Verifica firma del Root
4. Root esta en trust store → CONFIABLE
```

---

## Tipos de Certificados

### Por Validacion

| Tipo | Validacion | Indicador |
|------|------------|-----------|
| **DV** (Domain) | Solo control del dominio | Candado verde |
| **OV** (Organization) | Dominio + organizacion | Candado + info org |
| **EV** (Extended) | Validacion exhaustiva | Barra verde (antes) |

### Por Uso

| Tipo | Uso |
|------|-----|
| **SSL/TLS** | Servidores web (HTTPS) |
| **Code Signing** | Firmar software |
| **Email (S/MIME)** | Cifrar/firmar emails |
| **Client** | Autenticar usuarios |
| **Wildcard** | *.dominio.com |
| **SAN** | Multiples dominios |

---

## Comandos Utiles

### Ver Certificado de Sitio

```bash
# OpenSSL
openssl s_client -connect google.com:443 -servername google.com 2>/dev/null | openssl x509 -text -noout

# Solo fechas
openssl s_client -connect google.com:443 2>/dev/null | openssl x509 -dates -noout

# Cadena completa
openssl s_client -connect google.com:443 -showcerts
```

### Ver Certificado Local

```bash
# Ver detalles
openssl x509 -in certificado.pem -text -noout

# Ver fechas
openssl x509 -in certificado.pem -dates -noout

# Ver subject
openssl x509 -in certificado.pem -subject -noout

# Verificar certificado
openssl verify -CAfile ca-bundle.pem certificado.pem
```

### Verificar Configuracion TLS

```bash
# Protocolos soportados
nmap --script ssl-enum-ciphers -p 443 google.com

# testssl.sh
./testssl.sh https://google.com
```

### PowerShell

```powershell
# Ver certificados del sistema
Get-ChildItem Cert:\LocalMachine\Root

# Ver certificado de sitio
$uri = "https://google.com"
$req = [Net.HttpWebRequest]::Create($uri)
$req.GetResponse() | Out-Null
$req.ServicePoint.Certificate
```

---

## Problemas Comunes

### Certificado Expirado

```
Error: NET::ERR_CERT_DATE_INVALID

Causa: Valid To < fecha actual
Solucion: Renovar certificado
```

### Certificado Self-Signed

```
Error: NET::ERR_CERT_AUTHORITY_INVALID

Causa: No firmado por CA confiable
Riesgo: No hay garantia de identidad
```

### Nombre no Coincide

```
Error: NET::ERR_CERT_COMMON_NAME_INVALID

Causa: Subject/SAN no incluye dominio visitado
Ejemplo: Certificado para www.banco.com, pero accedes a banco.com
```

### Cadena Incompleta

```
Error: ERR_CERT_AUTHORITY_INVALID

Causa: Servidor no envia intermediate CAs
Solucion: Configurar servidor para enviar cadena completa
```

---

## Relevancia SOC

### Monitorear Certificados

```bash
# Script para verificar expiracion
domain="ejemplo.com"
expiry=$(echo | openssl s_client -connect $domain:443 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)
echo "$domain expira: $expiry"
```

### Detectar Certificados Sospechosos

```
✓ Certificados self-signed en produccion
✓ Certificados proximos a expirar
✓ Certificados DV para sitios de banca
✓ Certificados emitidos por CAs desconocidas
✓ Cambios inesperados de certificado
```

### Certificate Transparency

Logs publicos de todos los certificados emitidos:

```
https://crt.sh/?q=%.ejemplo.com

Uso: Encontrar subdominios, detectar certificados fraudulentos
```

### Indicadores de Phishing

```
✓ Certificado valido pero dominio similar (paypa1.com)
✓ Certificado DV (facil de obtener)
✓ Certificado recien emitido
✓ Let's Encrypt en sitio que deberia tener EV
```

### Analisis de Trafico

```
TLS intercept proxies:
- Generan certificados on-the-fly
- Firmados por CA corporativa
- Usuarios ven "seguro" pero trafico es inspeccionado

Detectar: CA inusual en certificados vistos
```

---

## Let's Encrypt

CA gratuita y automatizada:

```bash
# Certbot (ACME client)
certbot certonly --webroot -w /var/www/html -d ejemplo.com

# Auto-renovacion
certbot renew --dry-run

# Valido por 90 dias
# Renovacion automatica recomendada
```

---

## Preguntas de Repaso

1. **Que contiene un certificado digital?**
2. **Cual es la diferencia entre DV, OV y EV?**
3. **Como verificas que un certificado no ha expirado?**

