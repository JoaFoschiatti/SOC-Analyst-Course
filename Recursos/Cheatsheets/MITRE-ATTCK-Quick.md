---
created: 2025-01-01
type: cheatsheet
tags:
  - cheatsheet
  - mitre
  - attack
  - framework
---

# MITRE ATT&CK Quick Reference

## Tacticas (Orden de Kill Chain)

| ID | Tactica | Descripcion |
|----|---------|-------------|
| TA0043 | Reconnaissance | Recolectar info del target |
| TA0042 | Resource Development | Establecer recursos para ataque |
| TA0001 | Initial Access | Entrar a la red |
| TA0002 | Execution | Ejecutar codigo |
| TA0003 | Persistence | Mantener acceso |
| TA0004 | Privilege Escalation | Obtener mas permisos |
| TA0005 | Defense Evasion | Evitar deteccion |
| TA0006 | Credential Access | Robar credenciales |
| TA0007 | Discovery | Mapear el ambiente |
| TA0008 | Lateral Movement | Moverse en la red |
| TA0009 | Collection | Recolectar datos |
| TA0011 | Command and Control | Comunicar con C2 |
| TA0010 | Exfiltration | Extraer datos |
| TA0040 | Impact | Causar dano |

## Tecnicas Criticas por Tactica

### Initial Access (TA0001)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1566.001 | Spearphishing Attachment | Email + attachment sospechoso |
| T1566.002 | Spearphishing Link | Email + link malicioso |
| T1190 | Exploit Public-Facing App | Logs de web server, exploits |
| T1133 | External Remote Services | RDP/VPN desde IP externa |

### Execution (TA0002)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1059.001 | PowerShell | powershell.exe, -enc, downloadstring |
| T1059.003 | Windows Command Shell | cmd.exe /c |
| T1204.002 | Malicious File | Office spawning cmd/ps |
| T1047 | WMI | wmic process call create |

### Persistence (TA0003)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1547.001 | Registry Run Keys | HKCU/HKLM Run keys |
| T1053.005 | Scheduled Task | schtasks /create |
| T1543.003 | Windows Service | sc create, Event 7045 |
| T1136.001 | Local Account | net user /add |

### Privilege Escalation (TA0004)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1055 | Process Injection | VirtualAllocEx, WriteProcessMemory |
| T1068 | Exploitation for Priv Esc | Kernel exploits |
| T1078 | Valid Accounts | Uso de cuentas legitimas |

### Defense Evasion (TA0005)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1027 | Obfuscated Files | Base64, encoding |
| T1562.001 | Disable Security Tools | Stopping AV services |
| T1070.001 | Clear Windows Event Logs | Event 1102 |
| T1218.011 | Rundll32 | rundll32.exe con DLL sospechosa |

### Credential Access (TA0006)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1003.001 | LSASS Memory | Sysmon 10 a lsass.exe |
| T1003.002 | SAM | reg save HKLM\SAM |
| T1110.001 | Password Guessing | Multiples Event 4625 |
| T1558.003 | Kerberoasting | Event 4769, TGS requests |

### Discovery (TA0007)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1087 | Account Discovery | net user, net group |
| T1082 | System Information | systeminfo, hostname |
| T1083 | File and Directory | dir, tree |
| T1016 | Network Config | ipconfig, route |

### Lateral Movement (TA0008)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1021.001 | Remote Desktop | Logon Type 10, RDP |
| T1021.002 | SMB/Admin Shares | C$, ADMIN$ access |
| T1047 | WMI | wmic /node: |
| T1570 | Lateral Tool Transfer | PsExec, file copy |

### Command and Control (TA0011)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1071.001 | Web Protocols | HTTP/HTTPS beaconing |
| T1071.004 | DNS | DNS tunneling, TXT queries |
| T1105 | Ingress Tool Transfer | curl, wget, certutil |
| T1572 | Protocol Tunneling | Encapsulated traffic |

### Exfiltration (TA0010)
| ID | Tecnica | Indicadores |
|----|---------|-------------|
| T1041 | Exfil Over C2 | Large POST requests |
| T1567.002 | Exfil to Cloud | Upload a Dropbox, Drive |
| T1048 | Exfil Over Alt Protocol | DNS, ICMP exfil |

## Data Sources

```
Process: Process Creation (Sysmon 1, 4688)
Network: Network Connection (Sysmon 3, Firewall)
File: File Creation/Modification (Sysmon 11)
Registry: Registry Modification (Sysmon 13)
Auth: Logon Events (4624, 4625)
Command: Command Execution (4688, PS logging)
```

## Detection por Prioridad

### Prioridad Alta (Detectar siempre)
- T1003 - Credential Dumping
- T1059.001 - PowerShell
- T1547.001 - Registry Run Keys
- T1053.005 - Scheduled Tasks
- T1021.001 - RDP
- T1070.001 - Log Clearing

### Prioridad Media
- T1082 - System Discovery
- T1083 - File Discovery
- T1057 - Process Discovery
- T1018 - Remote System Discovery

## Links Utiles

```
ATT&CK Matrix: attack.mitre.org
ATT&CK Navigator: mitre-attack.github.io/attack-navigator
CAR: car.mitre.org
D3FEND: d3fend.mitre.org
```
