---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 8
status: not-started
difficulty: beginner
tags:
  - concepto
  - criptografia
  - asimetrico
  - rsa
---

# Cifrado Asimetrico

## Resumen

> [!abstract] En una frase
> El cifrado asimetrico usa un par de claves matematicamente relacionadas (publica y privada), permitiendo cifrado seguro sin compartir una clave secreta.

---

## Concepto

### Par de Claves

```
┌────────────────────────────────────────────────────┐
│                   KEY PAIR                          │
│                                                     │
│   ┌──────────────┐        ┌──────────────┐         │
│   │ PUBLIC KEY   │   ↔    │ PRIVATE KEY  │         │
│   │  🔓 (abierto)│        │  🔐 (secreto)│         │
│   └──────────────┘        └──────────────┘         │
│                                                     │
│   - Compartir con todos   - NUNCA compartir        │
│   - Cifrar mensajes       - Descifrar mensajes     │
│   - Verificar firmas      - Crear firmas           │
└────────────────────────────────────────────────────┘
```

### Relacion Matematica

```
Lo cifrado con clave publica → Solo descifra con privada
Lo firmado con clave privada → Solo verifica con publica
```

---

## Usos Principales

### 1. Cifrado (Confidencialidad)

```
Alice quiere enviar mensaje secreto a Bob:

1. Alice obtiene clave PUBLICA de Bob
2. Alice cifra mensaje con clave publica de Bob
3. Solo Bob (con su clave PRIVADA) puede descifrar

           Bob's Public Key
                 ↓
Alice: "Hola" → [ENCRYPT] → "X7k9Lm..."
                                  ↓
                            Bob's Private Key
                                  ↓
                         Bob: "Hola"
```

### 2. Firma Digital (Autenticidad + Integridad)

```
Alice quiere firmar un documento:

1. Alice crea hash del documento
2. Alice cifra hash con su clave PRIVADA = firma
3. Cualquiera puede verificar con clave PUBLICA de Alice

Documento → [HASH] → Hash
                       ↓
              Alice's Private Key
                       ↓
                   [SIGN]
                       ↓
                    Firma

Verificar:
Firma → [VERIFY con Alice's Public] → Hash original
Documento → [HASH] → Hash calculado
Si iguales → ✓ Firmado por Alice, no modificado
```

### 3. Key Exchange

```
Alice y Bob quieren establecer clave simetrica:

1. Cada uno genera par de claves (o usa Diffie-Hellman)
2. Intercambian claves publicas
3. Derivan clave simetrica compartida
4. Usan clave simetrica para comunicacion (mas rapido)
```

---

## Algoritmos Principales

### RSA

```
Basado en: Dificultad de factorizar numeros grandes

Tamaños:
- 2048 bits (minimo actual)
- 3072 bits (recomendado)
- 4096 bits (mayor seguridad)

Usos: Cifrado, firmas, key exchange
```

### ECC (Elliptic Curve Cryptography)

```
Basado en: Curvas elipticas

Ventaja: Misma seguridad con claves mas cortas

Equivalencia:
- ECC 256-bit ≈ RSA 3072-bit
- ECC 384-bit ≈ RSA 7680-bit

Ejemplos: ECDSA, ECDH, Ed25519
```

### Diffie-Hellman

```
Para: Key exchange (no cifrado ni firmas)

Permite acordar clave compartida sobre canal inseguro
Variantes: DH clasico, ECDH (curvas elipticas)
```

---

## Generacion de Claves

### OpenSSL - RSA

```bash
# Generar clave privada (4096 bits)
openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:4096

# Extraer clave publica
openssl rsa -in private.pem -pubout -out public.pem

# Ver contenido
openssl rsa -in private.pem -text -noout
```

### OpenSSL - ECC

```bash
# Generar clave privada (P-256)
openssl ecparam -genkey -name prime256v1 -out private.pem

# Extraer clave publica
openssl ec -in private.pem -pubout -out public.pem
```

### SSH Keys

```bash
# RSA (clasico)
ssh-keygen -t rsa -b 4096

# Ed25519 (moderno, recomendado)
ssh-keygen -t ed25519

# Resultado:
# ~/.ssh/id_ed25519      (privada)
# ~/.ssh/id_ed25519.pub  (publica)
```

### GPG

```bash
# Generar par de claves
gpg --full-generate-key

# Listar claves
gpg --list-keys
gpg --list-secret-keys
```

---

## Uso Practico

### Cifrar Mensaje con GPG

```bash
# Importar clave publica del destinatario
gpg --import bob_public.key

# Cifrar para Bob
gpg --encrypt --recipient bob@email.com mensaje.txt
# Genera mensaje.txt.gpg

# Bob descifra con su clave privada
gpg --decrypt mensaje.txt.gpg
```

### Firmar Archivo

```bash
# Firmar
gpg --sign --armor documento.pdf
# Genera documento.pdf.asc (firmado)

# Verificar firma
gpg --verify documento.pdf.asc
```

### Python (cryptography)

```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

# Generar par de claves
private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048
)
public_key = private_key.public_key()

# Cifrar
message = b"Mensaje secreto"
ciphertext = public_key.encrypt(
    message,
    padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),
        algorithm=hashes.SHA256(),
        label=None
    )
)

# Descifrar
plaintext = private_key.decrypt(ciphertext, ...)
```

---

## En TLS/HTTPS

```
1. Cliente conecta a servidor
2. Servidor envia certificado (contiene clave publica)
3. Cliente verifica certificado
4. Cliente genera clave de sesion
5. Cliente cifra clave de sesion con publica del servidor
6. Servidor descifra con su privada
7. Ambos usan clave de sesion (simetrica) para comunicacion
```

---

## Relevancia SOC

### Verificar Certificados

```bash
# Ver certificado de sitio
openssl s_client -connect google.com:443 -servername google.com | openssl x509 -text

# Verificar cadena de confianza
openssl verify -CAfile ca-bundle.crt certificate.pem
```

### Detectar Problemas

```
✓ Certificados expirados
✓ Certificados auto-firmados en produccion
✓ Claves RSA < 2048 bits
✓ Algoritmos debiles (SHA-1 en firmas)
✓ Claves privadas expuestas
```

### SSH Key Management

```bash
# Ver fingerprint de clave
ssh-keygen -lf /path/to/key.pub

# Buscar claves en sistema
find /home -name "*.pub" -o -name "id_*" 2>/dev/null
```

### Analisis de Malware

```
Ransomware usa asimetrico para:
- Proteger claves de cifrado
- Solo atacante puede descifrar

Si encuentras RSA public key en malware:
- La private key la tiene el atacante
- Victima no puede recuperar sin pagar
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre clave publica y privada?**
2. **Por que ECC puede usar claves mas cortas que RSA?**
3. **Como se usa asimetrico + simetrico en TLS?**

