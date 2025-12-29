---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 15
status: not-started
difficulty: advanced
tags:
  - herramienta
  - maltego
  - osint
  - grafos
---

# Maltego

## Resumen

> [!abstract] En una frase
> Maltego es una plataforma visual de link analysis que conecta entidades (personas, dominios, IPs, etc.) para investigaciones OSINT y threat intelligence.

---

## Que es Maltego

```
Plataforma de investigacion visual:
- Link analysis
- Data mining
- Visualization
- Pattern recognition

Conecta:
- Personas con emails
- Dominios con IPs
- Empresas con empleados
- IPs con malware
- Y miles de relaciones mas

Versiones:
- CE (Community Edition): Gratis, limitada
- Classic: Pago
- XL: Enterprise
```

---

## Conceptos Clave

### Entidades

```
Objetos que investigas:

- Domain
- IP Address
- Person
- Email Address
- Phone Number
- Company
- Social Media
- Hash
- URL
- Location
- Document
- ...
```

### Transforms

```
Acciones que descubren relaciones:

Domain → IP (DNS resolution)
Email → Person (OSINT lookup)
IP → Domains (reverse DNS)
Person → Social Media
Company → Employees
Hash → Malware info
```

### Grafos

```
Visualizacion de relaciones:

       [Domain]
          │
    ┌─────┴─────┐
    │           │
  [IP 1]     [IP 2]
    │           │
[Domain A]  [Domain B]
```

---

## Interface

```
┌─────────────────────────────────────────────────────────────┐
│  Entity Palette  │       Graph View           │  Details   │
│                  │                            │            │
│  [Domain]        │    ┌───┐                   │  Entity    │
│  [IP Address]    │    │ A │──────┐            │  info      │
│  [Person]        │    └───┘      │            │            │
│  [Email]         │               │            │  Transform │
│  [Company]       │           ┌───┴───┐        │  results   │
│  ...             │           │   B   │        │            │
│                  │           └───────┘        │            │
└─────────────────────────────────────────────────────────────┘
```

---

## Workflow Basico

```
1. Crear nuevo grafo

2. Agregar entidad inicial
   - Arrastrar desde palette
   - O click derecho → New Entity

3. Ejecutar transforms
   - Click derecho en entidad
   - Run Transform → Seleccionar

4. Analizar resultados
   - Ver nuevas entidades
   - Explorar relaciones

5. Iterar
   - Ejecutar mas transforms
   - Profundizar investigacion

6. Documentar
   - Exportar grafo
   - Generar reporte
```

---

## Transforms Comunes

### Para Dominios

```
Domain → IP Address
- DNS lookup
- Ver IPs asociadas

Domain → Subdomains
- Descubrir subdominios
- Ampliar superficie

Domain → DNS Records
- MX, NS, TXT
- Informacion adicional

Domain → WHOIS
- Registrant info
- Fechas
```

### Para IPs

```
IP → Location
- Geolocalizacion

IP → Domains
- Reverse DNS
- Dominios en esa IP

IP → Netblock Owner
- ASN, organizacion
```

### Para Personas

```
Email → Person
- Identificar persona

Person → Social Media
- Encontrar perfiles

Person → Email Addresses
- Otros emails
```

---

## Casos de Uso SOC

### Investigar Dominio Malicioso

```
1. Agregar dominio C2

2. Transforms:
   - Domain to IP
   - Domain to WHOIS
   - Domain to Subdomains

3. Para cada IP:
   - IP to other domains
   - IP to Netblock

4. Identificar:
   - Infraestructura compartida
   - Otros C2 del mismo actor
   - Patrones de registro
```

### Investigar Phishing

```
1. Agregar dominio de phishing

2. Transforms:
   - WHOIS (registrant)
   - DNS (IPs)
   - Similar domains

3. Pivotar:
   - Otros dominios del registrant
   - Otros dominios en misma IP

4. Mapear campana completa
```

### Threat Actor Profiling

```
1. Empezar con IOC conocido

2. Expandir:
   - Infraestructura
   - Malware relacionado
   - Victimas

3. Conectar:
   - Multiples campanas
   - Patrones de TTP
   - Timeline
```

---

## Transform Hub

```
Fuentes adicionales (algunas pagas):

Threat Intel:
- VirusTotal
- Shodan
- PassiveTotal
- Recorded Future

Social:
- LinkedIn
- Twitter
- Facebook

Infraestructura:
- DNS databases
- Certificate logs
- WHOIS providers
```

---

## Exportar

```
Formatos:
- Image (PNG, JPG)
- PDF report
- CSV
- Excel
- GraphML
```

---

## Tips

```
Investigacion efectiva:
□ Empezar pequeno, expandir gradualmente
□ No ejecutar "All Transforms" sin control
□ Verificar cada hallazgo
□ Documentar mientras investigas

Performance:
□ Limitar resultados por transform
□ Trabajar por areas
□ Usar layouts para organizar

Colaboracion:
□ Exportar grafos
□ Compartir hallazgos
□ Complementar con otras herramientas
```

---

## Alternativas

```
Gratuitas:
- Maltego CE (limitada)
- OSINT Framework (web)
- SpiderFoot (open source)

Comerciales:
- Palantir
- Recorded Future
- i2 Analyst Notebook
```

---

## Community Edition Limites

```
CE incluye:
- Transforms basicos
- Grafos limitados
- Uso no comercial

No incluye:
- Transforms premium
- Colaboracion
- API access
- Grafos grandes
```

---

## Preguntas de Repaso

1. **Que es un Transform en Maltego?**
2. **Como conectas un dominio con su infraestructura?**
3. **Que version de Maltego es gratuita?**
