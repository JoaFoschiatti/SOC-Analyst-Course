---
created: 2025-01-01
type: lab
level: 1
lab-number: 7
estimated-time: 45min
status: not-started
tags:
  - lab
  - networking
  - subnetting
  - ipv4
---

# Lab 007: Subnetting Practico

## Objetivo

Practicar calculos de subnetting y entender rangos de direcciones IP.

---

## Prerequisitos

- Conocimiento basico de binario
- Calculadora (opcional)

---

## Parte 1: Conversion Binario-Decimal

### Ejercicio 1.1: Convertir octetos

```
Decimal a Binario:

192 = 128+64 = 11000000
168 = 128+32+8 = 10101000
1   = 1 = 00000001
100 = 64+32+4 = 01100100

IP: 192.168.1.100
Binario: 11000000.10101000.00000001.01100100
```

### Tarea

Convierte a binario:
1. 10.0.0.1
2. 172.16.0.1
3. 255.255.255.0

---

### Ejercicio 1.2: Tabla de referencia

```
Bit Value:  128  64  32  16   8   4   2   1
Position:     7   6   5   4   3   2   1   0

Ejemplos:
255 = 11111111 (todos los bits)
128 = 10000000 (solo bit 7)
192 = 11000000 (bits 7 y 6)
224 = 11100000 (bits 7, 6, 5)
240 = 11110000 (bits 7, 6, 5, 4)
248 = 11111000
252 = 11111100
254 = 11111110
```

---

## Parte 2: Mascaras de Subred

### Ejercicio 2.1: CIDR a Mascara

```
/8  = 255.0.0.0        (Clase A)
/16 = 255.255.0.0      (Clase B)
/24 = 255.255.255.0    (Clase C)
/25 = 255.255.255.128
/26 = 255.255.255.192
/27 = 255.255.255.224
/28 = 255.255.255.240
/29 = 255.255.255.248
/30 = 255.255.255.252
/32 = 255.255.255.255  (Host unico)
```

### Tarea

Convierte a mascara decimal:
1. /20
2. /23
3. /27

---

### Ejercicio 2.2: Calcular hosts por subred

```
Formula: 2^(32-CIDR) - 2 = hosts usables

Ejemplos:
/24 = 2^8 - 2 = 254 hosts
/25 = 2^7 - 2 = 126 hosts
/26 = 2^6 - 2 = 62 hosts
/27 = 2^5 - 2 = 30 hosts
/28 = 2^4 - 2 = 14 hosts
/29 = 2^3 - 2 = 6 hosts
/30 = 2^2 - 2 = 2 hosts (point-to-point)
```

### Tarea

Calcula hosts usables para:
1. /22
2. /26
3. /29

---

## Parte 3: Calcular Rangos

### Ejercicio 3.1: Identificar Network y Broadcast

```
IP: 192.168.1.100/24

Mascara: 255.255.255.0
Network: 192.168.1.0 (primer IP)
Broadcast: 192.168.1.255 (ultima IP)
Rango usable: 192.168.1.1 - 192.168.1.254
```

### Ejercicio 3.2: Subred mas pequena

```
IP: 192.168.1.100/26

Paso 1: Mascara = 255.255.255.192
Paso 2: Block size = 256 - 192 = 64
Paso 3: Subredes en .0, .64, .128, .192
Paso 4: 100 esta entre 64 y 128

Network: 192.168.1.64
Broadcast: 192.168.1.127
Rango: 192.168.1.65 - 192.168.1.126
```

### Tarea

Calcula Network, Broadcast y Rango para:
1. 10.0.0.50/24
2. 172.16.10.200/25
3. 192.168.5.100/27

---

## Parte 4: Diseno de Subredes

### Ejercicio 4.1: Dividir red

```
Tienes: 192.168.1.0/24
Necesitas: 4 subredes iguales

Paso 1: 4 subredes = 2^2, necesitas 2 bits
Paso 2: Nueva mascara = /24 + 2 = /26
Paso 3: Block size = 64

Subredes:
1. 192.168.1.0/26   (0-63)
2. 192.168.1.64/26  (64-127)
3. 192.168.1.128/26 (128-191)
4. 192.168.1.192/26 (192-255)
```

### Tarea

Divide 10.0.0.0/24 en:
1. 2 subredes iguales
2. 8 subredes iguales
3. 16 subredes iguales

---

### Ejercicio 4.2: Subredes por requerimiento

```
Necesitas subredes para:
- Departamento A: 50 hosts
- Departamento B: 25 hosts
- Departamento C: 10 hosts
- Links WAN: 2 hosts c/u (3 links)

Red disponible: 192.168.10.0/24

Solucion:
- Dept A: /26 (62 hosts) → 192.168.10.0/26
- Dept B: /27 (30 hosts) → 192.168.10.64/27
- Dept C: /28 (14 hosts) → 192.168.10.96/28
- WAN 1: /30 (2 hosts)  → 192.168.10.112/30
- WAN 2: /30 (2 hosts)  → 192.168.10.116/30
- WAN 3: /30 (2 hosts)  → 192.168.10.120/30
```

### Tarea

Disena subredes para:
- Oficina principal: 100 hosts
- Sucursal: 50 hosts
- Servidores: 10 hosts
- Management: 5 hosts

Red disponible: 172.16.0.0/24

---

## Parte 5: Rangos Privados y Reservados

### Ejercicio 5.1: Identificar tipo de IP

```
Rangos Privados (RFC 1918):
- 10.0.0.0/8      (10.0.0.0 - 10.255.255.255)
- 172.16.0.0/12   (172.16.0.0 - 172.31.255.255)
- 192.168.0.0/16  (192.168.0.0 - 192.168.255.255)

Rangos Especiales:
- 127.0.0.0/8     (Loopback)
- 169.254.0.0/16  (APIPA/Link-local)
- 224.0.0.0/4     (Multicast)
```

### Tarea

Clasifica estas IPs (Privada/Publica/Especial):
1. 192.168.1.1
2. 8.8.8.8
3. 172.20.0.1
4. 169.254.100.5
5. 10.255.255.1
6. 172.32.0.1

---

## Ejercicio Final: Quiz de Subnetting

### Problema 1

```
IP: 192.168.50.100/28

Calcula:
1. Mascara en decimal
2. Network address
3. Broadcast address
4. Primer host usable
5. Ultimo host usable
6. Total hosts usables
```

### Problema 2

```
Tienes 192.168.100.0/24
Necesitas crear subredes para:
- VLAN 10: 60 dispositivos
- VLAN 20: 28 dispositivos
- VLAN 30: 12 dispositivos
- VLAN 40: 5 dispositivos

Asigna subredes eficientemente.
```

---

## Verificacion

Responde:
1. Cuantos hosts en /27?
2. Cual es el block size de /26?
3. Una IP .130 en /25, esta en subred .0 o .128?
4. Mascara de /22 en decimal?

---

## Respuestas Verificacion

```
1. /27 = 2^5 - 2 = 30 hosts
2. Block size /26 = 256 - 192 = 64
3. .130 esta en subred .128 (128-255)
4. /22 = 255.255.252.0
```
