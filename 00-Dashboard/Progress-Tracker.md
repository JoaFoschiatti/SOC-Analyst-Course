---
type: dashboard
tags:
  - dashboard
  - progress
---

# Progress Tracker

> [!success] Tu Ruta hacia SOC Analyst
> Este tracker te guia semana a semana por todo el contenido del curso. Usa las casillas para marcar tu avance y las autoevaluaciones para verificar que dominas cada fase antes de avanzar.

---

## Resumen del Curso

| Componente | Cantidad | Descripcion |
|------------|----------|-------------|
| Modulos | 12 | Bloques tematicos progresivos |
| Lecciones | 120+ | Teoria explicada con ejemplos |
| Labs Practicos | 37 | Ejercicios hands-on (3 niveles) |
| Cheatsheets | 17 | Referencias rapidas de consulta |
| Casos de Estudio | 9 | Incidentes reales analizados |

### Progreso General

```dataview
TABLE WITHOUT ID
  length(filter(rows, (r) => r.status = "completed")) as "Completadas",
  length(filter(rows, (r) => r.status = "in-progress")) as "En Progreso",
  length(filter(rows, (r) => r.status = "not-started")) as "Pendientes",
  length(rows) as "Total"
FROM ""
WHERE type = "lesson"
GROUP BY true
```

---

## Plan Semanal Detallado

### Como usar este plan

1. **Sigue el orden** — Cada semana construye sobre la anterior
2. **Marca las casillas** — Cuando completes cada item, marcalo con `[x]`
3. **Haz los labs** — La practica es tan importante como la teoria
4. **Autoevaluate** — Al final de cada fase, responde las preguntas de repaso
5. **No avances con dudas** — Si algo no queda claro, repasalo antes de continuar

---

## Fase 1: Fundamentos (Semanas 1-4)

> [!abstract] Objetivo de la Fase
> Construir una base solida en IT, redes y sistemas operativos. Estos fundamentos son esenciales para entender todo lo que viene despues.

### Semana 1 — Fundamentos de IT

**Que aprenderas:** Como funciona una computadora, sistemas de numeracion, virtualizacion
**Por que importa:** Necesitas entender la tecnologia para poder protegerla

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[01-Fundamentos-IT/MOC-Fundamentos-IT\|Leer MOC del modulo]] | Orientacion |
| [ ] | [[01-Fundamentos-IT/01-Conceptos-Basicos/Que-es-una-Computadora\|Que es una Computadora]] | Leccion |
| [ ] | [[01-Fundamentos-IT/01-Conceptos-Basicos/Sistema-Binario\|Sistema Binario]] | Leccion |
| [ ] | [[01-Fundamentos-IT/01-Conceptos-Basicos/Sistema-Hexadecimal\|Sistema Hexadecimal]] | Leccion |
| [ ] | [[01-Fundamentos-IT/02-Hardware-Software/Componentes-Hardware\|Componentes de Hardware]] | Leccion |
| [ ] | [[01-Fundamentos-IT/02-Hardware-Software/Tipos-Software\|Tipos de Software]] | Leccion |
| [ ] | [[01-Fundamentos-IT/03-Virtualizacion/Introduccion-Virtualizacion\|Introduccion a Virtualizacion]] | Leccion |
| [ ] | [[01-Fundamentos-IT/03-Virtualizacion/VirtualBox-Setup\|Setup de VirtualBox]] | Leccion |
| [ ] | [[Labs/Nivel-1-Basico/Lab-001-Setup-VirtualBox\|Lab 001: Configurar VirtualBox]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-002-Instalar-Ubuntu\|Lab 002: Instalar Ubuntu en VM]] | Lab |

**Hito de la semana:** Tener un entorno virtualizado funcional con Ubuntu instalado.

---

### Semana 2 — Redes (Parte 1: Modelos y Direccionamiento)

**Que aprenderas:** Modelo OSI, TCP/IP, direccionamiento IP, subnetting
**Por que importa:** La mayoria de los ataques viajan por la red. Entender el flujo de datos te permite detectar anomalias

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[02-Redes/MOC-Redes\|Leer MOC del modulo]] | Orientacion |
| [ ] | [[02-Redes/01-Modelo-OSI/Modelo-OSI-Overview\|Modelo OSI Overview]] | Leccion |
| [ ] | [[02-Redes/01-Modelo-OSI/Capas-1-3\|Capas 1-3 (Fisica, Enlace, Red)]] | Leccion |
| [ ] | [[02-Redes/01-Modelo-OSI/Capas-4-7\|Capas 4-7 (Transporte a Aplicacion)]] | Leccion |
| [ ] | [[02-Redes/02-TCP-IP/TCP-IP-Model\|Modelo TCP/IP]] | Leccion |
| [ ] | [[02-Redes/02-TCP-IP/TCP-vs-UDP\|TCP vs UDP]] | Leccion |
| [ ] | [[02-Redes/02-TCP-IP/Three-Way-Handshake\|Three-Way Handshake]] | Leccion |
| [ ] | [[02-Redes/03-Direccionamiento/IPv4\|Direccionamiento IPv4]] | Leccion |
| [ ] | [[02-Redes/03-Direccionamiento/Subnetting\|Subnetting]] | Leccion |
| [ ] | [[Labs/Nivel-1-Basico/Lab-003-Wireshark-Basico\|Lab 003: Capturar trafico con Wireshark]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-004-Trafico-HTTP\|Lab 004: Analizar trafico HTTP]] | Lab |

**Hito de la semana:** Poder explicar como viaja un paquete de datos desde tu computadora hasta un servidor web, capa por capa.

---

### Semana 3 — Redes (Parte 2: Protocolos y Herramientas)

**Que aprenderas:** DNS, HTTP/S, SMTP, FTP, SSH, puertos comunes, herramientas de red
**Por que importa:** Cada protocolo tiene un comportamiento esperado. Si conoces lo normal, puedes detectar lo anomalo

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[02-Redes/03-Direccionamiento/MAC-Address\|Direcciones MAC]] | Leccion |
| [ ] | [[02-Redes/03-Direccionamiento/NAT\|NAT]] | Leccion |
| [ ] | [[02-Redes/04-Protocolos/DNS\|DNS]] | Leccion |
| [ ] | [[02-Redes/04-Protocolos/HTTP-HTTPS\|HTTP y HTTPS]] | Leccion |
| [ ] | [[02-Redes/04-Protocolos/SMTP-POP-IMAP\|SMTP, POP, IMAP]] | Leccion |
| [ ] | [[02-Redes/04-Protocolos/FTP-SSH\|FTP y SSH]] | Leccion |
| [ ] | [[02-Redes/04-Protocolos/DHCP\|DHCP]] | Leccion |
| [ ] | [[02-Redes/05-Herramientas-Red/Ping-Traceroute\|Ping y Traceroute]] | Leccion |
| [ ] | [[02-Redes/05-Herramientas-Red/Netstat-SS\|Netstat y ss]] | Leccion |
| [ ] | [[Labs/Nivel-1-Basico/Lab-005-DNS-Analysis\|Lab 005: Analizar DNS queries]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-015-Nmap-Basico\|Lab 015: Escaneo basico con Nmap]] | Lab |
| [ ] | [[Recursos/Cheatsheets/Puertos-Servicios\|Revisar Cheatsheet: Puertos y Servicios]] | Referencia |

**Hito de la semana:** Dado un numero de puerto, poder identificar el protocolo asociado. Dado una captura de Wireshark, poder filtrar y leer el trafico.

---

### Semana 4 — Sistemas Operativos (Linux y Windows)

**Que aprenderas:** Terminal Linux, filesystem, permisos, procesos. Windows: Registry, Event Viewer, PowerShell
**Por que importa:** El 90% de servidores corren Linux, el 80% de endpoints corren Windows. Necesitas fluidez en ambos

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[03-Sistemas-Operativos/MOC-Sistemas-Operativos\|Leer MOC del modulo]] | Orientacion |
| [ ] | Lecciones de Linux (filesystem, comandos, permisos, procesos, servicios, logs) | Lecciones |
| [ ] | Lecciones de Windows (arquitectura, registry, Event Viewer, PowerShell, servicios, Active Directory basico, Windows Defender) | Lecciones |
| [ ] | [[Labs/Nivel-1-Basico/Lab-006-Linux-Commands\|Lab 006: Comandos esenciales de Linux]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-007-PowerShell-Basico\|Lab 007: PowerShell basico]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-008-Event-Viewer\|Lab 008: Windows Event Viewer]] | Lab |
| [ ] | [[Recursos/Cheatsheets/Linux-Commands\|Revisar Cheatsheet: Comandos Linux]] | Referencia |
| [ ] | [[Recursos/Cheatsheets/PowerShell-Commands\|Revisar Cheatsheet: PowerShell]] | Referencia |

**Hito de la semana:** Poder navegar ambos sistemas operativos con confianza desde la linea de comandos.

---

### Autoevaluacion — Fase 1

> [!question] Preguntas de Repaso
> Responde estas preguntas antes de pasar a la Fase 2. Si no puedes responder alguna, repasa el material correspondiente.

- [ ] 1. Que hace la capa 4 (Transporte) del modelo OSI?
- [ ] 2. Cual es la diferencia entre TCP y UDP? Cuando se usa cada uno?
- [ ] 3. En que puerto corre DNS? HTTPS? SSH? SMTP?
- [ ] 4. Como listas archivos ocultos en Linux? Y como ves los permisos?
- [ ] 5. Que es el Windows Event Viewer y que tipo de informacion encuentras ahi?
- [ ] 6. Que ventajas ofrece la virtualizacion para un laboratorio de ciberseguridad?
- [ ] 7. Convierte el numero 192 a binario. Convierte 0xFF a decimal.

**Criterio para avanzar:** Deberias poder responder al menos 5 de 7 preguntas correctamente.

---

## Fase 2: Seguridad Core (Semanas 5-8)

> [!abstract] Objetivo de la Fase
> Entender los principios de seguridad, conocer los tipos de ataque mas comunes y aprender a leer logs. Esta fase te da el vocabulario y marco conceptual que usaras todos los dias como SOC Analyst.

### Semana 5 — Principios de Seguridad

**Que aprenderas:** Triada CIA, modelo AAA, principio de minimo privilegio, defensa en profundidad
**Por que importa:** Estos principios guian cada decision de seguridad en una organizacion

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[04-Seguridad-Fundamentos/MOC-Seguridad-Fundamentos\|Leer MOC del modulo]] | Orientacion |
| [ ] | Lecciones de Principios (CIA Triad, AAA, Least Privilege, Defense in Depth) | Lecciones |
| [ ] | [[Labs/Nivel-1-Basico/Lab-009-Hashing\|Lab 009: Hashing y verificacion de integridad]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-010-Base64\|Lab 010: Codificacion Base64]] | Lab |

**Hito de la semana:** Poder explicar la triada CIA con un ejemplo real para cada componente.

---

### Semana 6 — Criptografia y Frameworks

**Que aprenderas:** Cifrado simetrico/asimetrico, hashing, PKI, certificados. NIST CSF, ISO 27001, CIS Controls
**Por que importa:** La criptografia protege datos; los frameworks definen como una organizacion implementa seguridad

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | Lecciones de Criptografia (simetrica, asimetrica, hashing, PKI, certificados) | Lecciones |
| [ ] | Lecciones de Frameworks (NIST CSF, ISO 27001, CIS Controls) | Lecciones |

**Hito de la semana:** Poder explicar como funciona HTTPS usando criptografia asimetrica y simetrica combinadas.

---

### Semana 7 — Tipos de Ataques

**Que aprenderas:** Ingenieria social, ataques de red, ataques web, tipos de malware
**Por que importa:** No puedes defender lo que no conoces. Estas alertas las veras todos los dias

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[05-Tipos-Ataques/MOC-Tipos-Ataques\|Leer MOC del modulo]] | Orientacion |
| [ ] | Lecciones de Ingenieria Social (phishing, spear phishing, pretexting, baiting) | Lecciones |
| [ ] | Lecciones de Ataques de Red (MITM, ARP spoofing, DNS poisoning) | Lecciones |
| [ ] | Lecciones de Ataques Web (SQL injection, XSS, CSRF) | Lecciones |
| [ ] | Lecciones de Malware (ransomware, trojanos, rootkits, worms, RATs) | Lecciones |
| [ ] | [[Labs/Nivel-1-Basico/Lab-011-Phishing-Email\|Lab 011: Analizar email de phishing]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-012-Email-Headers\|Lab 012: Identificar headers maliciosos]] | Lab |

**Hito de la semana:** Dado un escenario de ataque, poder clasificarlo por tipo (social, red, web, malware) y explicar su vector.

---

### Semana 8 — Logs y Analisis

**Que aprenderas:** Logs de Linux y Windows, Event IDs criticos, logs de red, correlacion de eventos
**Por que importa:** Los logs son tu materia prima diaria. Todo incidente se investiga a traves de logs

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[06-Logs-Analisis/MOC-Logs-Analisis\|Leer MOC del modulo]] | Orientacion |
| [ ] | Lecciones de Linux Logs (auth.log, syslog, ubicaciones de logs) | Lecciones |
| [ ] | Lecciones de Windows Logs (Event IDs: 4624, 4625, 4688, 4720, 1102) | Lecciones |
| [ ] | Lecciones de Network Logs (firewall, proxy, NetFlow) | Lecciones |
| [ ] | Lecciones de Correlacion (tecnicas, timeline analysis) | Lecciones |
| [ ] | [[Labs/Nivel-1-Basico/Lab-013-Auth-Log\|Lab 013: Analizar auth.log de Linux]] | Lab |
| [ ] | [[Labs/Nivel-1-Basico/Lab-014-Windows-EventIDs\|Lab 014: Investigar Event IDs de Windows]] | Lab |
| [ ] | [[Recursos/Cheatsheets/Windows-Event-IDs\|Revisar Cheatsheet: Windows Event IDs]] | Referencia |
| [ ] | [[Recursos/Cheatsheets/Linux-Logs-Locations\|Revisar Cheatsheet: Ubicacion de Logs Linux]] | Referencia |

**Hito de la semana:** Dado un log de auth.log o Event Viewer, poder identificar un intento de brute force.

---

### Autoevaluacion — Fase 2

> [!question] Preguntas de Repaso

- [ ] 1. Que significa la "I" en CIA? Da un ejemplo de un ataque que comprometa la integridad
- [ ] 2. Cual es la diferencia entre cifrado simetrico y asimetrico?
- [ ] 3. Nombra 3 tipos de ataque de ingenieria social y como diferenciarlos
- [ ] 4. Que Event ID de Windows indica un login fallido? Y un login exitoso?
- [ ] 5. En que archivo de Linux se registran los intentos de autenticacion?
- [ ] 6. Que es la correlacion de logs y por que es fundamental para un SOC Analyst?
- [ ] 7. Que diferencia hay entre un troyano y un ransomware?

**Criterio para avanzar:** Deberias poder responder al menos 5 de 7 preguntas correctamente.

---

## Fase 3: Operaciones SOC (Semanas 9-14)

> [!abstract] Objetivo de la Fase
> Sumergirte en las operaciones reales de un SOC. Esta es la fase mas extensa e importante del curso: cubre SIEM, threat intelligence e incident response — las habilidades centrales del puesto.

### Semana 9 — SOC Operaciones

**Que aprenderas:** Estructura del SOC, roles L1/L2/L3, flujo de alertas, triage, escalacion, documentacion, metricas
**Por que importa:** Esto te prepara para tu primer dia de trabajo en un SOC real

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[07-SOC-Operaciones/MOC-SOC-Operaciones\|Leer MOC del modulo]] | Orientacion |
| [ ] | [[07-SOC-Operaciones/01-Fundamentos-SOC/Que-es-SOC\|Que es un SOC]] | Leccion |
| [ ] | [[07-SOC-Operaciones/01-Fundamentos-SOC/Roles-SOC\|Roles en el SOC (L1, L2, L3)]] | Leccion |
| [ ] | [[07-SOC-Operaciones/01-Fundamentos-SOC/Dia-Tipico\|Un Dia Tipico en el SOC]] | Leccion |
| [ ] | [[07-SOC-Operaciones/01-Fundamentos-SOC/Herramientas-SOC\|Herramientas del SOC]] | Leccion |
| [ ] | [[07-SOC-Operaciones/02-Procesos/Triage-Alertas\|Triage de Alertas]] | Leccion |
| [ ] | [[07-SOC-Operaciones/02-Procesos/Escalacion\|Escalacion]] | Leccion |
| [ ] | [[07-SOC-Operaciones/02-Procesos/Documentacion\|Documentacion]] | Leccion |
| [ ] | [[07-SOC-Operaciones/02-Procesos/Comunicacion\|Comunicacion]] | Leccion |
| [ ] | [[07-SOC-Operaciones/03-Metricas/KPIs-SOC\|KPIs del SOC]] | Leccion |
| [ ] | [[07-SOC-Operaciones/03-Metricas/MTTD-MTTR\|MTTD y MTTR]] | Leccion |
| [ ] | [[07-SOC-Operaciones/03-Metricas/SLA\|SLA]] | Leccion |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-023-Triage-Simulado\|Lab 023: Triage simulado de alertas]] | Lab |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-024-Documentar-Incidente\|Lab 024: Documentar un incidente]] | Lab |
| [ ] | [[Recursos/Cheatsheets/Triage-Checklist\|Revisar Cheatsheet: Triage Checklist]] | Referencia |

**Hito de la semana:** Poder describir el flujo completo de una alerta desde que se genera hasta que se cierra, incluyendo cuando escalar.

---

### Semanas 10-11 — SIEM (Splunk, ELK, Wazuh)

**Que aprenderas:** Arquitectura SIEM, Splunk SPL (basico a avanzado), ELK Stack, KQL, Wazuh, reglas Sigma, tuning
**Por que importa:** El SIEM es tu herramienta principal. Pasaras la mayor parte del turno escribiendo queries aqui

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[08-SIEM/MOC-SIEM\|Leer MOC del modulo]] | Orientacion |
| [ ] | [[08-SIEM/01-Conceptos/Que-es-SIEM\|Que es un SIEM]] | Leccion |
| [ ] | [[08-SIEM/01-Conceptos/Arquitectura-SIEM\|Arquitectura SIEM]] | Leccion |
| [ ] | [[08-SIEM/01-Conceptos/Log-Ingestion\|Log Ingestion]] | Leccion |
| [ ] | [[08-SIEM/01-Conceptos/Normalizacion\|Normalizacion de Logs]] | Leccion |
| [ ] | [[08-SIEM/02-Splunk/Splunk-Introduccion\|Splunk Introduccion]] | Leccion |
| [ ] | [[08-SIEM/02-Splunk/SPL-Basico\|SPL Basico]] | Leccion |
| [ ] | [[08-SIEM/02-Splunk/SPL-Intermedio\|SPL Intermedio]] | Leccion |
| [ ] | [[08-SIEM/02-Splunk/SPL-Avanzado\|SPL Avanzado]] | Leccion |
| [ ] | [[08-SIEM/02-Splunk/Dashboards-Alertas\|Dashboards y Alertas]] | Leccion |
| [ ] | [[08-SIEM/03-ELK-Stack/ELK-Introduccion\|ELK Stack Introduccion]] | Leccion |
| [ ] | [[08-SIEM/03-ELK-Stack/Kibana-Basics\|Kibana Basics]] | Leccion |
| [ ] | [[08-SIEM/03-ELK-Stack/KQL\|KQL (Kibana Query Language)]] | Leccion |
| [ ] | [[08-SIEM/03-ELK-Stack/Lucene-Queries\|Lucene Queries]] | Leccion |
| [ ] | [[08-SIEM/04-Wazuh/Wazuh-Introduccion\|Wazuh Introduccion]] | Leccion |
| [ ] | [[08-SIEM/04-Wazuh/Wazuh-Reglas\|Wazuh Reglas]] | Leccion |
| [ ] | [[08-SIEM/05-Detection-Rules/Sigma-Rules\|Sigma Rules]] | Leccion |
| [ ] | [[08-SIEM/05-Detection-Rules/Crear-Detecciones\|Crear Detecciones]] | Leccion |
| [ ] | [[08-SIEM/05-Detection-Rules/Tuning-Alertas\|Tuning de Alertas]] | Leccion |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-025-Splunk-Basico\|Lab 025: Primeras queries en Splunk]] | Lab |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-026-Detectar-Bruteforce-Splunk\|Lab 026: Detectar brute force en Splunk]] | Lab |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-027-ELK-Queries\|Lab 027: Queries en Kibana]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-041-Sigma-Rule\|Lab 041: Crear una regla Sigma]] | Lab |
| [ ] | [[Recursos/Cheatsheets/SPL-Cheatsheet\|Revisar Cheatsheet: SPL]] | Referencia |
| [ ] | [[Recursos/Cheatsheets/KQL-Cheatsheet\|Revisar Cheatsheet: KQL]] | Referencia |

**Hito de las semanas:** Poder escribir una query SPL que detecte intentos de brute force y crear una alerta basada en ella.

---

### Semana 12 — Threat Intelligence

**Que aprenderas:** Tipos de inteligencia, IOCs, MITRE ATT&CK, fuentes de TI, introduccion a threat hunting
**Por que importa:** La TI te da contexto sobre las amenazas. No basta con detectar; necesitas entender quien ataca y como

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[09-Threat-Intelligence/MOC-Threat-Intelligence\|Leer MOC del modulo]] | Orientacion |
| [ ] | [[09-Threat-Intelligence/01-Fundamentos-TI/Que-es-TI\|Que es Threat Intelligence]] | Leccion |
| [ ] | [[09-Threat-Intelligence/01-Fundamentos-TI/Tipos-Inteligencia\|Tipos de Inteligencia]] | Leccion |
| [ ] | [[09-Threat-Intelligence/01-Fundamentos-TI/Fuentes-TI\|Fuentes de TI]] | Leccion |
| [ ] | [[09-Threat-Intelligence/02-IOCs/Que-son-IOCs\|Que son los IOCs]] | Leccion |
| [ ] | [[09-Threat-Intelligence/02-IOCs/Tipos-IOCs\|Tipos de IOCs]] | Leccion |
| [ ] | [[09-Threat-Intelligence/02-IOCs/Plataformas-IOCs\|Plataformas de IOCs]] | Leccion |
| [ ] | [[09-Threat-Intelligence/03-MITRE-ATTCK/MITRE-Overview\|MITRE ATT&CK Overview]] | Leccion |
| [ ] | [[09-Threat-Intelligence/03-MITRE-ATTCK/Tacticas-Tecnicas\|Tacticas y Tecnicas]] | Leccion |
| [ ] | [[09-Threat-Intelligence/03-MITRE-ATTCK/Usar-MITRE\|Como usar MITRE ATT&CK]] | Leccion |
| [ ] | [[09-Threat-Intelligence/04-Threat-Hunting/Intro-Hunting\|Introduccion a Threat Hunting]] | Leccion |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-028-IOC-Investigation\|Lab 028: Investigar IOCs]] | Lab |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-029-MITRE-Mapping\|Lab 029: Mapear ataque a MITRE ATT&CK]] | Lab |
| [ ] | [[Recursos/Cheatsheets/MITRE-Tactics\|Revisar Cheatsheet: MITRE Tactics]] | Referencia |
| [ ] | [[Recursos/Cheatsheets/IOC-Sources\|Revisar Cheatsheet: Fuentes de IOCs]] | Referencia |

**Hito de la semana:** Dado un IOC (hash, IP o dominio), poder investigarlo en VirusTotal y mapear el ataque a MITRE ATT&CK.

---

### Semanas 13-14 — Incident Response

**Que aprenderas:** Ciclo NIST IR, playbooks (phishing, malware, brute force, data breach), documentacion, timelines, reportes
**Por que importa:** Cuando una alerta se confirma como incidente, necesitas saber exactamente que hacer

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[10-Incident-Response/MOC-Incident-Response\|Leer MOC del modulo]] | Orientacion |
| [ ] | [[10-Incident-Response/01-Ciclo-IR/NIST-IR-Framework\|NIST IR Framework]] | Leccion |
| [ ] | [[10-Incident-Response/01-Ciclo-IR/Preparacion\|Fase 1: Preparacion]] | Leccion |
| [ ] | [[10-Incident-Response/01-Ciclo-IR/Deteccion-Analisis\|Fase 2: Deteccion y Analisis]] | Leccion |
| [ ] | [[10-Incident-Response/01-Ciclo-IR/Contencion-Erradicacion\|Fase 3: Contencion, Erradicacion, Recuperacion]] | Leccion |
| [ ] | [[10-Incident-Response/01-Ciclo-IR/Post-Incidente\|Fase 4: Post-Incidente]] | Leccion |
| [ ] | [[10-Incident-Response/02-Playbooks/Que-es-Playbook\|Que es un Playbook]] | Leccion |
| [ ] | [[10-Incident-Response/02-Playbooks/Playbook-Phishing\|Playbook: Phishing]] | Leccion |
| [ ] | [[10-Incident-Response/02-Playbooks/Playbook-Malware\|Playbook: Malware]] | Leccion |
| [ ] | [[10-Incident-Response/02-Playbooks/Playbook-BruteForce\|Playbook: Brute Force]] | Leccion |
| [ ] | [[10-Incident-Response/02-Playbooks/Playbook-Data-Breach\|Playbook: Data Breach]] | Leccion |
| [ ] | [[10-Incident-Response/03-Documentacion/Documentar-Incidentes\|Documentar Incidentes]] | Leccion |
| [ ] | [[10-Incident-Response/03-Documentacion/Timeline-Incidentes\|Crear Timelines]] | Leccion |
| [ ] | [[10-Incident-Response/03-Documentacion/Reportes-IR\|Reportes de IR]] | Leccion |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-030-Triage-Phishing\|Lab 030: Triage de phishing]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-043-IR-Completo\|Lab 043: Incidente completo]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-044-Ransomware-IR\|Lab 044: Respuesta a ransomware]] | Lab |
| [ ] | [[Recursos/Cheatsheets/IR-Checklist\|Revisar Cheatsheet: IR Checklist]] | Referencia |
| [ ] | [[Recursos/Cheatsheets/Severity-Matrix\|Revisar Cheatsheet: Matriz de Severidad]] | Referencia |

**Hito de las semanas:** Poder ejecutar un playbook de phishing completo y documentar el incidente con timeline y reporte final.

---

### Autoevaluacion — Fase 3

> [!question] Preguntas de Repaso

- [ ] 1. Cual es la diferencia entre un SOC Analyst L1 y L2 en responsabilidades diarias?
- [ ] 2. Que significa MTTD y MTTR? Cual es un objetivo razonable para cada uno?
- [ ] 3. Escribe una query SPL que busque mas de 10 logins fallidos desde la misma IP en los ultimos 30 minutos
- [ ] 4. Que es una regla Sigma y por que es preferible a escribir queries especificas de cada SIEM?
- [ ] 5. Que es un IOC? Nombra 3 tipos con ejemplos concretos
- [ ] 6. Cuales son las 4 fases del ciclo NIST IR? Describe brevemente cada una
- [ ] 7. En que fase del ciclo IR se realiza la contencion? Que acciones tipicas incluye?
- [ ] 8. Que debe contener un reporte post-incidente y quien lo lee?

**Criterio para avanzar:** Deberias poder responder al menos 6 de 8 preguntas correctamente.

---

## Fase 4: Especializacion (Semanas 15-18)

> [!abstract] Objetivo de la Fase
> Profundizar en analisis de malware, forense digital y herramientas avanzadas. Estas habilidades te diferencian como candidato y te preparan para roles L2+ y certificaciones avanzadas.

### Semanas 15-16 — Malware Analysis

**Que aprenderas:** Tipos de malware, analisis estatico, analisis dinamico, sandbox, tecnicas de evasion
**Por que importa:** Muchos incidentes involucran malware. Analizarlo te permite entender el impacto y generar IOCs

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[11-Malware-Analysis/MOC-Malware-Analysis\|Leer MOC del modulo]] | Orientacion |
| [ ] | Lecciones de Fundamentos (tipos de malware, ciclo de vida, persistencia) | Lecciones |
| [ ] | Lecciones de Analisis Estatico (hashes, strings, PE headers, imports) | Lecciones |
| [ ] | Lecciones de Analisis Dinamico (sandbox, comportamiento, red, registry) | Lecciones |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-031-Malware-Basico\|Lab 031: Analisis de malware basico]] | Lab |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-032-Sandbox-Analysis\|Lab 032: Sandbox analysis]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-045-Malware-Investigation\|Lab 045: Investigacion completa de malware]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-049-Data-Exfiltration\|Lab 049: Analisis de exfiltracion]] | Lab |

**Hito de las semanas:** Poder tomar un archivo sospechoso, obtener su hash, analizarlo estatica y dinamicamente, y documentar los hallazgos con IOCs.

---

### Semanas 17-18 — Herramientas y Practica Avanzada

**Que aprenderas:** Wireshark avanzado, Nmap scripting, Sysinternals, YARA, Volatility, OSINT
**Por que importa:** Dominar las herramientas es lo que separa a un analista competente de uno excepcional

| Estado | Contenido | Tipo |
|--------|-----------|------|
| [ ] | [[12-Herramientas/MOC-Herramientas\|Leer MOC del modulo]] | Orientacion |
| [ ] | Lecciones de Herramientas Forenses (Volatility, Autopsy, hashing forense) | Lecciones |
| [ ] | Lecciones de Network Analysis (Wireshark avanzado, tcpdump, NetworkMiner) | Lecciones |
| [ ] | Lecciones de OSINT (herramientas, tecnicas, frameworks) | Lecciones |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-033-Wireshark-Avanzado\|Lab 033: Wireshark avanzado]] | Lab |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-034-Nmap-Avanzado\|Lab 034: Nmap avanzado]] | Lab |
| [ ] | [[Labs/Nivel-2-Intermedio/Lab-035-C2-Traffic\|Lab 035: Detectar trafico C2]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-042-Threat-Hunting\|Lab 042: Threat hunting exercise]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-046-YARA-Rules\|Lab 046: Reglas YARA]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-047-Memory-Forensics\|Lab 047: Forense de memoria]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-048-APT-Simulation\|Lab 048: Simulacion de APT]] | Lab |
| [ ] | [[Labs/Nivel-3-Avanzado/Lab-050-Full-Investigation\|Lab 050: Investigacion completa]] | Lab |
| [ ] | [[Recursos/Cheatsheets/Wireshark-Filters\|Revisar Cheatsheet: Wireshark Filters]] | Referencia |
| [ ] | [[Recursos/Cheatsheets/Nmap\|Revisar Cheatsheet: Nmap]] | Referencia |

**Hito de las semanas:** Completar el Lab 050 (investigacion completa) integrando todas las habilidades del curso.

---

### Autoevaluacion — Fase 4

> [!question] Preguntas de Repaso

- [ ] 1. Cual es la diferencia entre analisis estatico y dinamico de malware?
- [ ] 2. Que informacion puedes obtener de `strings` sobre un binario sospechoso?
- [ ] 3. Para que sirve YARA y como se estructura una regla?
- [ ] 4. Que es Volatility y en que escenarios lo usarias?
- [ ] 5. Que tipo de trafico puedes analizar con Wireshark que no aparece en los logs del SIEM?

**Criterio de finalizacion:** Deberias poder responder las 5 preguntas correctamente.

---

## Casos de Estudio (Practica Integradora)

Los casos de estudio son simulaciones de incidentes reales. Recomendamos hacerlos despues de completar la Fase 3.

| Estado | Caso | Tipo de Ataque | Habilidades que practica |
|--------|------|----------------|--------------------------|
| [ ] | [[Casos-Estudio/Phishing/Caso-001\|Caso 001]] | Credential Phishing O365 | Analisis de email, IOCs, triage |
| [ ] | [[Casos-Estudio/Phishing/Caso-002\|Caso 002]] | Spear Phishing a CEO | Header analysis, escalacion |
| [ ] | [[Casos-Estudio/Phishing/Caso-003\|Caso 003]] | Adjunto Malicioso | Sandbox, analisis de payload |
| [ ] | [[Casos-Estudio/Ransomware/Caso-010\|Caso 010]] | LockBit | Timeline, contencion, IR completo |
| [ ] | [[Casos-Estudio/Ransomware/Caso-011\|Caso 011]] | Ryuk via Emotet | Cadena de ataque, MITRE mapping |
| [ ] | [[Casos-Estudio/BruteForce/Caso-020\|Caso 020]] | SSH Brute Force | Deteccion en logs, hardening |
| [ ] | [[Casos-Estudio/BruteForce/Caso-021\|Caso 021]] | RDP Password Spray | Correlacion, bloqueo |
| [ ] | [[Casos-Estudio/Data-Exfiltration/Caso-030\|Caso 030]] | DNS Tunneling | Trafico anomalo, forense |
| [ ] | [[Casos-Estudio/Data-Exfiltration/Caso-031\|Caso 031]] | Cloud Storage Exfiltration | DLP, investigacion |

---

## Proximos Pasos (Despues del Curso)

### Certificaciones Recomendadas

| Prioridad | Certificacion | Enfoque | Prerequisito del curso |
|-----------|---------------|---------|------------------------|
| 1 | **CompTIA Security+** | Fundamentos de seguridad | Fases 1-2 |
| 2 | **BTL1** | Blue Team practico | Todo el curso |
| 3 | **Splunk Core User** | SIEM | Modulo 08 |
| 4 | **CySA+** | Analisis avanzado | Todo el curso |

### Practica Continua

| Plataforma | Que practicar |
|------------|---------------|
| [TryHackMe](https://tryhackme.com) | Completar paths SOC Level 1 y 2 |
| [LetsDefend](https://letsdefend.io) | Resolver alertas reales de SOC |
| [CyberDefenders](https://cyberdefenders.org) | CTFs Blue Team |
| [BTLO](https://blueteamlabs.online) | Labs de forense e IR |

### Construir tu Portafolio

Para destacar en entrevistas, documenta:
- Labs completados con capturas y explicaciones
- Write-ups de casos de estudio
- Reglas Sigma o YARA que hayas creado
- Dashboards SIEM que hayas disenado

---

> [!tip] Recuerda
> La ciberseguridad es un campo que requiere aprendizaje continuo. Este curso te da las bases, pero mantenerte actualizado leyendo blogs, siguiendo incidentes reales y practicando regularmente es esencial para crecer como profesional.
