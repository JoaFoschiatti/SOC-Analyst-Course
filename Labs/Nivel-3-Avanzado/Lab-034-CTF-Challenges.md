---
created: 2025-01-01
type: lab
level: 3
lab-number: 34
estimated-time: 120min
status: not-started
tags:
  - lab
  - ctf
  - practica
  - challenges
---

# Lab 034: CTF Challenges para SOC

## Objetivo

Practicar habilidades de SOC analyst a traves de challenges estilo CTF.

---

## Prerequisitos

- Conocimientos de modulos previos
- Herramientas de analisis instaladas
- Mentalidad de investigador

---

## Challenge 1: Phishing Investigation

### Scenario

Un empleado reporto un email sospechoso. Analiza los headers y responde las preguntas.

### Datos

```
Received: from mail.evil-corp.net (192.168.100.5)
        by mail.company.com (10.0.0.50)
        for <victim@company.com>; Mon, 1 Jan 2024 10:00:00 +0000
Received: from [45.33.100.200] (unknown [45.33.100.200])
        by mail.evil-corp.net (Postfix)
        for <victim@company.com>; Mon, 1 Jan 2024 09:59:55 +0000
From: "IT Support" <support@company-helpdesk.net>
Reply-To: real-attacker@evil.com
To: victim@company.com
Subject: Urgent: Password Reset Required
Date: Mon, 1 Jan 2024 09:59:50 +0000
X-Mailer: CustomMailer/1.0
MIME-Version: 1.0
Content-Type: text/html; charset="UTF-8"

<html>
<body>
<p>Dear Employee,</p>
<p>Your password will expire in 24 hours. Click below to reset:</p>
<a href="http://company-password-reset.xyz/reset?id=abc123">Reset Password</a>
<p>IT Support Team</p>
</body>
</html>
```

### Preguntas

```
Q1: Cual es la IP origen real del email?
Q2: Que dominio usa el atacante para spoofing?
Q3: A donde redirige el link malicioso?
Q4: Que red flag hay en Reply-To?
Q5: Que IOCs extraerias para bloquear?
```

### Formato de Respuesta

```
A1: [tu respuesta]
A2: [tu respuesta]
A3: [tu respuesta]
A4: [tu respuesta]
A5: [lista de IOCs]
```

---

## Challenge 2: Log Analysis

### Scenario

Detectaste actividad sospechosa en logs de Windows. Analiza y responde.

### Datos

```
Timestamp            EventID  User          Source_IP       Action
2024-01-01 10:00:00  4625     admin         192.168.1.100   Failed Login
2024-01-01 10:00:05  4625     admin         192.168.1.100   Failed Login
2024-01-01 10:00:10  4625     admin         192.168.1.100   Failed Login
2024-01-01 10:00:15  4625     admin         192.168.1.100   Failed Login
2024-01-01 10:00:20  4625     admin         192.168.1.100   Failed Login
2024-01-01 10:00:25  4625     administrator 192.168.1.100   Failed Login
2024-01-01 10:00:30  4625     administrator 192.168.1.100   Failed Login
2024-01-01 10:00:35  4624     administrator 192.168.1.100   Successful Login Type 10
2024-01-01 10:01:00  4688     administrator N/A             cmd.exe /c whoami
2024-01-01 10:01:15  4688     administrator N/A             net user hacker P@ss /add
2024-01-01 10:01:30  4688     administrator N/A             net localgroup administrators hacker /add
2024-01-01 10:02:00  4688     administrator N/A             reg add HKLM\...\Run /v backdoor /d C:\temp\mal.exe
2024-01-01 10:03:00  4624     hacker        192.168.1.100   Successful Login Type 10
```

### Preguntas

```
Q1: Que tipo de ataque fue el acceso inicial?
Q2: Que cuenta fue comprometida?
Q3: Que tecnica de persistence se uso?
Q4: Que cuenta backdoor se creo?
Q5: Mapea los eventos a MITRE ATT&CK (tacticas/tecnicas)
```

---

## Challenge 3: Network Forensics

### Scenario

Capturaste trafico de un host sospechoso. Analiza los datos.

### Datos (resumen de PCAP)

```
# DNS Queries
10:00:00 192.168.1.50 -> 8.8.8.8 DNS Query: update-service.evil.xyz
10:00:01 8.8.8.8 -> 192.168.1.50 DNS Response: 45.33.100.150

# HTTP Traffic
10:00:02 192.168.1.50 -> 45.33.100.150 GET /gate.php?id=ABC123
10:00:03 45.33.100.150 -> 192.168.1.50 HTTP 200 OK (Content-Length: 45678)

# Periodic Traffic (every 5 minutes)
10:05:00 192.168.1.50 -> 45.33.100.150 POST /beacon (32 bytes)
10:05:01 45.33.100.150 -> 192.168.1.50 HTTP 200 (64 bytes)
10:10:00 192.168.1.50 -> 45.33.100.150 POST /beacon (32 bytes)
10:10:01 45.33.100.150 -> 192.168.1.50 HTTP 200 (64 bytes)
10:15:00 192.168.1.50 -> 45.33.100.150 POST /beacon (32 bytes)

# Large Data Transfer
10:20:00 192.168.1.50 -> 45.33.100.150 POST /upload (15MB)
```

### Preguntas

```
Q1: Cual es el dominio C2?
Q2: Cual es la IP del C2?
Q3: Que patron de beaconing observas?
Q4: Que indican los 15MB de upload?
Q5: Que IOCs extraerias?
```

---

## Challenge 4: Malware Analysis

### Scenario

Encontraste un archivo sospechoso. Analiza la informacion proporcionada.

### Datos

```
Filename: update.exe
Size: 245,760 bytes
MD5: a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4
SHA256: 1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef

Strings extraidos:
- "cmd.exe /c"
- "powershell -enc"
- "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
- "update-service.evil.xyz"
- "Mozilla/5.0"
- "taskkill /f /im defender"
- "WScript.Shell"
- "/beacon"

Imports:
- kernel32.dll: VirtualAlloc, WriteProcessMemory, CreateRemoteThread
- ws2_32.dll: socket, connect, send, recv
- advapi32.dll: RegSetValueExA

PE Sections:
- .text (entropy: 6.2)
- .rdata (entropy: 4.1)
- .data (entropy: 5.8)
- .rsrc (entropy: 7.9)
```

### Preguntas

```
Q1: Que tipo de malware parece ser?
Q2: Que tecnica de inyeccion sugieren los imports?
Q3: Que mecanismo de persistence tiene?
Q4: Que seccion probablemente esta encrypted?
Q5: Que C2 domain usa?
```

---

## Challenge 5: Incident Timeline

### Scenario

Reconstruye la timeline del ataque basado en los eventos.

### Datos (desordenados)

```
A) 10:15 - Email recibido con attachment "invoice.xlsm"
B) 10:45 - Conexion saliente a 45.33.100.150:443
C) 10:30 - Registry key Run modificada
D) 10:20 - Excel.exe spawns powershell.exe -enc ...
E) 10:50 - Logon desde WS-01 a FILE-SERVER via RDP
F) 10:16 - Usuario abre attachment en Outlook
G) 11:00 - 5GB transferidos a IP externa
H) 10:55 - Acceso a shares \\FILE-SERVER\Finance$
I) 10:25 - Archivo C:\Users\...\Temp\update.exe creado
```

### Preguntas

```
Q1: Ordena los eventos cronologicamente (A-I)
Q2: Cual fue el vector de entrada?
Q3: Que tecnica de lateral movement se uso?
Q4: Hubo exfiltracion? Que datos?
Q5: Mapea a fases de kill chain
```

---

## Challenge 6: Detection Engineering

### Scenario

Crea reglas de deteccion basadas en el escenario.

### Requerimiento

Basado en Challenge 5, crea:

```
1. Splunk query para detectar el initial access
2. Splunk query para detectar el C2
3. Sigma rule para la persistence
4. YARA rule para el malware
```

### Template

```spl
# Query 1: Initial Access
[tu query aqui]

# Query 2: C2 Detection
[tu query aqui]
```

```yaml
# Sigma Rule
title: [nombre]
[tu regla completa]
```

```yara
# YARA Rule
rule Challenge_Malware {
    [tu regla completa]
}
```

---

## Challenge 7: Memory Analysis

### Scenario

Analiza el output de Volatility.

### Datos

```
# pslist output
PID    PPID   Name              CreateTime
4      0      System            2024-01-01 09:00:00
356    4      smss.exe          2024-01-01 09:00:01
544    356    csrss.exe         2024-01-01 09:00:05
600    356    wininit.exe       2024-01-01 09:00:06
620    600    services.exe      2024-01-01 09:00:07
2480   620    svchost.exe       2024-01-01 09:05:00
3156   2480   cmd.exe           2024-01-01 10:20:00
3200   3156   powershell.exe    2024-01-01 10:20:05
4500   620    svchst.exe        2024-01-01 10:25:00

# netscan output
Proto  Local            Remote            State      PID   Process
TCP    192.168.1.50:49235  45.33.100.150:443  ESTABLISHED  4500  svchst.exe
TCP    192.168.1.50:49240  10.0.1.100:3389    ESTABLISHED  2480  svchost.exe

# malfind output
Process: svchst.exe (PID 4500)
VAD: 0x1000000 - 0x1010000
Protection: PAGE_EXECUTE_READWRITE
Found MZ header at 0x1000000
```

### Preguntas

```
Q1: Que proceso es sospechoso y por que?
Q2: Que parent-child relationship es anomala?
Q3: Que conexion es C2?
Q4: Que indica el output de malfind?
Q5: Que acciones de IR recomendarias?
```

---

## Respuestas (Verificar despues de intentar)

### Challenge 1 Answers

```
A1: 45.33.100.200
A2: company-helpdesk.net (parecido a company.com)
A3: http://company-password-reset.xyz/reset?id=abc123
A4: Reply-To va a dominio diferente (evil.com)
A5:
    - IP: 45.33.100.200
    - Domain: company-helpdesk.net, company-password-reset.xyz, evil.com
    - Email: real-attacker@evil.com
```

### Challenge 2 Answers

```
A1: Brute force (password spraying)
A2: administrator
A3: Registry Run key
A4: hacker
A5:
    - T1110.003 Password Spraying (Credential Access)
    - T1078 Valid Accounts (Initial Access)
    - T1059.003 Windows Command Shell (Execution)
    - T1136.001 Create Local Account (Persistence)
    - T1547.001 Registry Run Keys (Persistence)
```

---

## Recursos CTF

```
Plataformas:
- CyberDefenders.org
- LetsDefend.io
- TryHackMe SOC Analyst path
- Blue Team Labs Online

Datasets:
- BOTS (Boss of the SOC) - Splunk
- SecRepo.com
- Malware Traffic Analysis

Practice:
- Any.Run (malware analysis)
- Hybrid Analysis
```
