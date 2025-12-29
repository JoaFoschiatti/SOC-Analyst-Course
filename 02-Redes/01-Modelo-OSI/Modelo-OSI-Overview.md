---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 02-Redes
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - osi
related:
  - "[[Modelo-TCP-IP]]"
  - "[[Capa-Fisica]]"
---

# Modelo OSI Overview

## Resumen

> [!abstract] En una frase
> El modelo OSI (Open Systems Interconnection) es un marco teorico de 7 capas que describe como los datos viajan a traves de una red, fundamental para entender protocolos y diagnosticar problemas de red.

## Objetivos de Aprendizaje

- [ ] Nombrar las 7 capas del modelo OSI
- [ ] Describir la funcion de cada capa
- [ ] Identificar protocolos por capa
- [ ] Entender el flujo de datos a traves del modelo

---

## Contenido Principal

### Las 7 Capas

```
   ┌─────────────────────────────────────────┐
7  │           APLICACION                    │  HTTP, DNS, FTP, SMTP
   ├─────────────────────────────────────────┤
6  │           PRESENTACION                  │  SSL/TLS, Cifrado, Compresion
   ├─────────────────────────────────────────┤
5  │           SESION                        │  NetBIOS, RPC
   ├─────────────────────────────────────────┤
4  │           TRANSPORTE                    │  TCP, UDP
   ├─────────────────────────────────────────┤
3  │           RED                           │  IP, ICMP, Routers
   ├─────────────────────────────────────────┤
2  │           ENLACE DE DATOS               │  Ethernet, MAC, Switches
   ├─────────────────────────────────────────┤
1  │           FISICA                        │  Cables, Señales, Hubs
   └─────────────────────────────────────────┘
```

### Mnemonico para Recordar

De arriba hacia abajo: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

De abajo hacia arriba: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

### Descripcion de Cada Capa

| Capa | Nombre | Funcion | PDU |
|------|--------|---------|-----|
| 7 | Aplicacion | Interfaz con usuario | Datos |
| 6 | Presentacion | Formato, cifrado | Datos |
| 5 | Sesion | Manejo de sesiones | Datos |
| 4 | Transporte | Entrega confiable | Segmento |
| 3 | Red | Enrutamiento | Paquete |
| 2 | Enlace | Acceso al medio | Trama |
| 1 | Fisica | Señales electricas | Bits |

> [!info] PDU = Protocol Data Unit
> Cada capa tiene su propio nombre para los datos que maneja.

### Encapsulacion

Cuando envias datos, cada capa añade su header:

```
DATOS                                    ← Capa 7-5: Datos
├─ TCP Header + DATOS                    ← Capa 4: Segmento
├─ IP Header + TCP Header + DATOS        ← Capa 3: Paquete
├─ Frame Header + ... + Frame Trailer    ← Capa 2: Trama
└─ Señales electricas/opticas            ← Capa 1: Bits
```

Al recibir, se hace el proceso inverso (desencapsulacion).

---

## Detalle por Capa

### Capa 7: Aplicacion

**Funcion**: Punto de contacto para aplicaciones de red.

| Protocolo | Uso | Puerto |
|-----------|-----|--------|
| HTTP/HTTPS | Web | 80/443 |
| DNS | Resolucion nombres | 53 |
| FTP | Transferencia archivos | 21 |
| SMTP | Email (envio) | 25 |
| SSH | Acceso remoto seguro | 22 |

### Capa 4: Transporte

**Funcion**: Entrega de datos extremo a extremo.

| Protocolo | Caracteristica |
|-----------|----------------|
| TCP | Confiable, ordenado, con conexion |
| UDP | No confiable, rapido, sin conexion |

### Capa 3: Red

**Funcion**: Enrutamiento entre redes.

- Direcciones IP
- Routers operan aqui
- ICMP (ping)

### Capa 2: Enlace

**Funcion**: Comunicacion dentro de la misma red.

- Direcciones MAC
- Switches operan aqui
- ARP (IP → MAC)

### Capa 1: Fisica

**Funcion**: Transmision de bits.

- Cables (ethernet, fibra)
- Señales electricas/opticas
- Hubs, repetidores

---

## Relevancia para SOC

### Ataques por Capa

| Capa | Ataques Comunes |
|------|-----------------|
| 7 | SQL Injection, XSS, Phishing |
| 4 | SYN Flood, Port Scanning |
| 3 | IP Spoofing, ICMP Flood |
| 2 | ARP Spoofing, MAC Flooding |
| 1 | Wire tapping (fisico) |

### Herramientas por Capa

| Capa | Herramientas |
|------|--------------|
| 7 | Burp Suite, OWASP ZAP |
| 3-4 | Wireshark, tcpdump |
| 2-3 | Nmap, arp-scan |
| 1-2 | Network TAP |

---

## Ejemplos Practicos

> [!example] Ejemplo: Cargar una pagina web
> 1. **Capa 7**: Navegador hace peticion HTTP
> 2. **Capa 6**: (Generalmente transparente)
> 3. **Capa 5**: Establece sesion con el servidor
> 4. **Capa 4**: TCP divide datos, añade puerto
> 5. **Capa 3**: IP añade direccion destino
> 6. **Capa 2**: Ethernet añade MAC
> 7. **Capa 1**: Señales electricas por el cable

> [!example] Ejemplo en Wireshark
> Al capturar un paquete HTTP, veras:
> - Frame (Capa 2): MAC addresses
> - Internet Protocol (Capa 3): IPs
> - TCP (Capa 4): Puertos
> - HTTP (Capa 7): Request/Response

---

## Notas Importantes

> [!tip] OSI vs TCP/IP
> OSI es teorico (7 capas), TCP/IP es practico (4 capas). En la vida real usamos TCP/IP, pero OSI es excelente para aprender y comunicar.

> [!warning] Para entrevistas
> Es muy comun que pregunten sobre el modelo OSI. Memoriza las capas y sus funciones.

---

## Relacion con Otros Conceptos

| Tipo | Enlace |
|------|--------|
| Siguiente | [[Capa-Fisica]] |
| Relacionado | [[Modelo-TCP-IP]] |
| Relacionado | [[Wireshark-Introduccion]] |

---

## Preguntas de Repaso

1. **En que capa opera un router?**

2. **Que capa es responsable de la entrega confiable de datos?**

3. **Donde ocurre un ataque de ARP Spoofing?**

4. **Que PDU usa la capa de transporte?**

---

## Mis Notas Personales


