---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 7
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - tcp-ip
---

# Modelo TCP/IP

## Resumen

> [!abstract] En una frase
> El modelo TCP/IP es el conjunto de protocolos que hace funcionar Internet, organizado en 4 capas practicas que mapean directamente a la comunicacion real de redes.

## Objetivos de Aprendizaje

- [ ] Entender las 4 capas del modelo TCP/IP
- [ ] Comparar TCP/IP con el modelo OSI
- [ ] Identificar protocolos en cada capa

---

## Contenido Principal

### Las 4 Capas TCP/IP

```
┌─────────────────────────────────────┐
│         4. APLICACION               │  HTTP, DNS, FTP, SSH, SMTP
│         (Application)               │
├─────────────────────────────────────┤
│         3. TRANSPORTE               │  TCP, UDP
│         (Transport)                 │
├─────────────────────────────────────┤
│         2. INTERNET                 │  IP, ICMP, ARP
│         (Internet)                  │
├─────────────────────────────────────┤
│         1. ACCESO A RED             │  Ethernet, Wi-Fi, PPP
│         (Network Access)            │
└─────────────────────────────────────┘
```

### Comparacion OSI vs TCP/IP

| OSI | TCP/IP | Protocolos |
|-----|--------|------------|
| 7. Aplicacion | 4. Aplicacion | HTTP, DNS, SSH |
| 6. Presentacion | 4. Aplicacion | SSL/TLS |
| 5. Sesion | 4. Aplicacion | NetBIOS |
| 4. Transporte | 3. Transporte | TCP, UDP |
| 3. Red | 2. Internet | IP, ICMP |
| 2. Enlace | 1. Acceso Red | Ethernet |
| 1. Fisica | 1. Acceso Red | Cables |

### Detalle por Capa

#### Capa 4: Aplicacion

Combina las capas 5-7 de OSI. Aqui viven los protocolos que usamos directamente:

| Protocolo | Puerto | Funcion |
|-----------|--------|---------|
| HTTP/HTTPS | 80/443 | Web |
| DNS | 53 | Resolucion nombres |
| SSH | 22 | Acceso remoto seguro |
| FTP | 21 | Transferencia archivos |
| SMTP | 25 | Email saliente |

#### Capa 3: Transporte

Entrega de datos extremo a extremo:

- **TCP**: Confiable, ordenado, con control de flujo
- **UDP**: Rapido, sin garantias

#### Capa 2: Internet

Enrutamiento entre redes:

- **IP**: Direccionamiento y enrutamiento
- **ICMP**: Mensajes de control (ping)
- **ARP**: Mapeo IP a MAC

#### Capa 1: Acceso a Red

Interface con el hardware:

- Ethernet, Wi-Fi
- Direcciones MAC
- Tramas

---

## Flujo de Datos

```
Usuario escribe URL
        │
        ▼
┌─────────────────┐
│   HTTP (Capa 4) │ → "GET /index.html"
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   TCP (Capa 3)  │ → Divide en segmentos, añade puertos
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   IP (Capa 2)   │ → Añade IPs origen/destino
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Ethernet(Capa 1)│ → Añade MACs, transmite
└─────────────────┘
```

---

## Por que TCP/IP

> [!tip] Modelo practico
> TCP/IP es lo que realmente usamos. OSI es teorico para aprender, TCP/IP es lo que implementan los sistemas reales.

---

## Preguntas de Repaso

1. **Cuantas capas tiene TCP/IP?**
2. **Que capa de TCP/IP combina sesion, presentacion y aplicacion de OSI?**
3. **En que capa opera IP?**
