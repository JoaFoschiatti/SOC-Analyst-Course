# SOC Analyst Learning Path

Curso completo para convertirte en SOC Analyst L1/L2, desde fundamentos de IT hasta respuesta a incidentes.

## Contenido

| Componente | Cantidad |
|------------|----------|
| Modulos | 12 |
| Lecciones | 120+ |
| Labs Practicos | 37 |
| Cheatsheets | 17 |
| Casos de Estudio | 9 |

## Estructura

```
SOC/
├── 00-Dashboard/           # Home y Progress Tracker
├── 01-Fundamentos-IT/      # Hardware, software, virtualizacion
├── 02-Redes/               # OSI, TCP/IP, protocolos
├── 03-Sistemas-Operativos/ # Linux y Windows
├── 04-Seguridad-Fundamentos/ # CIA, criptografia, frameworks
├── 05-Tipos-Ataques/       # Phishing, malware, web, network
├── 06-Logs-Analisis/       # Windows/Linux logs, correlacion
├── 07-SOC-Operaciones/     # Roles, procesos, metricas
├── 08-SIEM/                # Splunk, ELK, Wazuh
├── 09-Threat-Intelligence/ # IOCs, MITRE ATT&CK, hunting
├── 10-Incident-Response/   # Ciclo IR, playbooks
├── 11-Malware-Analysis/    # Analisis estatico/dinamico
├── 12-Herramientas/        # Wireshark, Nmap, Sysinternals
├── Labs/                   # 37 laboratorios practicos
│   ├── Nivel-1-Basico/     # 12 labs
│   ├── Nivel-2-Intermedio/ # 15 labs
│   └── Nivel-3-Avanzado/   # 10 labs
├── Casos-Estudio/          # 9 casos reales
│   ├── Phishing/           # 3 casos
│   ├── Ransomware/         # 2 casos
│   ├── BruteForce/         # 2 casos
│   └── Data-Exfiltration/  # 2 casos
├── Recursos/
│   └── Cheatsheets/        # 17 referencias rapidas
└── Templates/              # Templates para notas
```

## Modulos

### Fase 1: Fundamentos (Semanas 1-4)
1. **Fundamentos IT** - Hardware, software, binario, virtualizacion
2. **Redes** - Modelo OSI, TCP/IP, protocolos, direccionamiento
3. **Sistemas Operativos** - Linux y Windows para seguridad

### Fase 2: Seguridad Core (Semanas 5-8)
4. **Seguridad Fundamentos** - CIA Triad, AAA, criptografia, frameworks
5. **Tipos de Ataques** - Phishing, malware, web attacks, network attacks
6. **Logs y Analisis** - Windows Event Logs, Linux logs, correlacion

### Fase 3: Operaciones SOC (Semanas 9-14)
7. **SOC Operaciones** - Roles, procesos, triage, metricas
8. **SIEM** - Splunk SPL, Elastic KQL, Wazuh, detection rules
9. **Threat Intelligence** - IOCs, MITRE ATT&CK, threat hunting
10. **Incident Response** - Ciclo NIST, playbooks, documentacion

### Fase 4: Especializacion (Semanas 15-18)
11. **Malware Analysis** - Analisis estatico y dinamico
12. **Herramientas** - Wireshark, Nmap, Sysinternals, YARA, Volatility

## Uso con Obsidian

Este vault esta optimizado para [Obsidian](https://obsidian.md):

1. Descarga e instala Obsidian
2. Clona este repositorio
3. Abre la carpeta SOC como vault en Obsidian
4. Navega desde `00-Dashboard/Home.md`

### Plugins Recomendados
- Dataview (queries dinamicas)
- Calendar (tracking de progreso)
- Kanban (gestion de tareas)

## Certificaciones Recomendadas

Despues de completar este curso:

1. **CompTIA Security+** - Certificacion fundamental
2. **BTL1 (Blue Team Level 1)** - Certificacion practica SOC
3. **CySA+** - Certificacion avanzada de analisis
4. **Splunk Core User** - Certificacion SIEM

## Recursos Adicionales

- [TryHackMe](https://tryhackme.com) - SOC Level 1 & 2 paths
- [LetsDefend](https://letsdefend.io) - Practica de alertas reales
- [CyberDefenders](https://cyberdefenders.org) - CTF Blue Team
- [BTLO](https://blueteamlabs.online) - Labs de investigacion

## Licencia

Este material es para uso educativo.

---

Creado con Claude Code
