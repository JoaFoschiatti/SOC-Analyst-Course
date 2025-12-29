---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 12
status: not-started
difficulty: beginner
tags:
  - concepto
  - frameworks
  - cis
  - controles
---

# CIS Controls

## Resumen

> [!abstract] En una frase
> CIS Controls son 18 controles de seguridad priorizados y accionables, desarrollados por expertos para defender contra las amenazas mas comunes.

---

## Que son CIS Controls?

- **Desarrollado por**: Center for Internet Security (CIS)
- **Version actual**: v8.1 (2024)
- **Proposito**: Controles practicos contra amenazas reales
- **Gratuito**: Si, disponible publicamente

---

## Por Que CIS Controls?

```
Diferencia con otros frameworks:

ISO 27001:  "Debes tener control de acceso"
NIST CSF:   "Implementar gestion de identidades"
CIS:        "Inventaria todos los activos, desactiva
             cuentas inactivas en 45 dias, usa MFA"

CIS = Especifico, accionable, priorizado
```

---

## Los 18 Controles (v8)

### Controles Basicos (1-6)

Lo minimo que toda organizacion debe tener:

| # | Control | Descripcion |
|---|---------|-------------|
| 1 | **Inventory of Enterprise Assets** | Inventario de hardware |
| 2 | **Inventory of Software Assets** | Inventario de software |
| 3 | **Data Protection** | Proteccion de datos |
| 4 | **Secure Configuration** | Hardening de sistemas |
| 5 | **Account Management** | Gestion de cuentas |
| 6 | **Access Control Management** | Gestion de acceso |

### Controles Fundamentales (7-12)

```
7.  Continuous Vulnerability Management
8.  Audit Log Management
9.  Email and Web Browser Protections
10. Malware Defenses
11. Data Recovery
12. Network Infrastructure Management
```

### Controles Organizacionales (13-18)

```
13. Network Monitoring and Defense
14. Security Awareness and Skills Training
15. Service Provider Management
16. Application Software Security
17. Incident Response Management
18. Penetration Testing
```

---

## Implementation Groups (IG)

Diferentes niveles segun madurez:

### IG1 - Essential Cyber Hygiene

```
Para: Pequeñas empresas, recursos limitados
Controles: 56 safeguards basicos
Objetivo: Proteger contra ataques no dirigidos

Ejemplos:
- Inventario de activos
- Configuraciones seguras
- Control de acceso basico
- Backups
```

### IG2 - Intermediate

```
Para: Empresas medianas, datos sensibles
Controles: IG1 + 74 safeguards adicionales
Objetivo: Proteger contra ataques mas sofisticados

Ejemplos:
- Vulnerability management
- Security awareness
- Incident response
- Log management
```

### IG3 - Advanced

```
Para: Grandes empresas, datos criticos
Controles: IG1 + IG2 + 23 safeguards avanzados
Objetivo: Proteger contra APTs

Ejemplos:
- Penetration testing
- Security operations
- Advanced monitoring
```

---

## Detalle de Controles Clave para SOC

### Control 8: Audit Log Management

```
8.1  Establecer proceso de log management
8.2  Recolectar logs de auditoria
8.3  Almacenar logs de forma segura
8.4  Estandarizar timestamps
8.5  Recolectar logs detallados de comandos
8.6  Recolectar logs de DNS
8.7  Recolectar logs de URLs
8.8  Recolectar logs de flujos de red
8.9  Centralizar logs
8.10 Retener logs 90 dias minimo
8.11 Conducir reviews de logs
8.12 Recolectar logs de service providers
```

### Control 13: Network Monitoring and Defense

```
13.1  Centralizar alertas de seguridad
13.2  Deploy NIDS
13.3  Deploy NIPS
13.4  Filtrado de trafico entre segmentos
13.5  Gestionar control de acceso remoto
13.6  Recolectar logs de flujos de red
13.7  Deploy HIDS
13.8  Deploy HIPS
13.9  Deploy port-level access control
13.10 DNS filtering
13.11 Alerta de unauthorized connections
```

### Control 17: Incident Response Management

```
17.1  Designar personal para IR
17.2  Establecer proceso de IR
17.3  Asignar roles en IR
17.4  Establecer relaciones con external parties
17.5  Definir proceso de comunicacion
17.6  Definir proceso de contencion
17.7  Desarrollar playbooks
17.8  Conducir post-incident reviews
17.9  Establecer umbrales de IR
```

---

## Mapeo a Otros Frameworks

```
CIS Control 8 (Logs) →
  NIST CSF: DE.AE, DE.CM
  ISO 27001: A.8.15, A.8.16
  MITRE ATT&CK: Deteccion de multiples tecnicas

CIS Control 17 (IR) →
  NIST CSF: RS.RP, RS.CO, RS.AN
  ISO 27001: A.5.24-27
```

---

## CIS Benchmarks

Complemento a los Controls:

```
Guias de hardening especificas por tecnologia:
- CIS Benchmark for Windows Server 2022
- CIS Benchmark for Ubuntu Linux
- CIS Benchmark for AWS
- CIS Benchmark for Kubernetes

Cada benchmark tiene:
- Level 1: Basico, minimo impacto operacional
- Level 2: Mas seguro, puede afectar funcionalidad
```

### Ejemplo CIS Benchmark Windows

```
1.1.1 (L1) Ensure 'Enforce password history' is set to '24 or more'
2.3.1.1 (L1) Ensure 'Accounts: Administrator account status' is 'Disabled'
5.1 (L1) Ensure 'Windows Firewall: Domain: Firewall state' is 'On'
...
```

---

## Relevancia SOC

### Controles que SOC Opera

| Control | Rol SOC |
|---------|---------|
| 8 - Logs | Gestionar, revisar, alertar |
| 10 - Malware | Monitorear detecciones |
| 13 - Network | Operar IDS/IPS, NDR |
| 17 - IR | Ejecutar respuesta |

### Usar para Priorizar

```
Si recursos limitados:
1. Implementar IG1 primero
2. Priorizar controles de deteccion (8, 13)
3. Establecer IR basico (17)
4. Expandir a IG2
```

### Metricas Basadas en CIS

```
Control 8:
- % de activos con logs centralizados
- Dias de retencion de logs
- Tiempo de query en SIEM

Control 13:
- % de red monitoreada
- Alertas por dia/semana
- Falsos positivos %

Control 17:
- MTTD, MTTR
- Incidentes por categoria
- % con playbook
```

### Assessment

```
CIS ofrece herramientas de assessment:
- CIS-CAT Pro: Escaneo automatizado
- CIS Controls Self-Assessment: Excel
- CIS RAM: Metodologia de risk assessment
```

---

## Preguntas de Repaso

1. **Cuantos controles tiene CIS v8?**
2. **Que diferencia hay entre IG1, IG2 e IG3?**
3. **Que controles CIS son mas relevantes para SOC?**

