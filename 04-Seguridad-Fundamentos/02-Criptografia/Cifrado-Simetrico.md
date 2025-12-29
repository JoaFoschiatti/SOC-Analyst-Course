---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 7
status: not-started
difficulty: beginner
tags:
  - concepto
  - criptografia
  - simetrico
  - aes
---

# Cifrado Simetrico

## Resumen

> [!abstract] En una frase
> El cifrado simetrico usa la misma clave para cifrar y descifrar, siendo rapido y eficiente para grandes volumenes de datos.

---

## Concepto

```
            ┌───────────────┐
Plaintext ──┤   Encrypt     ├──► Ciphertext
            │   + KEY 🔑    │
            └───────────────┘

            ┌───────────────┐
Ciphertext ─┤   Decrypt     ├──► Plaintext
            │   + KEY 🔑    │   (misma clave)
            └───────────────┘
```

### El Problema de la Clave

```
Alice quiere enviar mensaje a Bob:

1. Alice cifra con clave "secreto123"
2. Alice necesita compartir "secreto123" con Bob
3. ¿Como enviar la clave de forma segura?
   ↳ Este es el "key distribution problem"
```

**Solucion moderna**: Usar cifrado asimetrico para intercambiar la clave simetrica.

---

## Algoritmos Principales

### AES (Advanced Encryption Standard)

**El estandar actual**. Aprobado por NIST en 2001.

```
Longitudes de clave:
- AES-128: 128 bits
- AES-192: 192 bits
- AES-256: 256 bits (recomendado)

Tamaño de bloque: 128 bits
```

### 3DES (Triple DES)

```
Aplica DES 3 veces con diferentes claves.
Longitud efectiva: 112 bits

Estado: DEPRECADO - usar AES
```

### DES (Data Encryption Standard)

```
Longitud de clave: 56 bits

Estado: OBSOLETO - inseguro
```

### ChaCha20

```
Stream cipher moderno
Mas rapido que AES en software sin hardware acelerado
Usado en: TLS 1.3, WireGuard VPN
```

---

## Modos de Operacion

Como cifrar datos mas grandes que el tamaño del bloque:

### ECB (Electronic Codebook)

```
Bloque 1 + Key = Cipher 1
Bloque 2 + Key = Cipher 2
Bloque 3 + Key = Cipher 3

PROBLEMA: Bloques iguales → mismo ciphertext
          Patrones visibles
```

> [!danger] No usar ECB
> Revela patrones. Ejemplo clasico: ECB penguin.

### CBC (Cipher Block Chaining)

```
Bloque 1 + IV    + Key = Cipher 1
Bloque 2 + Cipher 1 + Key = Cipher 2
Bloque 3 + Cipher 2 + Key = Cipher 3

✓ Bloques iguales → diferente ciphertext
✗ No paralelizable (lento)
```

### GCM (Galois/Counter Mode)

```
✓ Cifrado + Autenticacion integrada (AEAD)
✓ Paralelizable (rapido)
✓ Detecta modificaciones

Recomendado para uso general: AES-256-GCM
```

### CTR (Counter Mode)

```
Convierte block cipher en stream cipher
✓ Paralelizable
✓ Permite acceso aleatorio
```

---

## Uso Practico

### OpenSSL (Linux)

```bash
# Cifrar archivo
openssl enc -aes-256-cbc -salt -in archivo.txt -out archivo.enc -pass pass:MiPassword

# Descifrar
openssl enc -aes-256-cbc -d -in archivo.enc -out archivo.txt -pass pass:MiPassword

# Con GCM (recomendado)
openssl enc -aes-256-gcm -salt -in archivo.txt -out archivo.enc -pass pass:MiPassword
```

### Python (cryptography)

```python
from cryptography.fernet import Fernet

# Generar clave
key = Fernet.generate_key()
f = Fernet(key)

# Cifrar
message = b"Mensaje secreto"
encrypted = f.encrypt(message)

# Descifrar
decrypted = f.decrypt(encrypted)
```

### GPG

```bash
# Cifrar archivo simetricamente
gpg --symmetric --cipher-algo AES256 archivo.txt
# Solicita passphrase

# Descifrar
gpg --decrypt archivo.txt.gpg
```

---

## Aplicaciones Comunes

### Cifrado de Disco

```
BitLocker (Windows):    AES-128 o AES-256
FileVault (macOS):      AES-256-XTS
LUKS (Linux):           AES-256-XTS

XTS = modo especial para storage
```

### VPNs

```
IPsec:     AES-256-GCM
WireGuard: ChaCha20-Poly1305
OpenVPN:   AES-256-CBC/GCM
```

### Bases de Datos

```
MySQL TDE:        AES-256
PostgreSQL:       AES
Transparent Data Encryption cifra datos at rest
```

### HTTPS/TLS

```
TLS usa cifrado simetrico para los datos
despues de intercambiar claves (asimetrico)

Cipher suites comunes:
- TLS_AES_256_GCM_SHA384
- TLS_CHACHA20_POLY1305_SHA256
```

---

## Seguridad

### Longitud de Clave

| Longitud | Seguridad |
|----------|-----------|
| 56-bit (DES) | Crackeable en horas |
| 128-bit | Seguro hoy |
| 256-bit | Seguro a largo plazo, quantum-resistant |

### IV/Nonce

```
Initialization Vector: Valor aleatorio para cada cifrado

CRITICO: Nunca reusar IV con la misma clave
         En GCM, IV repetido = compromiso total
```

### Key Derivation

```
Password → No usar directamente como clave

Password → PBKDF2/Argon2 → Clave derivada
           (lento, con salt)
```

---

## Relevancia SOC

### Detectar Cifrado Debil

```
✓ DES en uso (obsoleto)
✓ 3DES en uso (deprecado)
✓ RC4 en uso (roto)
✓ ECB mode (patrones visibles)
✓ IVs estaticos o predecibles
```

### Ransomware

```
Ransomware tipicamente usa:
1. AES para cifrar archivos (rapido)
2. RSA para proteger clave AES (victima no puede recuperar)

Clave AES cifrada con RSA del atacante
```

### Analisis de Trafico

```
Trafico cifrado con AES:
- Contenido no visible
- Metadata si visible (IPs, puertos, tamaños)

Trafico con cifrado debil:
- Posible descifrar con esfuerzo
```

### Compliance

```
PCI-DSS: Requiere AES-128 minimo
HIPAA:   Requiere cifrado "fuerte"
GDPR:    Cifrado como medida de proteccion
```

---

## Preguntas de Repaso

1. **Por que ECB no debe usarse?**
2. **Cual es la ventaja de GCM sobre CBC?**
3. **Por que no usar un password directamente como clave?**

