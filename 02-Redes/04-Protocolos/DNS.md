---
created: 2025-01-01
type: lesson
module: 02-Redes
lesson: 13
status: not-started
difficulty: beginner
tags:
  - concepto
  - redes
  - dns
  - protocolos
---

# DNS (Domain Name System)

## Resumen

> [!abstract] En una frase
> DNS es el "directorio telefonico" de Internet que traduce nombres de dominio legibles (google.com) a direcciones IP que las computadoras entienden (142.250.185.46).

---

## Como Funciona

```
Usuario escribe: www.google.com
         │
         ▼
┌─────────────────┐
│ 1. Cache Local  │ → Ya lo conozco? → SI → Devuelve IP
└────────┬────────┘                    │
         │ NO                          │
         ▼                             │
┌─────────────────┐                    │
│ 2. DNS Resolver │ → Pregunta al ISP  │
└────────┬────────┘                    │
         │                             │
         ▼                             │
┌─────────────────┐                    │
│ 3. Root Server  │ → "Pregunta a .com"│
└────────┬────────┘                    │
         │                             │
         ▼                             │
┌─────────────────┐                    │
│ 4. TLD Server   │ → "google.com esta │
│    (.com)       │    en X.X.X.X"     │
└────────┬────────┘                    │
         │                             │
         ▼                             │
┌─────────────────┐                    │
│ 5. Authoritative│ → IP: 142.250.X.X  │
│    Server       │                    │
└────────┬────────┘                    │
         │                             │
         └─────────────────────────────┘
                     │
                     ▼
            Usuario recibe IP
```

---

## Tipos de Registros DNS

| Tipo | Nombre | Funcion | Ejemplo |
|------|--------|---------|---------|
| A | Address | Dominio → IPv4 | google.com → 142.250.185.46 |
| AAAA | IPv6 Address | Dominio → IPv6 | google.com → 2607:f8b0:... |
| MX | Mail Exchange | Servidor de email | gmail.com → alt1.gmail.com |
| CNAME | Canonical Name | Alias | www → google.com |
| NS | Name Server | DNS autoritativo | google.com → ns1.google.com |
| TXT | Text | Texto arbitrario | SPF, DKIM, verificacion |
| PTR | Pointer | IP → Dominio (reverso) | 1.2.3.4 → host.example.com |
| SOA | Start of Authority | Info de la zona | TTL, refresh, etc. |

---

## Puerto y Protocolo

- **Puerto**: 53
- **Protocolo**: UDP (consultas normales), TCP (transferencias de zona, respuestas grandes)

---

## Comandos de Consulta

### nslookup

```bash
# Consulta basica
nslookup google.com

# Especificar servidor DNS
nslookup google.com 8.8.8.8

# Tipo especifico
nslookup -type=MX gmail.com
```

### dig (Linux)

```bash
# Consulta completa
dig google.com

# Solo respuesta
dig +short google.com

# Tipo especifico
dig MX gmail.com

# Consulta reversa
dig -x 8.8.8.8

# Trace completo
dig +trace google.com
```

### host (Linux)

```bash
host google.com
host -t MX gmail.com
```

---

## Relevancia SOC

### DNS como Vector de Ataque

| Ataque | Descripcion | IOC |
|--------|-------------|-----|
| **DNS Tunneling** | Exfiltracion de datos via DNS | Queries muy largas, alto volumen |
| **DNS Spoofing** | Respuestas falsas | Redireccion a IPs maliciosas |
| **DGA** | Dominios generados por malware | Dominios random (xh8k2j3.com) |
| **Typosquatting** | Dominios similares | gogle.com, g00gle.com |

### Que Monitorear

```
✓ Queries a dominios nuevos (< 30 dias)
✓ Queries a TLDs sospechosos (.tk, .xyz, .top)
✓ Alto volumen de NXDomain (dominio no existe)
✓ Queries muy largas (> 50 caracteres)
✓ Queries a IPs directamente
✓ DNS sobre puertos no-estandar
```

### Ejemplo de DNS Tunneling

```
Consulta sospechosa:
dXNlcjpwYXNzd29yZA==.evil-domain.com

Decodificado (base64):
user:password

El malware esta exfiltrando credenciales via DNS!
```

---

## Filtros Wireshark

```
# Todo DNS
dns

# Solo queries
dns.flags.response == 0

# Solo respuestas
dns.flags.response == 1

# Queries a dominio especifico
dns.qry.name contains "evil"

# Respuestas NXDOMAIN
dns.flags.rcode == 3

# Queries tipo A
dns.qry.type == 1

# Queries tipo TXT (usado en tunneling)
dns.qry.type == 16
```

---

## Servidores DNS Conocidos

| Proveedor | IP Primaria | IP Secundaria |
|-----------|-------------|---------------|
| Google | 8.8.8.8 | 8.8.4.4 |
| Cloudflare | 1.1.1.1 | 1.0.0.1 |
| Quad9 | 9.9.9.9 | 149.112.112.112 |
| OpenDNS | 208.67.222.222 | 208.67.220.220 |

---

## Preguntas de Repaso

1. **Que tipo de registro usarias para encontrar el servidor de email de un dominio?**
2. **Por que DNS tunneling es dificil de detectar?**
3. **Que significa un alto volumen de respuestas NXDOMAIN?**
