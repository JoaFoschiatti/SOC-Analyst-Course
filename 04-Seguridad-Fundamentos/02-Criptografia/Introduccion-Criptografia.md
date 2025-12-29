---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 5
status: not-started
difficulty: beginner
tags:
  - concepto
  - criptografia
  - seguridad
---

# Introduccion a Criptografia

## Resumen

> [!abstract] En una frase
> La criptografia es la ciencia de proteger informacion transformandola en formato ilegible para quienes no tienen la clave de descifrado.

---

## Conceptos Basicos

### Terminologia

| Termino | Definicion |
|---------|------------|
| **Plaintext** | Texto original/legible |
| **Ciphertext** | Texto cifrado/ilegible |
| **Encryption** | Proceso de cifrar |
| **Decryption** | Proceso de descifrar |
| **Key** | Clave usada para cifrar/descifrar |
| **Algorithm** | Metodo matematico de cifrado |

### Proceso Basico

```
           ┌─────────┐
Plaintext ─┤ Encrypt ├─► Ciphertext
           │  + Key  │
           └─────────┘

           ┌─────────┐
Ciphertext─┤ Decrypt ├─► Plaintext
           │  + Key  │
           └─────────┘
```

---

## Tipos de Criptografia

### 1. Criptografia Simetrica

**Una sola clave** para cifrar y descifrar.

```
Alice                                    Bob
  │                                       │
  │    Clave: "secreto123"                │
  │                                       │
  ├──► Encrypt("Hola", clave) ───────────►│
  │         = "X7k9..."                   │
  │                                       │
  │                         Decrypt ◄────┤
  │                      con misma clave  │
```

**Ejemplos**: AES, DES, 3DES, ChaCha20

### 2. Criptografia Asimetrica

**Par de claves**: publica y privada.

```
Alice                                    Bob
  │                                       │
  │    Bob's Public Key (conocida)        │
  │    Bob's Private Key (secreta)        │
  │                                       │
  ├──► Encrypt(msg, Bob_Public) ─────────►│
  │                                       │
  │              Decrypt con Bob_Private ◄┤
  │                                       │
```

**Ejemplos**: RSA, ECC, Diffie-Hellman

### 3. Hashing (One-Way)

**No es cifrado**. Transforma datos en hash fijo. No es reversible.

```
"password123" ──► SHA256 ──► "ef92b778..."
                              (siempre igual)

"password124" ──► SHA256 ──► "a1b2c3d4..."
                              (totalmente diferente)
```

**Ejemplos**: SHA-256, SHA-3, MD5 (obsoleto)

---

## Comparacion

| Caracteristica | Simetrica | Asimetrica | Hashing |
|---------------|-----------|------------|---------|
| Claves | 1 | 2 (par) | 0 |
| Velocidad | Rapida | Lenta | Muy rapida |
| Uso | Bulk data | Key exchange | Verificacion |
| Reversible | Si | Si | No |

---

## Usos Comunes

### Confidencialidad

```
Datos en reposo: Disco cifrado con AES
Datos en transito: HTTPS usa TLS
```

### Integridad

```
Archivo + SHA256 = Hash
Verificar: recalcular hash y comparar
```

### Autenticacion

```
Firma digital: Cifrar hash con clave privada
Certificados: Verificar identidad de servidor
```

### No-Repudio

```
Firma digital prueba que fue la persona
No puede negar haberlo enviado
```

---

## Criptografia en la Practica

### HTTPS/TLS

```
1. Cliente conecta a servidor
2. Intercambio de claves (asimetrica)
3. Establecer clave de sesion (simetrica)
4. Comunicacion cifrada con clave de sesion
```

### Passwords

```
Usuario crea password
    ↓
Servidor hace hash + salt
    ↓
Guarda: username, hash, salt
    ↓
Login: compara hash del input con guardado
```

### Disco Completo

```
BitLocker (Windows) / LUKS (Linux)
- Cifra todo el disco con AES
- Clave derivada de password/TPM
```

---

## Conceptos Importantes

### Key Length (Longitud de Clave)

Mas largo = mas seguro (generalmente)

| Algoritmo | Longitud Minima Recomendada |
|-----------|----------------------------|
| AES | 128-bit (256 recomendado) |
| RSA | 2048-bit (4096 recomendado) |
| ECC | 256-bit |

### Salt

Valor aleatorio agregado antes de hashear:

```
Sin salt: hash("password") = siempre igual → rainbow tables
Con salt: hash("password" + random_salt) = diferente cada vez
```

### IV (Initialization Vector)

Valor aleatorio para que mismo plaintext no produzca mismo ciphertext.

---

## Relevancia SOC

### Que Buscar

```
✓ Datos sensibles sin cifrar
✓ Algoritmos debiles (MD5, DES, RC4)
✓ Claves hardcodeadas en codigo
✓ Certificados expirados
✓ Trafico sin TLS
```

### Analisis de Trafico

```
HTTPS (cifrado) → Visible: IP, SNI (dominio)
                  Oculto: Contenido

HTTP (sin cifrar) → Todo visible para atacante MITM
```

### Indicadores de Compromiso

```
✓ Cambios en hashes de archivos del sistema
✓ Certificados auto-firmados inesperados
✓ Trafico a puertos HTTPS usando otros protocolos
✓ Datos exfiltrados cifrados (para evadir DLP)
```

---

## Preguntas de Repaso

1. **Cual es la diferencia entre cifrado simetrico y asimetrico?**
2. **Por que hashing no es reversible?**
3. **Que es un salt y para que sirve?**

