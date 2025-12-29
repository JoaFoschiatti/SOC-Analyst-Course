---
created: 2025-01-01
modified: 2025-01-01
type: lesson
module: 02-Redes
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - puertos
  - protocolos
related:
  - "[[TCP-vs-UDP]]"
  - "[[HTTP-HTTPS]]"
---

# Puertos Comunes

## Resumen

> [!abstract] En una frase
> Los puertos son numeros que identifican servicios especificos en un sistema, permitiendo que multiples aplicaciones usen la red simultaneamente.

## Objetivos de Aprendizaje

- [ ] Entender que es un puerto y para que sirve
- [ ] Memorizar puertos criticos para SOC
- [ ] Identificar servicios por su puerto
- [ ] Reconocer puertos sospechosos

---

## Contenido Principal

### Que es un Puerto?

Un puerto es un numero de 16 bits (0-65535) que identifica un servicio o aplicacion.

```
Direccion IP  :  Puerto
192.168.1.100 :  80      →  Servidor web en esa IP
192.168.1.100 :  22      →  SSH en esa IP
```

### Rangos de Puertos

| Rango | Nombre | Uso |
|-------|--------|-----|
| 0-1023 | Well-known | Servicios estandar (requiere root) |
| 1024-49151 | Registered | Aplicaciones registradas |
| 49152-65535 | Dynamic/Private | Puertos efimeros, temporales |

---

## Puertos Criticos para SOC

### Puertos que DEBES Memorizar

| Puerto | Protocolo | Servicio | Notas SOC |
|--------|-----------|----------|-----------|
| **20, 21** | TCP | FTP | Transferencia archivos, credenciales en claro |
| **22** | TCP | SSH | Acceso remoto seguro, objetivo de brute force |
| **23** | TCP | Telnet | Acceso remoto INSEGURO, no deberia usarse |
| **25** | TCP | SMTP | Email saliente, usado para spam |
| **53** | TCP/UDP | DNS | Resolucion nombres, DNS tunneling |
| **80** | TCP | HTTP | Web no cifrada |
| **110** | TCP | POP3 | Email entrante |
| **143** | TCP | IMAP | Email entrante |
| **443** | TCP | HTTPS | Web cifrada |
| **445** | TCP | SMB | Compartir archivos, ransomware |
| **3389** | TCP | RDP | Remote Desktop, objetivo de ataques |
| **3306** | TCP | MySQL | Base de datos |
| **5432** | TCP | PostgreSQL | Base de datos |

### Puertos de Alto Riesgo

| Puerto | Servicio | Por que es riesgoso |
|--------|----------|---------------------|
| 23 (Telnet) | Telnet | Todo en texto claro |
| 21 (FTP) | FTP | Credenciales en claro |
| 445 (SMB) | SMB | WannaCry, EternalBlue |
| 3389 (RDP) | RDP | Brute force, BlueKeep |
| 1433 (MSSQL) | SQL Server | Ataques a BD |

### Puertos Comunes de Malware

| Puerto | Uso Malicioso Comun |
|--------|---------------------|
| 4444 | Metasploit default |
| 5555 | Android ADB |
| 6666, 6667 | IRC (C2 antiguo) |
| 8080 | Proxy, web alternativo |
| 9001 | Tor |

---

## Tabla de Referencia Completa

### Servicios de Red

| Puerto | TCP/UDP | Servicio |
|--------|---------|----------|
| 20 | TCP | FTP Data |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67, 68 | UDP | DHCP |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 137-139 | TCP/UDP | NetBIOS |
| 143 | TCP | IMAP |
| 161, 162 | UDP | SNMP |
| 389 | TCP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 465 | TCP | SMTPS |
| 514 | UDP | Syslog |
| 636 | TCP | LDAPS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |

### Bases de Datos

| Puerto | Servicio |
|--------|----------|
| 1433 | MSSQL |
| 1521 | Oracle |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 27017 | MongoDB |
| 6379 | Redis |

### Acceso Remoto

| Puerto | Servicio |
|--------|----------|
| 22 | SSH |
| 23 | Telnet |
| 3389 | RDP |
| 5900 | VNC |

### Herramientas de Seguridad

| Puerto | Servicio |
|--------|----------|
| 514 | Syslog |
| 1514 | Wazuh Agent |
| 8834 | Nessus |
| 9200 | Elasticsearch |
| 5601 | Kibana |

---

## Comandos para Ver Puertos

### Windows

```powershell
# Ver conexiones activas
netstat -ano

# Ver que proceso usa un puerto
netstat -ano | findstr :80

# Ver puertos en escucha
netstat -an | findstr LISTENING

# Con PowerShell
Get-NetTCPConnection -LocalPort 80
```

### Linux

```bash
# Ver conexiones activas
ss -tunap

# Ver puertos en escucha
ss -tunlp

# Alternativa con netstat
netstat -tulnp

# Ver que usa un puerto
lsof -i :80
```

---

## Ejemplos en Wireshark

```
# Filtrar por puerto
tcp.port == 80
tcp.port == 443

# Puerto origen o destino
tcp.srcport == 22
tcp.dstport == 3389

# Rango de puertos
tcp.port >= 1 and tcp.port <= 1024

# Puertos especificos
tcp.port in {80, 443, 8080}
```

---

## Indicadores Sospechosos

### Puertos Anomalos

> [!warning] Señales de alerta
> - Conexiones a puertos no estandar (4444, 5555)
> - Servicios en puertos incorrectos (HTTP en puerto 8443)
> - Puertos altos random con mucho trafico
> - Conexiones salientes a puertos extraños

### Ejemplo de Investigacion

```
1. Usuario reporta PC lenta
2. netstat -ano muestra conexion a IP:4444
3. Puerto 4444 = Metasploit default
4. Investigar proceso asociado
5. Posible compromiso
```

---

## Notas Importantes

> [!tip] Para memorizar
> Enfocate primero en: 21, 22, 23, 25, 53, 80, 443, 445, 3389
> Estos son los mas comunes en alertas SOC.

> [!warning] No asumas
> Un servicio puede correr en cualquier puerto. HTTP puede estar en 8080, 8443, o cualquier otro. Siempre verifica.

---

## Preguntas de Repaso

1. **Que servicio usa el puerto 445 y por que es importante?**

2. **Que puerto usarias para acceso remoto seguro a Linux?**

3. **Por que el puerto 4444 es sospechoso?**

4. **Como verificas que proceso esta usando un puerto en Windows?**

---

## Recursos

- [[Recursos/Cheatsheets/Puertos-Servicios|Cheatsheet: Puertos y Servicios]]
- [IANA Port Numbers](https://www.iana.org/assignments/service-names-port-numbers)

---

## Mis Notas Personales


