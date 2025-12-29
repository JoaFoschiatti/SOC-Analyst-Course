---
created: 2025-01-01
type: lesson
module: 09-Threat-Intelligence
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - kill-chain
  - lockheed-martin
  - framework
---

# Cyber Kill Chain

## Resumen

> [!abstract] En una frase
> La Cyber Kill Chain de Lockheed Martin describe las 7 fases de un ataque, desde reconocimiento hasta acciones sobre objetivos, permitiendo identificar oportunidades de deteccion y disrupcion.

---

## Origen

```
Creada por Lockheed Martin (2011)
Basada en kill chain militar

Concepto:
- Los ataques siguen un patron predecible
- Interrumpir cualquier fase detiene el ataque
- Cuanto antes en la cadena, mejor

"Break the chain"
```

---

## Las 7 Fases

```
┌─────────────────────────────────────────────────────────────┐
│                      CYBER KILL CHAIN                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. RECONNAISSANCE                                         │
│      │   Investigar el objetivo                            │
│      ▼                                                      │
│   2. WEAPONIZATION                                         │
│      │   Crear arma (exploit + payload)                    │
│      ▼                                                      │
│   3. DELIVERY                                              │
│      │   Enviar arma al objetivo                           │
│      ▼                                                      │
│   4. EXPLOITATION                                          │
│      │   Explotar vulnerabilidad                           │
│      ▼                                                      │
│   5. INSTALLATION                                          │
│      │   Instalar backdoor/malware                         │
│      ▼                                                      │
│   6. COMMAND & CONTROL (C2)                                │
│      │   Establecer comunicacion                           │
│      ▼                                                      │
│   7. ACTIONS ON OBJECTIVES                                 │
│         Cumplir mision (robar, destruir)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Fase 1: Reconnaissance

### Descripcion

```
Recolectar informacion sobre el objetivo:
- Empleados (nombres, roles, emails)
- Infraestructura (IPs, dominios, tecnologias)
- Vulnerabilidades conocidas
- Relaciones con terceros
```

### Actividades

```
Pasiva:
- Google dorking
- LinkedIn scraping
- WHOIS lookups
- Shodan/Censys

Activa:
- Port scanning
- Web crawling
- Social engineering recon
```

### Deteccion/Prevencion

```
Dificil de detectar:
- Limitar informacion publica
- Monitorear menciones en dark web
- Honeypots externos
- Registros de quien consulta info
```

---

## Fase 2: Weaponization

### Descripcion

```
Preparar el ataque:
- Crear exploit
- Desarrollar payload
- Empaquetar malware
- Configurar C2
```

### Actividades

```
- Escribir/comprar exploit
- Crear documento malicioso
- Configurar RAT
- Setup C2 infrastructure
- Obfuscar payload
```

### Deteccion/Prevencion

```
Ocurre fuera de tu red:
- Threat intelligence
- Monitoring de dark web
- Analisis de malware de industria
```

---

## Fase 3: Delivery

### Descripcion

```
Enviar el arma al objetivo:
- Email phishing
- Sitio web comprometido
- USB malicioso
- Supply chain
```

### Vectores Comunes

```
Email:
- Attachment malicioso
- Link a sitio malicioso

Web:
- Drive-by download
- Watering hole

Otros:
- USB drop
- Redes sociales
- Compromiso de proveedor
```

### Deteccion/Prevencion

```
- Email gateway filtering
- Web proxy/filtering
- Endpoint protection
- User awareness training
- USB policies
```

---

## Fase 4: Exploitation

### Descripcion

```
Explotar vulnerabilidad para ejecutar codigo:
- Vulnerabilidad de software
- Macro execution
- Click de usuario
- Zero-day exploit
```

### Tipos

```
Client-side:
- Browser exploit
- Office macro
- PDF exploit

Server-side:
- Web application vuln
- Service exploit
- Privilege escalation
```

### Deteccion/Prevencion

```
- Patching regular
- Application whitelisting
- Endpoint detection
- Sandbox execution
- Disable macros
```

---

## Fase 5: Installation

### Descripcion

```
Establecer presencia persistente:
- Instalar backdoor
- Crear persistence
- Establecer acceso futuro
```

### Metodos

```
- Registry run keys
- Scheduled tasks
- Services
- DLL hijacking
- Bootkit/rootkit
```

### Deteccion/Prevencion

```
- File integrity monitoring
- Registry monitoring
- Process monitoring
- Autoruns analysis
- EDR alerting
```

---

## Fase 6: Command & Control

### Descripcion

```
Establecer canal de comunicacion:
- Beacon a C2 server
- Recibir comandos
- Enviar datos
```

### Protocolos

```
Comunes:
- HTTP/HTTPS (blend in)
- DNS tunneling
- Custom protocols

Evasivos:
- Encrypted channels
- Legitimate services (Twitter, Dropbox)
- Fast flux DNS
```

### Deteccion/Prevencion

```
- Network monitoring
- DNS analysis
- Proxy logging
- Beacon detection
- Blocklists de C2
- Egress filtering
```

---

## Fase 7: Actions on Objectives

### Descripcion

```
Cumplir el objetivo final:
- Robar datos
- Destruir sistemas
- Espionaje
- Fraude financiero
- Ransomware
```

### Actividades

```
Data theft:
- Collect sensitive files
- Exfiltrate via C2
- Compress/encrypt data

Destruction:
- Delete data
- Deploy ransomware
- Wipe systems

Other:
- Pivot to other targets
- Long-term access
- Credential harvesting
```

### Deteccion/Prevencion

```
- DLP (Data Loss Prevention)
- Network monitoring
- User behavior analytics
- Database activity monitoring
- Backup verification
```

---

## Kill Chain vs ATT&CK

```
Kill Chain:
- 7 fases lineales
- Alto nivel
- Enfocado en fases
- Mas simple

ATT&CK:
- 14 tacticas
- Muchas tecnicas por tactica
- Granular y detallado
- Ciclico, no lineal

Complementarios:
Kill Chain: Vista macro del ataque
ATT&CK: Detalle de tecnicas en cada fase
```

### Mapeo

```
Kill Chain          → ATT&CK Tactics
────────────────────────────────────────
Reconnaissance      → Reconnaissance
Weaponization       → Resource Development
Delivery            → Initial Access
Exploitation        → Execution
Installation        → Persistence, Priv Esc
C2                  → Command and Control
Actions             → Collection, Exfiltration, Impact
```

---

## Usando Kill Chain

### Analisis de Incidente

```
1. Identificar en que fase esta el atacante
2. Bloquear/contener esa fase
3. Buscar evidencia de fases anteriores
4. Prevenir avance a siguientes fases

Ejemplo:
Detectamos C2 traffic (Fase 6)
→ Bloquear C2
→ Buscar: como entro? (Fase 3)
→ Buscar: que instalo? (Fase 5)
→ Prevenir: Actions on Objectives (Fase 7)
```

### Evaluacion de Defensas

```
Por cada fase:
- Que controles tenemos?
- Que detectariamos?
- Que gaps hay?
- Que priorizar?
```

---

## Limitaciones

```
Criticas:
- Muy lineal (ataques reales son ciclicos)
- Enfocado en perimetro
- No cubre post-compromise bien
- Asume atacante externo

Por eso ATT&CK es mas usado hoy:
- Mas detallado
- Mejor post-exploitation
- Actualizado constantemente
```

---

## Preguntas de Repaso

1. **Cuales son las 7 fases de la Cyber Kill Chain?**
2. **En que fase ocurre el phishing?**
3. **Como se complementan Kill Chain y ATT&CK?**

