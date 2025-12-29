---
created: 2025-01-01
type: lesson
module: 06-Logs-Analisis
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - logs
  - firewall
  - network
---

# Firewall Logs

## Resumen

> [!abstract] En una frase
> Los logs de firewall registran todas las conexiones permitidas y bloqueadas, siendo fundamentales para detectar intentos de intrusion, escaneos y trafico C2.

---

## Tipos de Firewalls

```
Host-based:
- Windows Firewall
- iptables/nftables (Linux)
- pf (BSD/macOS)

Network-based:
- Cisco ASA
- Palo Alto
- Fortinet FortiGate
- pfSense
- Check Point
```

---

## Formato Comun de Log

```
Campos tipicos:
- Timestamp
- Source IP
- Source Port
- Destination IP
- Destination Port
- Protocol (TCP/UDP/ICMP)
- Action (Allow/Deny/Drop)
- Rule matched
- Bytes/Packets
- Direction (Inbound/Outbound)
```

---

## Windows Firewall

### Habilitar Logging

```powershell
# Via PowerShell
Set-NetFirewallProfile -Profile Domain,Public,Private -LogAllowed True -LogBlocked True -LogFileName "%systemroot%\system32\LogFiles\Firewall\pfirewall.log"
```

### Ubicacion

```
%systemroot%\System32\LogFiles\Firewall\pfirewall.log
```

### Formato

```
#Version: 1.5
#Fields: date time action protocol src-ip dst-ip src-port dst-port size tcpflags tcpsyn tcpack tcpwin icmptype icmpcode info path

2025-01-15 10:30:45 DROP TCP 192.168.1.100 10.0.0.1 54321 445 0 - 0 0 0 - - - RECEIVE
2025-01-15 10:30:46 ALLOW TCP 192.168.1.100 10.0.0.1 54322 80 0 - 0 0 0 - - - SEND
```

### Analisis

```powershell
# Ver bloqueados
Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log | Select-String "DROP"

# Contar por IP origen
Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log |
    Select-String "DROP" |
    ForEach-Object { ($_ -split " ")[4] } |
    Group-Object |
    Sort-Object Count -Descending
```

---

## iptables (Linux)

### Habilitar Logging

```bash
# Logear paquetes dropped
iptables -A INPUT -j LOG --log-prefix "IPTables-Dropped: " --log-level 4

# Logear antes de drop
iptables -A INPUT -j LOG --log-prefix "FW-IN: "
iptables -A INPUT -j DROP
```

### Ubicacion

```
/var/log/messages (RHEL)
/var/log/syslog (Debian)
/var/log/kern.log
```

### Formato

```
Jan 15 10:30:45 server kernel: IPTables-Dropped: IN=eth0 OUT= MAC=aa:bb:cc:dd:ee:ff:11:22:33:44:55:66:08:00 SRC=192.168.1.100 DST=10.0.0.1 LEN=60 TOS=0x00 PREC=0x00 TTL=64 ID=54321 DF PROTO=TCP SPT=54321 DPT=22 WINDOW=14600 RES=0x00 SYN URGP=0
```

### Analisis

```bash
# Paquetes dropped
grep "IPTables-Dropped" /var/log/messages

# Top IPs bloqueadas
grep "IPTables-Dropped" /var/log/messages | grep -oE 'SRC=[0-9.]+' | sort | uniq -c | sort -rn

# Por puerto destino
grep "IPTables-Dropped" /var/log/messages | grep -oE 'DPT=[0-9]+' | sort | uniq -c | sort -rn
```

---

## Palo Alto

### Formato Traffic Log

```
TRAFFIC,2025/01/15 10:30:45,192.168.1.100,10.0.0.1,0.0.0.0,0.0.0.0,allow-web,user1,web-browsing,vsys1,trust,untrust,ethernet1/1,ethernet1/2,Forward-Log,2025/01/15 10:30:45,12345,1,54321,443,0,0,0x0,tcp,allow,1234,1000,234,5,2025/01/15 10:30:40,0,any,0,0,0,0
```

### Campos Importantes

```
- Action: allow, deny, drop
- Source/Destination Zone
- Application identified
- User if available
- Bytes sent/received
- Session duration
```

### Syslog a SIEM

```
Configurar Palo Alto para enviar a syslog/SIEM
- Device → Server Profiles → Syslog
- Configurar destination
- Objects → Log Forwarding → crear profile
```

---

## Indicadores Sospechosos

### Scanning

```
Patron:
- Muchas conexiones bloqueadas desde misma IP
- Multiples puertos destino
- Poco tiempo entre intentos

Buscar:
grep "DROP" firewall.log | awk '{print $5}' | sort | uniq -c | sort -rn | head
```

### Port Scan

```
Una IP intentando multiples puertos:
grep "192.168.1.100" firewall.log | awk '{print $8}' | sort -u | wc -l
# Si > 100 puertos diferentes = probable scan
```

### C2 Beacons

```
Conexiones salientes periodicas:
- Misma IP destino
- Intervalos regulares
- Puertos no estandar
```

### Lateral Movement

```
Conexiones internas inesperadas:
- Workstation a workstation en puertos admin
- 445 (SMB), 3389 (RDP), 5985 (WinRM)
```

---

## Queries Utiles

### Splunk

```
# Top blocked sources
index=firewall action=blocked
| stats count by src_ip
| sort -count
| head 10

# Port scan detection
index=firewall action=blocked
| stats dc(dest_port) as ports count by src_ip
| where ports > 100

# Outbound to unusual ports
index=firewall action=allowed direction=outbound
| where dest_port NOT IN (80, 443, 53, 22, 25)
| stats count by src_ip, dest_ip, dest_port
```

### Grep/AWK

```bash
# Conexiones salientes permitidas a puertos raros
grep "ALLOW" firewall.log | grep "SEND" | awk '$8 !~ /^(80|443|53|22)$/ {print $5, $8}' | sort | uniq -c | sort -rn
```

---

## Relevancia SOC

### Triaje de Alertas

```
1. Verificar si IP es conocida maliciosa
   - Threat intel feeds
   - VirusTotal

2. Determinar si ataque fue exitoso
   - Conexion permitida o bloqueada?
   - Hay trafico de respuesta?

3. Evaluar impacto
   - Que sistemas fueron objetivo?
   - Que servicio?

4. Correlacionar
   - Otros intentos de misma IP?
   - Otros sistemas afectados?
```

### Alertas a Configurar

```
✓ >100 conexiones bloqueadas de misma IP en 5 min
✓ Conexion saliente a IP en blocklist
✓ Conexion a puertos C2 conocidos (4444, 5555, 8080)
✓ Trafico interno a puertos admin desde workstations
```

---

## Preguntas de Repaso

1. **Que campos son esenciales en un log de firewall?**
2. **Como detectas un port scan en logs de firewall?**
3. **Que puertos indicarian lateral movement en trafico interno?**

