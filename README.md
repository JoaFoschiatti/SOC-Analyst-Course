# SOC Analyst Learning Path

Curso completo y estructurado para convertirte en SOC Analyst L1/L2, desde fundamentos de IT hasta respuesta a incidentes y analisis de malware.

## Que es un SOC Analyst?

Un **SOC Analyst (Security Operations Center Analyst)** es el profesional encargado de monitorear, detectar y responder a amenazas de ciberseguridad en tiempo real dentro de una organizacion. Trabaja en un centro de operaciones de seguridad (SOC), donde analiza alertas de seguridad, investiga incidentes, y colabora con su equipo para proteger la infraestructura tecnologica.

### Niveles de un SOC Analyst

| Nivel | Rol | Responsabilidades principales |
|-------|-----|-------------------------------|
| **L1 - Triage Analyst** | Primer punto de contacto | Monitorear alertas, triage inicial, escalar incidentes, documentar hallazgos |
| **L2 - Incident Responder** | Investigador | Investigacion profunda, correlacion de eventos, contencion de amenazas, respuesta a incidentes |
| **L3 - Threat Hunter** | Especialista | Threat hunting proactivo, analisis de malware, forense digital, mejora de detecciones |

### Por que este curso?

Este curso esta disenado para darte una **formacion practica y completa**, cubriendo tanto la teoria como las habilidades tecnicas que se evaluan en entrevistas y certificaciones. Cada modulo incluye lecciones explicativas, laboratorios practicos y casos de estudio basados en incidentes reales.

---

## A quien va dirigido

- Personas que quieren iniciar una carrera en ciberseguridad
- Profesionales de IT que buscan transicionar a seguridad
- Estudiantes de sistemas, informatica o carreras afines
- Cualquier persona con interes en la defensa cibernetica (Blue Team)

## Prerequisitos

No se requiere experiencia previa en ciberseguridad, pero se recomienda:

- **Conocimientos basicos de informatica** (uso de computadoras, navegacion web)
- **Ingles tecnico basico** (muchas herramientas y documentacion estan en ingles)
- **Ganas de aprender y practicar** (los labs son fundamentales)
- **Una computadora con al menos 8GB de RAM** (para ejecutar maquinas virtuales)

---

## Contenido del Curso

| Componente | Cantidad | Descripcion |
|------------|----------|-------------|
| Modulos | 12 | Bloques tematicos con teoria progresiva |
| Lecciones | 120+ | Explicaciones detalladas de cada concepto |
| Labs Practicos | 37 | Ejercicios hands-on en 3 niveles de dificultad |
| Cheatsheets | 17 | Referencias rapidas para consulta diaria |
| Casos de Estudio | 9 | Incidentes reales analizados paso a paso |

---

## Estructura del Repositorio

```
SOC/
├── 00-Dashboard/              # Home y Progress Tracker
├── 01-Fundamentos-IT/         # Hardware, software, virtualizacion
├── 02-Redes/                  # OSI, TCP/IP, protocolos
├── 03-Sistemas-Operativos/    # Linux y Windows
├── 04-Seguridad-Fundamentos/  # CIA, criptografia, frameworks
├── 05-Tipos-Ataques/          # Phishing, malware, web, network
├── 06-Logs-Analisis/          # Windows/Linux logs, correlacion
├── 07-SOC-Operaciones/        # Roles, procesos, metricas
├── 08-SIEM/                   # Splunk, ELK, Wazuh
├── 09-Threat-Intelligence/    # IOCs, MITRE ATT&CK, hunting
├── 10-Incident-Response/      # Ciclo IR, playbooks
├── 11-Malware-Analysis/       # Analisis estatico/dinamico
├── 12-Herramientas/           # Wireshark, Nmap, Sysinternals
├── Labs/                      # 37 laboratorios practicos
│   ├── Nivel-1-Basico/        # 12 labs fundamentales
│   ├── Nivel-2-Intermedio/    # 15 labs de profundizacion
│   └── Nivel-3-Avanzado/      # 10 labs de especializacion
├── Casos-Estudio/             # 9 incidentes reales
│   ├── Phishing/              # 3 casos
│   ├── Ransomware/            # 2 casos
│   ├── BruteForce/            # 2 casos
│   └── Data-Exfiltration/     # 2 casos
├── Recursos/
│   ├── Cheatsheets/           # 17 referencias rapidas
│   └── Certificaciones/       # Roadmap de certificaciones
└── Templates/                 # Templates para notas
```

---

## Plan de Estudio Detallado (18 semanas)

### Metodologia de estudio

Cada semana sigue esta estructura recomendada:

1. **Leer la teoria** - Estudiar las lecciones del modulo correspondiente
2. **Tomar notas** - Usar Obsidian para crear tus propias notas y conexiones
3. **Hacer los labs** - Practicar cada concepto en un entorno controlado
4. **Revisar cheatsheets** - Consultar las referencias rapidas para consolidar
5. **Autoevaluacion** - Responder las preguntas de repaso al final de cada fase

> **Dedicacion recomendada:** 10-15 horas por semana (2-3 horas diarias entre semana)

---

### Fase 1: Fundamentos (Semanas 1-4)

> **Objetivo de la fase:** Construir una base solida en IT, redes y sistemas operativos. Sin estos fundamentos, es imposible entender las amenazas y defensas de ciberseguridad.

#### Semana 1 — Fundamentos de IT

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **01 - Fundamentos IT** | Como funciona una computadora, sistema binario y hexadecimal, diferencia entre hardware y software | Necesitas entender como funciona la tecnologia para poder protegerla. El sistema hexadecimal aparece constantemente en logs, direcciones MAC y analisis de malware |

**Labs de la semana:**
- Lab 001: Configurar VirtualBox (tu entorno de practica)
- Lab 002: Instalar Ubuntu en una VM

**Al finalizar la semana deberias poder:**
- Explicar la diferencia entre CPU, RAM y almacenamiento
- Convertir numeros entre binario, decimal y hexadecimal
- Tener un entorno virtualizado funcional para los labs

---

#### Semana 2 — Redes (Parte 1)

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **02 - Redes** (primera mitad) | Modelo OSI (7 capas), modelo TCP/IP, direccionamiento IP, subnetting | La mayoria de los ataques viajan por la red. Entender como fluyen los datos te permite detectar anomalias y comprender los logs de red |

**Labs de la semana:**
- Lab 003: Capturar trafico con Wireshark
- Lab 004: Analizar trafico HTTP

**Al finalizar la semana deberias poder:**
- Nombrar y explicar las 7 capas del modelo OSI
- Diferenciar TCP de UDP y sus casos de uso
- Calcular subredes basicas

---

#### Semana 3 — Redes (Parte 2)

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **02 - Redes** (segunda mitad) | Protocolos clave (DNS, HTTP/S, SMTP, FTP, SSH), puertos comunes, herramientas de red | Cada protocolo tiene comportamientos esperados. Conocerlos te permite identificar cuando algo no es normal (ej: trafico DNS sospechoso = posible exfiltracion) |

**Labs de la semana:**
- Lab 005: Analizar DNS queries
- Lab 015: Escaneo basico con Nmap

**Al finalizar la semana deberias poder:**
- Identificar los protocolos principales y sus puertos
- Reconocer trafico normal vs. anomalo en una captura
- Realizar un escaneo de red basico con Nmap

---

#### Semana 4 — Sistemas Operativos

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **03 - Sistemas Operativos** | Linux: linea de comandos, sistema de archivos, permisos, procesos. Windows: registry, Event Viewer, PowerShell, Active Directory basico | El 90% de los servidores corren Linux y el 80% de los endpoints corren Windows. Un SOC Analyst necesita moverse con fluidez en ambos para investigar incidentes |

**Labs de la semana:**
- Lab 006: Comandos esenciales de Linux
- Lab 007: PowerShell basico
- Lab 008: Windows Event Viewer

**Al finalizar la semana deberias poder:**
- Navegar el filesystem de Linux con la terminal
- Gestionar permisos, procesos y servicios en Linux
- Consultar el registro de Windows y Event Viewer
- Escribir comandos basicos de PowerShell

---

#### Autoevaluacion - Fase 1

Antes de continuar a la Fase 2, deberias poder responder estas preguntas:

1. Que hace la capa 4 (Transporte) del modelo OSI?
2. Cual es la diferencia entre TCP y UDP?
3. En que puerto corre el protocolo DNS? Y HTTPS?
4. Como se listan los archivos ocultos en Linux?
5. Que es el Windows Event Viewer y para que sirve?
6. Que ventajas ofrece la virtualizacion para ciberseguridad?

---

### Fase 2: Seguridad Core (Semanas 5-8)

> **Objetivo de la fase:** Entender los principios de seguridad, conocer los tipos de ataque mas comunes, y aprender a leer e interpretar logs de seguridad. Esta fase te da el vocabulario y el marco conceptual del SOC.

#### Semana 5 — Principios de Seguridad

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **04 - Seguridad Fundamentos** (primera mitad) | Triada CIA (Confidencialidad, Integridad, Disponibilidad), modelo AAA, principio de minimo privilegio, defensa en profundidad | Estos principios son la base de toda decision de seguridad. Se usan para clasificar incidentes, evaluar riesgos y disenar controles |

**Labs de la semana:**
- Lab 009: Hashing y verificacion de integridad
- Lab 010: Codificacion Base64

**Al finalizar la semana deberias poder:**
- Explicar CIA Triad con ejemplos practicos
- Diferenciar autenticacion, autorizacion y auditoria
- Calcular y verificar hashes de archivos

---

#### Semana 6 — Criptografia y Frameworks

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **04 - Seguridad Fundamentos** (segunda mitad) | Criptografia simetrica/asimetrica, certificados digitales, PKI. Frameworks: NIST CSF, ISO 27001, CIS Controls | La criptografia protege datos en transito y reposo. Los frameworks proporcionan la estructura que sigue una organizacion para implementar seguridad |

**Al finalizar la semana deberias poder:**
- Diferenciar cifrado simetrico de asimetrico
- Explicar como funciona HTTPS con certificados
- Nombrar los 5 pilares del NIST Cybersecurity Framework

---

#### Semana 7 — Tipos de Ataques

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **05 - Tipos de Ataques** | Ingenieria social (phishing, pretexting), ataques de red (MITM, ARP spoofing), ataques web (SQLi, XSS), tipos de malware (ransomware, trojanos, rootkits) | No puedes defender lo que no conoces. Como SOC Analyst, revisaras alertas de estos ataques todos los dias. Necesitas reconocerlos rapidamente |

**Labs de la semana:**
- Lab 011: Analizar email de phishing
- Lab 012: Identificar headers maliciosos

**Al finalizar la semana deberias poder:**
- Clasificar un ataque por su tipo y vector
- Identificar indicadores de phishing en un email
- Explicar como funciona un ataque man-in-the-middle
- Diferenciar tipos de malware por su comportamiento

---

#### Semana 8 — Logs y Analisis

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **06 - Logs y Analisis** | Logs de Linux (auth.log, syslog), Windows Event Logs (Event IDs criticos: 4624, 4625, 4688, 4720), logs de red (firewall, proxy), tecnicas de correlacion | Los logs son la materia prima del SOC Analyst. Todo incidente se investiga a traves de logs. Saber donde buscar y que buscar es la habilidad mas critica |

**Labs de la semana:**
- Lab 013: Analizar auth.log de Linux
- Lab 014: Investigar Event IDs de Windows

**Al finalizar la semana deberias poder:**
- Localizar y leer logs clave en Linux y Windows
- Reconocer Event IDs criticos de seguridad en Windows
- Correlacionar eventos entre multiples fuentes de logs
- Identificar patrones de ataque en logs (brute force, lateral movement)

---

#### Autoevaluacion - Fase 2

1. Que significa la "I" en la triada CIA?
2. Cual es la diferencia entre cifrado simetrico y asimetrico?
3. Nombra 3 tipos de ataque de ingenieria social
4. Que Event ID de Windows indica un login fallido?
5. Donde se registran los intentos de login en Linux?
6. Que es la correlacion de logs y por que es importante?

---

### Fase 3: Operaciones SOC (Semanas 9-14)

> **Objetivo de la fase:** Sumergirte en las operaciones reales de un SOC. Aprender a usar SIEM, investigar amenazas con threat intelligence, y responder a incidentes siguiendo procesos estandarizados. Esta es la fase mas extensa porque cubre las habilidades centrales del puesto.

#### Semana 9 — SOC Operaciones

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **07 - SOC Operaciones** | Que es un SOC, roles (L1/L2/L3), un dia tipico, flujo de alertas, triage, escalacion, documentacion, metricas (MTTD, MTTR), SLAs | Entender como funciona el SOC te prepara para tu primer dia de trabajo. Sabras que se espera de ti, como priorizar, cuando escalar y como documentar |

**Labs de la semana:**
- Lab 023: Triage simulado de alertas
- Lab 024: Documentar un incidente

**Al finalizar la semana deberias poder:**
- Describir el flujo completo de una alerta en el SOC
- Realizar triage basico (clasificar y priorizar alertas)
- Documentar un incidente de forma profesional
- Explicar las metricas MTTD, MTTR y MTTC

---

#### Semanas 10-11 — SIEM

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **08 - SIEM** | Que es un SIEM y como funciona (arquitectura, ingestion, normalizacion). Splunk SPL (basico a avanzado). ELK Stack (Kibana, KQL, Lucene). Wazuh. Reglas Sigma. Tuning de alertas | El SIEM es la herramienta principal del SOC Analyst. Pasaras la mayor parte de tu turno escribiendo queries, investigando alertas y creando detecciones en esta plataforma |

**Labs de la semana:**
- Lab 025: Primeras queries en Splunk
- Lab 026: Detectar brute force en Splunk
- Lab 027: Queries en Kibana/ELK
- Lab 041: Crear una regla Sigma

**Al finalizar estas semanas deberias poder:**
- Escribir queries SPL para buscar eventos especificos
- Crear dashboards y alertas en Splunk
- Realizar busquedas con KQL en Kibana
- Escribir una regla Sigma basica
- Reducir falsos positivos con tuning de reglas

---

#### Semana 12 — Threat Intelligence

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **09 - Threat Intelligence** | Fundamentos de TI, tipos de inteligencia (tactica, operacional, estrategica), IOCs (hashes, IPs, dominios), MITRE ATT&CK framework, introduccion a threat hunting | Threat Intelligence te da contexto. No basta con detectar una alerta; necesitas saber quien puede estar detras, que tacticas usa y que mas buscar en tu entorno |

**Labs de la semana:**
- Lab 028: Investigar IOCs en plataformas publicas
- Lab 029: Mapear un ataque a MITRE ATT&CK

**Al finalizar la semana deberias poder:**
- Investigar un IOC usando VirusTotal, AbuseIPDB y Shodan
- Navegar la matriz MITRE ATT&CK y mapear tecnicas
- Diferenciar inteligencia tactica de estrategica
- Enriquecer una alerta con contexto de threat intelligence

---

#### Semanas 13-14 — Incident Response

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **10 - Incident Response** | Ciclo NIST IR (Preparacion, Deteccion/Analisis, Contencion/Erradicacion/Recuperacion, Post-Incidente). Playbooks para phishing, malware, brute force y data breach. Documentacion, timelines, reportes finales | IR es donde todo se conecta. Cuando una alerta resulta ser un incidente real, necesitas saber exactamente que hacer paso a paso. Los playbooks te guian y la documentacion protege a la organizacion |

**Labs de la semana:**
- Lab 030: Triage completo de phishing
- Lab 043: Investigacion de incidente completo
- Lab 044: Respuesta a ransomware

**Al finalizar estas semanas deberias poder:**
- Seguir el ciclo NIST IR de principio a fin
- Ejecutar un playbook de respuesta a phishing
- Contener un incidente activo (aislar host, bloquear IOCs)
- Crear una timeline de incidente detallada
- Redactar un reporte post-incidente

---

#### Autoevaluacion - Fase 3

1. Cual es la diferencia entre un SOC Analyst L1 y L2?
2. Que significa MTTD y cual es un objetivo razonable?
3. Escribe una query SPL para buscar logins fallidos en Windows
4. Que es una regla Sigma y por que se usa?
5. Que es un IOC? Nombra 3 tipos
6. Cuales son las 4 fases del ciclo NIST IR?
7. En que momento de un incidente se realiza la contencion?
8. Que debe contener un reporte post-incidente?

---

### Fase 4: Especializacion (Semanas 15-18)

> **Objetivo de la fase:** Profundizar en habilidades avanzadas que te diferencian como candidato. Analisis de malware, forense digital y dominio de herramientas especializadas. Estas habilidades te preparan para roles L2+ y certificaciones avanzadas.

#### Semanas 15-16 — Malware Analysis

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **11 - Malware Analysis** | Tipos de malware, analisis estatico (sin ejecutar: hashes, strings, PE headers), analisis dinamico (en sandbox: comportamiento, red, registros), tecnicas de evasion, indicadores de compromiso | Muchos incidentes involucran malware. Saber analizarlo te permite determinar su impacto, identificar que sistemas estan comprometidos y generar IOCs para buscar mas infecciones |

**Labs de la semana:**
- Lab 031: Analisis de malware basico (strings, hashes)
- Lab 032: Sandbox analysis con herramientas online
- Lab 045: Investigacion completa de malware
- Lab 049: Analisis de exfiltracion de datos

**Al finalizar estas semanas deberias poder:**
- Calcular el hash de un archivo sospechoso y buscarlo en bases de datos
- Extraer strings relevantes de un binario
- Analizar el comportamiento de malware en un sandbox
- Identificar indicadores de C2 (Command and Control) en trafico de red

---

#### Semanas 17-18 — Herramientas y Practica Avanzada

| Modulo | Que aprenderas | Por que es importante |
|--------|----------------|----------------------|
| **12 - Herramientas** | Wireshark avanzado, Nmap avanzado, Sysinternals (Process Monitor, Process Explorer, Autoruns), YARA rules, Volatility (forense de memoria), herramientas OSINT | Dominar tus herramientas es lo que separa a un analista competente de uno excepcional. Estas herramientas se usan diariamente en el SOC |

**Labs de la semana:**
- Lab 033: Wireshark avanzado (filtros y analisis)
- Lab 034: Nmap avanzado (scripting)
- Lab 035: Detectar trafico C2
- Lab 042: Threat hunting exercise
- Lab 046-050: Labs avanzados de forense, YARA, APT y mas

**Al finalizar estas semanas deberias poder:**
- Analizar una captura de trafico completa con Wireshark
- Escribir reglas YARA para detectar malware
- Usar Volatility para forense de memoria
- Realizar un ejercicio de threat hunting de principio a fin

---

#### Autoevaluacion - Fase 4

1. Cual es la diferencia entre analisis estatico y dinamico de malware?
2. Que informacion puedes obtener del comando `strings` sobre un binario?
3. Para que sirve YARA?
4. Que es Volatility y cuando lo usarias?
5. Que tipo de informacion revelas con Wireshark que no ves en los logs de un SIEM?

---

## Casos de Estudio

Los casos de estudio son incidentes reales simplificados que te permiten practicar la investigacion completa:

| Tipo | Casos | Que practicaras |
|------|-------|-----------------|
| **Phishing** | Caso 001-003 | Analisis de emails, header inspection, identificacion de IOCs |
| **Ransomware** | Caso 010-011 | Timeline del ataque, contencion, recuperacion |
| **Brute Force** | Caso 020-021 | Deteccion en logs, bloqueo, hardening |
| **Data Exfiltration** | Caso 030-031 | DNS tunneling, deteccion de anomalias, forense |

---

## Laboratorios por Nivel

### Nivel 1 - Basico (12 labs)
**Objetivo:** Configurar tu entorno de trabajo y familiarizarte con las herramientas fundamentales.
- Configuracion del ambiente virtual
- Comandos esenciales de Linux y Windows
- Primeros pasos con Wireshark y Nmap
- Analisis basico de emails y logs

### Nivel 2 - Intermedio (15 labs)
**Objetivo:** Aplicar habilidades de investigacion y deteccion en escenarios realistas.
- Deteccion de ataques en logs (brute force, lateral movement)
- Queries en SIEM (Splunk, ELK)
- Triage de alertas y documentacion de incidentes
- Investigacion de IOCs y mapeo MITRE ATT&CK

### Nivel 3 - Avanzado (10 labs)
**Objetivo:** Simular investigaciones completas y desarrollar habilidades de especializacion.
- Creacion de reglas Sigma y YARA
- Threat hunting proactivo
- Respuesta completa a incidentes (ransomware, APTs)
- Forense de memoria con Volatility
- Analisis de exfiltracion de datos

---

## Uso con Obsidian

Este vault esta optimizado para [Obsidian](https://obsidian.md), una herramienta de gestion de conocimiento que permite crear notas interconectadas:

### Como empezar

1. Descarga e instala [Obsidian](https://obsidian.md)
2. Clona este repositorio: `git clone <url-del-repo>`
3. Abre Obsidian y selecciona "Open folder as vault"
4. Navega a la carpeta del repositorio y abrela
5. Comienza desde `00-Dashboard/Home.md`

### Plugins Recomendados

| Plugin | Para que sirve |
|--------|---------------|
| **Dataview** (requerido) | Genera tablas dinamicas de progreso y estadisticas |
| **Calendar** | Visualiza tu progreso dia a dia |
| **Kanban** | Gestiona tareas pendientes estilo tablero |

### Como navegar el curso

- Cada modulo tiene un archivo **MOC (Map of Content)** que actua como indice
- Los enlaces `[[doble corchete]]` conectan conceptos entre modulos
- Usa la **vista de grafo** para visualizar como se conectan los temas
- Marca las lecciones con `status: completed` conforme avanzas

---

## Certificaciones Recomendadas

Despues de completar este curso, estaras preparado para estas certificaciones:

### Nivel de Entrada (durante o justo despues del curso)

| Certificacion | Enfoque | Por que tomarla |
|---------------|---------|-----------------|
| **CompTIA Security+** | Seguridad general | La certificacion mas reconocida para entry-level. Cubre los fundamentos que aprendiste en las Fases 1-2 |
| **ISC2 CC** | Conceptos de seguridad | Certificacion gratuita, buen punto de partida |
| **Google Cybersecurity Certificate** | Fundamentos SOC | Certificacion accesible que cubre los basics |

### Nivel SOC Analyst (despues del curso)

| Certificacion | Enfoque | Por que tomarla |
|---------------|---------|-----------------|
| **BTL1 (Blue Team Level 1)** | Practica Blue Team | La mas relevante para SOC Analyst. Examen 100% practico |
| **CySA+** | Analisis de seguridad | Profundiza en deteccion y respuesta |
| **Splunk Core Certified User** | SIEM Splunk | Valida tu capacidad con la herramienta SIEM mas usada |
| **CCD (Certified CyberDefender)** | Blue Team | Certificacion practica enfocada en defensa |

### Nivel Avanzado (con experiencia)

| Certificacion | Enfoque | Por que tomarla |
|---------------|---------|-----------------|
| **BTL2** | Blue Team avanzado | Para roles L2/L3 |
| **GCIH** | Incident handling | Certificacion SANS, muy reconocida |
| **GCFA** | Forense avanzado | Especializacion en forense digital |

---

## Recursos Adicionales

### Plataformas de Practica

| Plataforma | Que ofrece |
|------------|-----------|
| [TryHackMe](https://tryhackme.com) | Paths de SOC Level 1 y 2 con labs guiados |
| [LetsDefend](https://letsdefend.io) | Practica con alertas reales de SOC |
| [CyberDefenders](https://cyberdefenders.org) | CTF enfocados en Blue Team |
| [BTLO](https://blueteamlabs.online) | Labs de investigacion forense |

### Herramientas Online

| Herramienta | Uso principal |
|-------------|---------------|
| [VirusTotal](https://virustotal.com) | Analisis de archivos, hashes, URLs e IPs |
| [CyberChef](https://gchq.github.io/CyberChef/) | Decodificacion, encoding, analisis de datos |
| [URLScan](https://urlscan.io) | Analisis seguro de URLs sospechosas |
| [Any.run](https://any.run) | Sandbox interactivo para malware |
| [Shodan](https://shodan.io) | Busqueda de dispositivos expuestos |
| [AbuseIPDB](https://abuseipdb.com) | Reputacion de direcciones IP |

---

## Licencia

Este material es para uso educativo.

---

Creado con Claude Code
