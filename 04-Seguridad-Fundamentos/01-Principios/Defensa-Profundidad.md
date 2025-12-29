---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 3
status: not-started
difficulty: beginner
tags:
  - concepto
  - seguridad
  - defensa-profundidad
  - arquitectura
---

# Defensa en Profundidad

## Resumen

> [!abstract] En una frase
> Defensa en profundidad es la estrategia de implementar multiples capas de seguridad, de modo que si una falla, las otras sigan protegiendo el sistema.

---

## Concepto

```
                        INTERNET
                            │
                    ┌───────▼───────┐
                    │   Firewall    │  ◄── Capa 1: Perimetro
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │   IDS/IPS     │  ◄── Capa 2: Red
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │  Segmentacion │  ◄── Capa 3: Segmentos
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │   Antivirus   │  ◄── Capa 4: Host
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │  App Security │  ◄── Capa 5: Aplicacion
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │     DATA      │  ◄── Capa 6: Datos
                    └───────────────┘
```

---

## Capas de Defensa

### 1. Perimetro (Fisica + Red Externa)

**Objetivo**: Primera linea de defensa

| Control | Funcion |
|---------|---------|
| Firewall de borde | Filtrar trafico entrante/saliente |
| WAF | Proteger aplicaciones web |
| DDoS mitigation | Absorber ataques volumetricos |
| Email gateway | Filtrar spam/phishing |

### 2. Red Interna

**Objetivo**: Controlar trafico lateral

| Control | Funcion |
|---------|---------|
| IDS/IPS | Detectar/prevenir intrusiones |
| Network segmentation | Aislar zonas |
| VLANs | Separar broadcast domains |
| Network ACLs | Control de acceso de red |

### 3. Host (Endpoints)

**Objetivo**: Proteger dispositivos individuales

| Control | Funcion |
|---------|---------|
| Antivirus/EDR | Detectar malware |
| Host firewall | Filtrar conexiones locales |
| HIDS | Detectar cambios sospechosos |
| Hardening | Reducir superficie de ataque |

### 4. Aplicacion

**Objetivo**: Proteger software

| Control | Funcion |
|---------|---------|
| Secure coding | Prevenir vulnerabilidades |
| Input validation | Prevenir injection |
| Authentication | Verificar identidad |
| Authorization | Controlar acceso |

### 5. Datos

**Objetivo**: Proteger la informacion

| Control | Funcion |
|---------|---------|
| Encryption | Cifrar datos sensibles |
| DLP | Prevenir fuga de datos |
| Backups | Recuperacion de datos |
| Classification | Etiquetar sensibilidad |

---

## Ejemplo Practico

### Escenario: Proteger un Servidor Web

```
Capa 1 - Perimetro:
├── Firewall permitiendo solo 80/443
├── WAF bloqueando SQLi, XSS
└── DDoS protection (Cloudflare)

Capa 2 - Red:
├── Servidor en DMZ
├── IDS monitoreando trafico
└── Separado de red interna

Capa 3 - Host:
├── Linux hardened
├── Solo servicios necesarios
├── EDR instalado
└── Updates automaticos

Capa 4 - Aplicacion:
├── Input validation
├── Prepared statements (no SQLi)
├── HTTPS obligatorio
└── CSP headers

Capa 5 - Datos:
├── Database cifrada
├── Backups diarios
└── Logs centralizados
```

---

## Por Que Multiples Capas?

> [!warning] Ninguna Defensa es Perfecta
> Todo control puede fallar. Multiples capas reducen el riesgo de que un solo fallo comprometa todo.

### Escenario de Fallo

```
Ataque: Phishing → Malware → Lateral Movement → Data Exfil

Sin Defensa en Profundidad:
[Phishing] → Usuario infectado → Acceso total → Datos robados

Con Defensa en Profundidad:
[Phishing] → Email gateway bloquea 90%
             ↓
           Usuario infectado
             ↓
           EDR detecta malware
             ↓
         Segmentacion limita acceso
             ↓
         DLP bloquea exfiltracion
```

---

## Defense in Depth vs Zero Trust

### Defense in Depth (DiD)

- Asume perimetro confiable
- Capas desde afuera hacia adentro
- "Castle and moat"

### Zero Trust

- "Never trust, always verify"
- Sin perimetro confiable
- Verificar cada acceso

### Realidad

Se usan ambos: Zero Trust dentro de una arquitectura DiD.

---

## Relevancia SOC

### Mapear Controles a Capas

Al analizar un incidente, identifica que capas fallaron:

```
Incidente: Ransomware via email

Capas afectadas:
[X] Email gateway - No detecto attachment
[X] User awareness - Usuario abrio archivo
[ ] EDR - Detecto pero tarde
[X] Segmentacion - Ransomware se propago
[ ] Backups - Datos recuperados
```

### Recomendar Mejoras

Despues de un incidente, sugerir mejoras por capa:

```
Capa 1: Mejorar filtrado de email
Capa 3: Deploy EDR en todos los endpoints
Capa 2: Implementar micro-segmentacion
Capa 5: Backups offline mas frecuentes
```

### Correlacion de Alertas

Un ataque atraviesa multiples capas = multiples alertas:

```
1. 10:00 - Email gateway: Blocked malicious email (10 mas pasaron)
2. 10:05 - EDR: Suspicious PowerShell execution
3. 10:10 - IDS: Lateral movement detected
4. 10:15 - Firewall: C2 beacon to external IP

Correlacion = Ataque en progreso, no alertas aisladas
```

---

## Metricas de DiD

| Metrica | Descripcion |
|---------|-------------|
| MTTD | Tiempo hasta detectar (que capa detecto?) |
| Layers bypassed | Cuantas capas fallo el atacante |
| Coverage gaps | Capas sin controles adecuados |

---

## Preguntas de Repaso

1. **Cuales son las capas tipicas de defensa en profundidad?**
2. **Por que no es suficiente solo un firewall perimetral?**
3. **Como se relaciona DiD con Zero Trust?**

