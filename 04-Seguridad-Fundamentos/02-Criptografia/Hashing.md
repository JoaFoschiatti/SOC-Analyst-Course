---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - criptografia
  - hashing
---

# Hashing

## Resumen

> [!abstract] En una frase
> Hashing es una funcion matematica que transforma cualquier dato en un valor fijo unico (hash/digest), usado para verificar integridad y almacenar passwords de forma segura.

---

## Caracteristicas de un Hash

### Propiedades Fundamentales

| Propiedad | Descripcion |
|-----------|-------------|
| **Determinista** | Mismo input = mismo hash siempre |
| **Longitud fija** | Cualquier tamaño → hash del mismo tamaño |
| **One-way** | No se puede revertir a original |
| **Avalanche effect** | Cambio minimo → hash totalmente diferente |
| **Collision resistant** | Dificil encontrar 2 inputs con mismo hash |

### Ejemplo Visual

```
Input: "Hello"     → SHA256 → 185f8db32271fe25f561a6fc938b2e2...
Input: "Hello "    → SHA256 → 09ca7e4eaa6e8ae9c7d261167129184...
         ↑
    Solo un espacio extra → hash completamente diferente
```

---

## Algoritmos Comunes

### MD5 (128-bit)

```
"test" → 098f6bcd4621d373cade4e832627b4f6
```

> [!warning] MD5 Inseguro
> Colisiones encontradas. NO usar para seguridad.

### SHA-1 (160-bit)

```
"test" → a94a8fe5ccb19ba61c4c0873d391e987982fbbd3
```

> [!warning] SHA-1 Deprecado
> Colisiones demostradas. Migrar a SHA-256.

### SHA-256 (256-bit)

```
"test" → 9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```

**Recomendado** para uso general.

### SHA-3 (Variable)

Nuevo estandar NIST. Diferente arquitectura que SHA-2.

---

## Calcular Hashes

### Linux

```bash
# MD5
md5sum archivo.txt

# SHA-1
sha1sum archivo.txt

# SHA-256
sha256sum archivo.txt

# De string
echo -n "password" | sha256sum

# Verificar hash
sha256sum -c checksums.txt
```

### Windows PowerShell

```powershell
# SHA-256 (default)
Get-FileHash archivo.exe

# MD5
Get-FileHash archivo.exe -Algorithm MD5

# SHA-1
Get-FileHash archivo.exe -Algorithm SHA1

# De string
$bytes = [Text.Encoding]::UTF8.GetBytes("password")
$hash = [Security.Cryptography.SHA256]::Create().ComputeHash($bytes)
[BitConverter]::ToString($hash) -replace '-',''
```

### Python

```python
import hashlib

# Hash de string
text = "password"
hash_obj = hashlib.sha256(text.encode())
print(hash_obj.hexdigest())

# Hash de archivo
with open("file.exe", "rb") as f:
    file_hash = hashlib.sha256(f.read()).hexdigest()
    print(file_hash)
```

---

## Usos de Hashing

### 1. Verificar Integridad de Archivos

```
Descarga software → Compara hash con sitio oficial

Esperado:  9f86d081884c7d659a2feaa0c55ad015...
Calculado: 9f86d081884c7d659a2feaa0c55ad015...
           ✓ Archivo integro

Calculado: a1b2c3d4e5f67890...
           ✗ Archivo corrupto o modificado
```

### 2. Almacenar Passwords

```
MALO:  Guardar password en plaintext
       usuarios: [("alice", "password123")]

BUENO: Guardar hash del password
       usuarios: [("alice", "ef92b778bafe771e...")]
```

### 3. Firmas Digitales

```
Documento → Hash → Cifrar hash con clave privada = Firma

Verificar:
1. Descifrar firma con clave publica = hash original
2. Calcular hash del documento recibido
3. Comparar: Si iguales → documento integro y autentico
```

### 4. Identificar Malware

```
Hash de archivo conocido malicioso:
44d88612fea8a8f36de82e1278abb02f

Buscar en VirusTotal, threat intel feeds, etc.
```

---

## Ataques a Hashes

### Rainbow Tables

Tablas precalculadas de passwords comunes y sus hashes:

```
"password"   → 5e884898da28047d...
"123456"     → 8d969eef6ecad3c2...
"admin"      → 21232f297a57a5a7...
```

**Solucion**: Salt

### Brute Force

Probar todas las combinaciones:

```
"a"      → hash → comparar
"b"      → hash → comparar
"aa"     → hash → comparar
...
"password" → hash → MATCH!
```

**Solucion**: Algoritmos lentos (bcrypt, Argon2)

### Collision Attack

Encontrar dos inputs con mismo hash:

```
Archivo_legitimo → hash_X
Archivo_malicioso → hash_X (mismo!)
```

**Solucion**: Usar algoritmos resistentes (SHA-256+)

---

## Hashing de Passwords

### Password Hashing Functions

Diseñadas para ser LENTAS:

| Algoritmo | Uso |
|-----------|-----|
| **bcrypt** | Standard actual |
| **Argon2** | Mas moderno, recomendado |
| **scrypt** | Memory-hard |
| **PBKDF2** | Estandar NIST |

### Ejemplo bcrypt

```python
import bcrypt

# Hashear password
password = b"mypassword"
salt = bcrypt.gensalt(rounds=12)  # Cost factor
hashed = bcrypt.hashpw(password, salt)
# $2b$12$eImiTXuWVxfM37uY4JANjQ...

# Verificar
if bcrypt.checkpw(password, hashed):
    print("Password correcto")
```

---

## Relevancia SOC

### Identificar Malware por Hash

```powershell
# Calcular hash de archivo sospechoso
Get-FileHash suspicious.exe

# Buscar en VirusTotal
# https://www.virustotal.com/gui/search/[HASH]
```

### Verificar Integridad del Sistema

```bash
# Comparar hashes de binarios del sistema
sha256sum /bin/ls
# Comparar con baseline conocido

# AIDE (Linux) - Intrusion detection
aide --check
```

### Detectar Passwords Debiles

```
Si hash de password esta en lista de hashes conocidos
→ Password debil (fue crackeado antes)
```

### IOC Hunting

```
Hashes de malware conocido:
- Buscar archivos con ese hash en endpoints
- Alertar si se encuentra
```

---

## Preguntas de Repaso

1. **Por que MD5 ya no es seguro?**
2. **Que es el avalanche effect?**
3. **Por que se usa bcrypt en vez de SHA-256 para passwords?**

