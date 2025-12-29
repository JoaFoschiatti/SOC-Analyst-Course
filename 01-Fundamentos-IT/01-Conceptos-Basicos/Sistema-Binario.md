---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 01-Fundamentos-IT
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - fundamentos
  - binario
  - numeracion
related:
  - "[[Sistema-Hexadecimal]]"
  - "[[Que-es-una-Computadora]]"
---

# Sistema Binario

## Resumen

> [!abstract] En una frase
> El sistema binario es el lenguaje nativo de las computadoras, usando solo dos digitos (0 y 1) llamados bits para representar toda la informacion.

## Objetivos de Aprendizaje

- [ ] Entender por que las computadoras usan binario
- [ ] Convertir numeros decimales a binario y viceversa
- [ ] Conocer las unidades de datos (bit, byte, KB, MB, etc.)
- [ ] Entender la importancia en ciberseguridad

---

## Contenido Principal

### Por que Binario?

Las computadoras son dispositivos electronicos que funcionan con:
- **Voltaje alto** = 1 (encendido)
- **Voltaje bajo** = 0 (apagado)

Este sistema de dos estados hace que binario sea perfecto para las maquinas.

### Bit y Byte

| Unidad | Equivalencia | Ejemplo |
|--------|--------------|---------|
| **Bit** | 1 digito binario (0 o 1) | La unidad mas pequena |
| **Nibble** | 4 bits | 1010 |
| **Byte** | 8 bits | 10101010 |
| **Kilobyte (KB)** | 1,024 bytes | Un documento pequeno |
| **Megabyte (MB)** | 1,024 KB | Una foto HD |
| **Gigabyte (GB)** | 1,024 MB | Una pelicula |
| **Terabyte (TB)** | 1,024 GB | Disco duro |

### Conversion Decimal a Binario

Cada posicion en binario representa una potencia de 2:

```
Posicion:  7    6    5    4    3    2    1    0
Valor:    128   64   32   16   8    4    2    1
```

> [!example] Convertir 13 a binario
>
> 13 = 8 + 4 + 1
> 13 = 1×8 + 1×4 + 0×2 + 1×1
> 13 = **1101** en binario

### Conversion Binario a Decimal

```
Binario: 1 0 1 1
         │ │ │ └── 1 × 1 = 1
         │ │ └──── 1 × 2 = 2
         │ └────── 0 × 4 = 0
         └──────── 1 × 8 = 8
                          ───
                   Total: 11
```

### Tabla de Referencia Rapida

| Decimal | Binario | Decimal | Binario |
|---------|---------|---------|---------|
| 0 | 0000 | 8 | 1000 |
| 1 | 0001 | 9 | 1001 |
| 2 | 0010 | 10 | 1010 |
| 3 | 0011 | 11 | 1011 |
| 4 | 0100 | 12 | 1100 |
| 5 | 0101 | 13 | 1101 |
| 6 | 0110 | 14 | 1110 |
| 7 | 0111 | 15 | 1111 |

---

## Por que es Importante para SOC

### 1. Permisos en Linux

Los permisos Linux usan notacion octal basada en binario:

```
rwx = 111 = 7
rw- = 110 = 6
r-- = 100 = 4
--- = 000 = 0

chmod 755 = rwxr-xr-x
```

### 2. Direcciones IP

Las IPs son numeros binarios de 32 bits:

```
192.168.1.1 en binario:
11000000.10101000.00000001.00000001
```

### 3. Analisis de Malware

El codigo maquina es binario puro. Entender binario ayuda a:
- Leer dumps de memoria
- Analizar headers de archivos
- Entender operaciones de bajo nivel

---

## Ejemplos Practicos

> [!example] Ejemplo 1: Convertir 42 a binario
> ```
> 42 ÷ 2 = 21 resto 0
> 21 ÷ 2 = 10 resto 1
> 10 ÷ 2 = 5  resto 0
> 5  ÷ 2 = 2  resto 1
> 2  ÷ 2 = 1  resto 0
> 1  ÷ 2 = 0  resto 1
>
> Leyendo de abajo hacia arriba: 101010
> 42 = 101010
> ```

> [!example] Ejemplo 2: Convertir 11001 a decimal
> ```
> 1×16 + 1×8 + 0×4 + 0×2 + 1×1
> = 16 + 8 + 0 + 0 + 1
> = 25
> ```

---

## Comandos Utiles

### Linux: Ver binario de un archivo

```bash
# Ver bytes en hexadecimal y binario
xxd archivo.txt

# Ver solo los primeros bytes
xxd -l 16 archivo.txt

# Convertir decimal a binario
echo "obase=2; 255" | bc
```

### Python: Conversiones

```python
# Decimal a binario
bin(42)  # '0b101010'

# Binario a decimal
int('101010', 2)  # 42
```

---

## Notas Importantes

> [!warning] Cuidado con el padding
> Los bytes siempre tienen 8 bits. El numero 5 en binario es 101, pero en un byte es 00000101.

> [!tip] Truco de memoria
> Memoriza las potencias de 2: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024

---

## Relacion con Otros Conceptos

| Tipo | Enlace |
|------|--------|
| Prerequisito | [[Que-es-una-Computadora]] |
| Siguiente | [[Sistema-Hexadecimal]] |
| Relacionado | [[Permisos-Linux]] |
| Relacionado | [[IPv4-Fundamentos]] |

---

## Preguntas de Repaso

1. **Cuantos valores diferentes puede representar 1 byte?**

2. **Convierte 200 a binario**

3. **Convierte 10110011 a decimal**

4. **Por que las computadoras usan binario en lugar de decimal?**

---

## Mis Notas Personales


