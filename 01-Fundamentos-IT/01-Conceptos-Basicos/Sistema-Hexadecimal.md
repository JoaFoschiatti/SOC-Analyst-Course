---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 01-Fundamentos-IT
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - fundamentos
  - hexadecimal
  - numeracion
related:
  - "[[Sistema-Binario]]"
  - "[[Componentes-Hardware]]"
---

# Sistema Hexadecimal

## Resumen

> [!abstract] En una frase
> El sistema hexadecimal (base 16) es una forma compacta de representar valores binarios, usando digitos 0-9 y letras A-F, fundamental en ciberseguridad para analisis de memoria, hashes y direcciones.

## Objetivos de Aprendizaje

- [ ] Entender por que usamos hexadecimal
- [ ] Convertir entre hexadecimal, binario y decimal
- [ ] Reconocer hexadecimal en contextos de seguridad
- [ ] Usar hexadecimal en herramientas de analisis

---

## Contenido Principal

### Por que Hexadecimal?

El binario es dificil de leer para humanos:
- `11001010111011001010111011001010` - Que dice esto?

Hexadecimal es:
- **Compacto**: 1 digito hex = 4 bits
- **Legible**: Mas facil que binario largo
- **Estandar**: Usado en toda la industria

### Los 16 Digitos

| Decimal | Binario | Hex |
|---------|---------|-----|
| 0 | 0000 | 0 |
| 1 | 0001 | 1 |
| 2 | 0010 | 2 |
| 3 | 0011 | 3 |
| 4 | 0100 | 4 |
| 5 | 0101 | 5 |
| 6 | 0110 | 6 |
| 7 | 0111 | 7 |
| 8 | 1000 | 8 |
| 9 | 1001 | 9 |
| 10 | 1010 | A |
| 11 | 1011 | B |
| 12 | 1100 | C |
| 13 | 1101 | D |
| 14 | 1110 | E |
| 15 | 1111 | F |

### Notacion

Hexadecimal se indica de varias formas:
- `0x1A2B` - Prefijo 0x (mas comun en programacion)
- `1A2Bh` - Sufijo h
- `$1A2B` - Prefijo $ (algunos ensambladores)
- `#1A2B` - Prefijo # (colores web)

### Conversion Hex a Decimal

Cada posicion es una potencia de 16:

```
Hex:    2    A    3    F
        │    │    │    └── F × 16⁰ = 15 × 1    = 15
        │    │    └─────── 3 × 16¹ = 3 × 16    = 48
        │    └──────────── A × 16² = 10 × 256  = 2560
        └───────────────── 2 × 16³ = 2 × 4096  = 8192
                                               ──────
                                    Total:     10815
```

### Conversion Hex a Binario (y viceversa)

Simplemente reemplaza cada digito hex por sus 4 bits:

```
Hex:     4    A    F    E
         │    │    │    │
Binario: 0100 1010 1111 1110

4AFE = 0100101011111110
```

---

## Uso en Ciberseguridad

### 1. Hashes

Los hashes se muestran en hexadecimal:

```
MD5:    d41d8cd98f00b204e9800998ecf8427e
SHA1:   da39a3ee5e6b4b0d3255bfef95601890afd80709
SHA256: e3b0c44298fc1c149afbf4c8996fb924...
```

### 2. Direcciones de Memoria

```
0x00007FFE12345678  - Direccion en memoria
0x0040100           - Entry point de programa
```

### 3. Direcciones MAC

```
00:1A:2B:3C:4D:5E
```

### 4. Colores Web

```
#FF0000 = Rojo (FF=255 rojo, 00 verde, 00 azul)
#00FF00 = Verde
#0000FF = Azul
#FFFFFF = Blanco
#000000 = Negro
```

### 5. Analisis de Archivos (Magic Bytes)

```
PDF:  25 50 44 46   (%PDF)
EXE:  4D 5A         (MZ)
PNG:  89 50 4E 47   (.PNG)
ZIP:  50 4B 03 04   (PK..)
```

---

## Ejemplos Practicos

> [!example] Ejemplo 1: Convertir 0xFF a decimal
> ```
> F = 15
> FF = 15×16 + 15×1 = 240 + 15 = 255
>
> 0xFF = 255
> ```

> [!example] Ejemplo 2: Convertir 1000 a hex
> ```
> 1000 ÷ 16 = 62 resto 8
> 62 ÷ 16 = 3 resto 14 (E)
> 3 ÷ 16 = 0 resto 3
>
> 1000 = 0x3E8
> ```

> [!example] Ejemplo 3: Identificar tipo de archivo
> ```
> Primeros bytes: 4D 5A 90 00
> 4D = 'M', 5A = 'Z'
>
> Este archivo es un ejecutable Windows (PE/EXE)
> ```

---

## Comandos Utiles

### Linux

```bash
# Ver archivo en hexadecimal
xxd archivo.bin

# Ver solo primeros 32 bytes
xxd -l 32 archivo.bin

# Convertir hex a texto
echo "48656C6C6F" | xxd -r -p
# Output: Hello

# Ver magic bytes de un archivo
file archivo.bin
head -c 4 archivo.bin | xxd
```

### Python

```python
# Decimal a hex
hex(255)  # '0xff'

# Hex a decimal
int('ff', 16)  # 255

# Hex a bytes
bytes.fromhex('48656c6c6f')  # b'Hello'

# String a hex
'Hello'.encode().hex()  # '48656c6c6f'
```

### CyberChef

Usar la herramienta online CyberChef para conversiones rapidas:
- "From Hex" para decodificar
- "To Hex" para codificar

---

## Notas Importantes

> [!warning] Case Insensitive
> `FF`, `ff`, `Ff` son todos iguales. Hexadecimal no distingue mayusculas/minusculas.

> [!tip] Memorizacion
> Memoriza los magic bytes comunes:
> - `4D 5A` = EXE/DLL
> - `50 4B` = ZIP/DOCX/XLSX
> - `25 50 44 46` = PDF
> - `89 50 4E 47` = PNG

---

## Relacion con Otros Conceptos

| Tipo | Enlace |
|------|--------|
| Prerequisito | [[Sistema-Binario]] |
| Siguiente | [[Componentes-Hardware]] |
| Relacionado | [[File-Hashes]] |
| Relacionado | [[PE-Analysis]] |

---

## Recursos Adicionales

- [CyberChef](https://gchq.github.io/CyberChef/) - Conversiones online
- [[Recursos/Cheatsheets/Conversiones-Numericas|Cheatsheet: Conversiones]]

---

## Preguntas de Repaso

1. **Cuantos bits representa un digito hexadecimal?**

2. **Convierte 0xCAFE a decimal**

3. **Que tipo de archivo tiene magic bytes "50 4B 03 04"?**

4. **Por que es util hexadecimal en analisis de malware?**

---

## Mis Notas Personales


