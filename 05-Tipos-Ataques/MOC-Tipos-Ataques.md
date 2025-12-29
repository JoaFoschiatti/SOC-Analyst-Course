---
type: moc
module: 05-Tipos-Ataques
tags:
  - moc
  - ataques
  - amenazas
  - fase-2
---

# Tipos de Ataques

> [!info] Descripcion
> Conocer los diferentes tipos de ataques es fundamental para poder detectarlos. Este modulo cubre desde ataques de ingenieria social hasta ataques tecnicos avanzados.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Identificar tecnicas de phishing y social engineering
- [ ] Reconocer diferentes tipos de malware
- [ ] Entender ataques de red como MITM
- [ ] Conocer vulnerabilidades web comunes (OWASP)
- [ ] Detectar ataques de fuerza bruta y password attacks

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "05-Tipos-Ataques"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Social Engineering

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[05-Tipos-Ataques/01-Social-Engineering/Phishing\|Phishing]] | Emails maliciosos, tipos |
| 1.2 | [[05-Tipos-Ataques/01-Social-Engineering/Spear-Phishing\|Spear Phishing]] | Ataques dirigidos |
| 1.3 | [[05-Tipos-Ataques/01-Social-Engineering/Otras-Tecnicas\|Otras Tecnicas]] | Vishing, smishing, pretexting |

### 2. Network Attacks

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[05-Tipos-Ataques/02-Network-Attacks/MITM\|Man in the Middle]] | Intercepcion de comunicaciones |
| 2.2 | [[05-Tipos-Ataques/02-Network-Attacks/Sniffing\|Sniffing]] | Captura de trafico |
| 2.3 | [[05-Tipos-Ataques/02-Network-Attacks/DoS-DDoS\|DoS y DDoS]] | Denegacion de servicio |
| 2.4 | [[05-Tipos-Ataques/02-Network-Attacks/ARP-Spoofing\|ARP Spoofing]] | Envenenamiento de cache ARP |

### 3. Web Attacks

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[05-Tipos-Ataques/03-Web-Attacks/SQL-Injection\|SQL Injection]] | Inyeccion de SQL |
| 3.2 | [[05-Tipos-Ataques/03-Web-Attacks/XSS\|Cross-Site Scripting]] | Inyeccion de JavaScript |
| 3.3 | [[05-Tipos-Ataques/03-Web-Attacks/CSRF\|CSRF]] | Cross-Site Request Forgery |
| 3.4 | [[05-Tipos-Ataques/03-Web-Attacks/Directory-Traversal\|Directory Traversal]] | Acceso a archivos |

### 4. Malware

| # | Leccion | Descripcion |
|---|---------|-------------|
| 4.1 | [[05-Tipos-Ataques/04-Malware/Tipos-Malware\|Tipos de Malware]] | Virus, worms, trojans |
| 4.2 | [[05-Tipos-Ataques/04-Malware/Ransomware\|Ransomware]] | Cifrado y extorsion |
| 4.3 | [[05-Tipos-Ataques/04-Malware/RAT\|RAT]] | Remote Access Trojans |
| 4.4 | [[05-Tipos-Ataques/04-Malware/Cryptominers\|Cryptominers]] | Mineria maliciosa |

---

## Indicadores por Tipo de Ataque

### Phishing

```
- Remitente sospechoso
- URLs con errores ortograficos
- Urgencia artificial
- Archivos adjuntos inesperados
- Links a dominios extraños
```

### Malware

```
- Procesos desconocidos
- Alto uso de CPU/memoria
- Conexiones a IPs sospechosas
- Archivos en ubicaciones inusuales
- Persistencia (registry, scheduled tasks)
```

### Brute Force

```
- Multiples intentos de login fallidos
- Event ID 4625 (Windows)
- Patron de intentos secuenciales
- Origenes de IP inusuales
```

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-1-Basico/Lab-012-Analizar-Email-Phishing\|Lab 012]] | Analizar email de phishing |
| [[Labs/Nivel-2-Intermedio/Lab-021-Detectar-BruteForce\|Lab 021]] | Detectar brute force en logs |

---

## Recursos

- [[Recursos/Cheatsheets/IOCs-Por-Ataque\|Cheatsheet: IOCs por Tipo de Ataque]]
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## Siguiente Modulo

Continua con: [[06-Logs-Analisis/MOC-Logs-Analisis|Logs y Analisis]]
