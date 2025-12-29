---
type: moc
tags:
  - moc
  - labs
  - practica
---

# Labs

> [!info] Descripcion
> Practicas hands-on organizadas por nivel de dificultad. Cada lab incluye objetivos, pasos detallados y preguntas para validar tu aprendizaje.

---

## Estadisticas

```dataview
TABLE WITHOUT ID
  difficulty as "Nivel",
  length(filter(rows, (r) => r.status = "completed")) as "Completados",
  length(rows) as "Total"
FROM "Labs"
WHERE type = "lab"
GROUP BY difficulty
```

---

## Nivel 1: Basico

Labs fundamentales para principiantes.

| # | Lab | Modulo | Tiempo Est. |
|---|-----|--------|-------------|
| 001 | [[Labs/Nivel-1-Basico/Lab-001-Setup-VirtualBox\|Setup VirtualBox]] | Fundamentos | 1h |
| 002 | [[Labs/Nivel-1-Basico/Lab-002-Instalar-Ubuntu\|Instalar Ubuntu]] | Fundamentos | 1h |
| 003 | [[Labs/Nivel-1-Basico/Lab-003-Captura-Wireshark\|Primera Captura Wireshark]] | Redes | 1h |
| 004 | [[Labs/Nivel-1-Basico/Lab-004-Analisis-HTTP\|Analisis Trafico HTTP]] | Redes | 1.5h |
| 005 | [[Labs/Nivel-1-Basico/Lab-005-DNS-Queries\|Investigar DNS]] | Redes | 1h |
| 006 | [[Labs/Nivel-1-Basico/Lab-006-Linux-Navegacion\|Navegacion Linux]] | Sistemas | 1h |
| 007 | [[Labs/Nivel-1-Basico/Lab-007-Linux-Logs\|Analizar Logs Linux]] | Sistemas | 1.5h |
| 008 | [[Labs/Nivel-1-Basico/Lab-008-PowerShell-Basico\|PowerShell Basico]] | Sistemas | 1h |
| 009 | [[Labs/Nivel-1-Basico/Lab-009-Event-Viewer\|Explorar Event Viewer]] | Logs | 1.5h |
| 010 | [[Labs/Nivel-1-Basico/Lab-010-Hash-Verification\|Verificar Hashes]] | Seguridad | 30m |
| 011 | [[Labs/Nivel-1-Basico/Lab-011-Base64-Decode\|Decodificar Base64]] | Seguridad | 30m |
| 012 | [[Labs/Nivel-1-Basico/Lab-012-Analizar-Email-Phishing\|Analizar Email Phishing]] | Ataques | 1.5h |
| 013 | [[Labs/Nivel-1-Basico/Lab-013-Analizar-Auth-Log\|Analizar auth.log]] | Logs | 1h |
| 014 | [[Labs/Nivel-1-Basico/Lab-014-Windows-Event-IDs\|Buscar Event IDs]] | Logs | 1h |
| 015 | [[Labs/Nivel-1-Basico/Lab-015-Nmap-Basico\|Nmap Basico]] | Herramientas | 1h |

---

## Nivel 2: Intermedio

Labs que requieren conocimientos previos y combinan multiples skills.

| # | Lab | Modulo | Tiempo Est. |
|---|-----|--------|-------------|
| 021 | [[Labs/Nivel-2-Intermedio/Lab-021-Detectar-BruteForce\|Detectar Brute Force]] | Logs | 2h |
| 022 | [[Labs/Nivel-2-Intermedio/Lab-022-Correlacion-Logs\|Correlacion de Eventos]] | Logs | 2h |
| 023 | [[Labs/Nivel-2-Intermedio/Lab-023-Triage-Simulado\|Triage Simulado]] | SOC | 2h |
| 024 | [[Labs/Nivel-2-Intermedio/Lab-024-Documentar-Incidente\|Documentar Incidente]] | SOC | 1.5h |
| 025 | [[Labs/Nivel-2-Intermedio/Lab-025-Splunk-Basico\|Splunk Queries Basicas]] | SIEM | 2h |
| 026 | [[Labs/Nivel-2-Intermedio/Lab-026-Detectar-Bruteforce-Splunk\|Detectar Brute Force Splunk]] | SIEM | 2h |
| 027 | [[Labs/Nivel-2-Intermedio/Lab-027-ELK-Queries\|Queries en Kibana]] | SIEM | 2h |
| 028 | [[Labs/Nivel-2-Intermedio/Lab-028-IOC-Lookup\|Investigar IOCs]] | TI | 1.5h |
| 029 | [[Labs/Nivel-2-Intermedio/Lab-029-MITRE-Mapping\|Mapear a MITRE]] | TI | 1.5h |
| 030 | [[Labs/Nivel-2-Intermedio/Lab-030-Triage-Phishing\|Triage de Phishing]] | IR | 2h |
| 031 | [[Labs/Nivel-2-Intermedio/Lab-031-Analisis-Estatico\|Analisis Estatico Malware]] | Malware | 2h |
| 032 | [[Labs/Nivel-2-Intermedio/Lab-032-Sandbox-Analysis\|Analisis en Sandbox]] | Malware | 1.5h |
| 033 | [[Labs/Nivel-2-Intermedio/Lab-033-Wireshark-Avanzado\|Wireshark Avanzado]] | Herramientas | 2h |
| 034 | [[Labs/Nivel-2-Intermedio/Lab-034-Nmap-Scan\|Nmap Avanzado]] | Herramientas | 1.5h |
| 035 | [[Labs/Nivel-2-Intermedio/Lab-035-C2-Traffic\|Detectar C2 Traffic]] | TI | 2h |

---

## Nivel 3: Avanzado

Labs complejos que simulan escenarios reales.

| # | Lab | Modulo | Tiempo Est. |
|---|-----|--------|-------------|
| 041 | [[Labs/Nivel-3-Avanzado/Lab-041-Sigma-Rule\|Crear Regla Sigma]] | SIEM | 2.5h |
| 042 | [[Labs/Nivel-3-Avanzado/Lab-042-Threat-Hunting\|Ejercicio Threat Hunting]] | TI | 3h |
| 043 | [[Labs/Nivel-3-Avanzado/Lab-043-IR-Completo\|Incidente Completo]] | IR | 4h |
| 044 | [[Labs/Nivel-3-Avanzado/Lab-044-Ransomware-IR\|Respuesta Ransomware]] | IR | 4h |
| 045 | [[Labs/Nivel-3-Avanzado/Lab-045-Malware-Full\|Analisis Malware Completo]] | Malware | 4h |
| 046 | [[Labs/Nivel-3-Avanzado/Lab-046-YARA-Rules\|Crear Reglas YARA]] | Herramientas | 2h |
| 047 | [[Labs/Nivel-3-Avanzado/Lab-047-Memory-Forensics\|Memory Forensics]] | Herramientas | 3h |
| 048 | [[Labs/Nivel-3-Avanzado/Lab-048-APT-Simulation\|APT Simulation]] | IR | 5h |
| 049 | [[Labs/Nivel-3-Avanzado/Lab-049-Data-Exfil\|Detectar Exfiltracion]] | IR | 3h |
| 050 | [[Labs/Nivel-3-Avanzado/Lab-050-Full-Investigation\|Investigacion Completa]] | IR | 5h |

---

## Plataformas de Practica

| Plataforma | Tipo | Nivel | Link |
|------------|------|-------|------|
| TryHackMe | Guiado | Principiante+ | [tryhackme.com](https://tryhackme.com) |
| LetsDefend | SOC Real | Intermedio | [letsdefend.io](https://letsdefend.io) |
| CyberDefenders | CTF | Intermedio+ | [cyberdefenders.org](https://cyberdefenders.org) |
| Blue Team Labs | Challenges | Todos | [blueteamlabs.online](https://blueteamlabs.online) |
| RangeForce | Enterprise | Intermedio | [rangeforce.com](https://rangeforce.com) |

---

## CTF WriteUps

Documentacion de CTFs completados:

```dataview
LIST
FROM "Labs/CTF-WriteUps"
SORT file.name ASC
```

---

## Consejos para Labs

> [!tip] Antes de empezar
> - Lee completamente el lab antes de iniciar
> - Prepara el ambiente necesario
> - Ten a mano las cheatsheets relevantes

> [!warning] Durante el lab
> - Documenta todo lo que haces
> - Toma screenshots
> - No te saltes pasos

> [!success] Al terminar
> - Responde todas las preguntas
> - Revisa tus notas
> - Actualiza tu confianza en el topic
