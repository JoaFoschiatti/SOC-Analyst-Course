---
type: moc
module: 09-Threat-Intelligence
tags:
  - moc
  - threat-intel
  - mitre
  - iocs
  - fase-3
---

# Threat Intelligence

> [!info] Descripcion
> Threat Intelligence te permite entender a tus adversarios. Aprenderas sobre IOCs, el framework MITRE ATT&CK, y como usar esta informacion para detectar y prevenir ataques.

---

## Objetivos del Modulo

Al completar este modulo seras capaz de:

- [ ] Definir que es Threat Intelligence
- [ ] Identificar y clasificar IOCs
- [ ] Navegar el framework MITRE ATT&CK
- [ ] Usar la Cyber Kill Chain
- [ ] Realizar Threat Hunting basico
- [ ] Utilizar fuentes de inteligencia

---

## Progreso

```dataview
TABLE WITHOUT ID
  file.link as "Leccion",
  status as "Estado",
  difficulty as "Nivel"
FROM "09-Threat-Intelligence"
WHERE type = "lesson"
SORT lesson ASC
```

---

## Contenido

### 1. Fundamentos de TI

| # | Leccion | Descripcion |
|---|---------|-------------|
| 1.1 | [[09-Threat-Intelligence/01-Fundamentos-TI/Que-es-TI\|Que es Threat Intelligence]] | Definicion y tipos |
| 1.2 | [[09-Threat-Intelligence/01-Fundamentos-TI/Piramide-Dolor\|Piramide del Dolor]] | Valor de los indicadores |
| 1.3 | [[09-Threat-Intelligence/01-Fundamentos-TI/Ciclo-Inteligencia\|Ciclo de Inteligencia]] | Proceso TI |

### 2. IOCs

| # | Leccion | Descripcion |
|---|---------|-------------|
| 2.1 | [[09-Threat-Intelligence/02-IOCs/Tipos-IOCs\|Tipos de IOCs]] | Hashes, IPs, dominios |
| 2.2 | [[09-Threat-Intelligence/02-IOCs/Trabajar-IOCs\|Trabajar con IOCs]] | Busqueda y validacion |
| 2.3 | [[09-Threat-Intelligence/02-IOCs/IOC-Platforms\|Plataformas de IOCs]] | VirusTotal, OTX, etc. |

### 3. MITRE ATT&CK

| # | Leccion | Descripcion |
|---|---------|-------------|
| 3.1 | [[09-Threat-Intelligence/03-MITRE-ATTCK/MITRE-Introduccion\|MITRE Introduccion]] | Que es ATT&CK |
| 3.2 | [[09-Threat-Intelligence/03-MITRE-ATTCK/Tacticas\|Tacticas]] | Las 14 tacticas |
| 3.3 | [[09-Threat-Intelligence/03-MITRE-ATTCK/Tecnicas\|Tecnicas]] | Usar tecnicas y sub-tecnicas |
| 3.4 | [[09-Threat-Intelligence/03-MITRE-ATTCK/ATT&CK-Navigator\|ATT&CK Navigator]] | Herramienta visual |
| 3.5 | [[09-Threat-Intelligence/03-MITRE-ATTCK/Cyber-Kill-Chain\|Cyber Kill Chain]] | Modelo Lockheed Martin |

### 4. Threat Hunting

| # | Leccion | Descripcion |
|---|---------|-------------|
| 4.1 | [[09-Threat-Intelligence/04-Threat-Hunting/Hunting-Introduccion\|Threat Hunting Intro]] | Que es y por que |
| 4.2 | [[09-Threat-Intelligence/04-Threat-Hunting/Hipotesis-Hunting\|Hipotesis de Hunting]] | Como formar hipotesis |
| 4.3 | [[09-Threat-Intelligence/04-Threat-Hunting/Hunting-Tecnicas\|Tecnicas de Hunting]] | Metodos practicos |

---

## Piramide del Dolor

```
                    /\
                   /  \
                  / TTP\        ← Muy dificil de cambiar
                 /______\
                /Herramientas\   ← Dificil
               /______________\
              /  Artefactos de  \  ← Molesto
             /      Red/Host     \
            /____________________\
           /    Nombres Dominio   \  ← Simple
          /_______________________\
         /     Direcciones IP      \  ← Facil
        /__________________________\
       /        Hash Values         \  ← Trivial
      /______________________________\
```

---

## MITRE ATT&CK Tacticas

| Tactica | Descripcion |
|---------|-------------|
| Reconnaissance | Recopilacion de informacion |
| Resource Development | Preparar infraestructura |
| Initial Access | Entrada al sistema |
| Execution | Ejecutar codigo malicioso |
| Persistence | Mantener acceso |
| Privilege Escalation | Obtener mas privilegios |
| Defense Evasion | Evitar deteccion |
| Credential Access | Robar credenciales |
| Discovery | Explorar el entorno |
| Lateral Movement | Moverse entre sistemas |
| Collection | Recopilar datos |
| Command and Control | Comunicacion con atacante |
| Exfiltration | Sacar datos |
| Impact | Causar daño |

---

## Fuentes de Inteligencia

| Tipo | Ejemplos |
|------|----------|
| Comercial | Recorded Future, Mandiant |
| Open Source | MISP, AlienVault OTX |
| Gubernamental | CISA, FBI Flash |
| Comunidad | Twitter/X, Reddit |
| Vendor | Microsoft, CrowdStrike |

---

## Labs Relacionados

| Lab | Descripcion |
|-----|-------------|
| [[Labs/Nivel-2-Intermedio/Lab-028-IOC-Lookup\|Lab 028]] | Investigar IOCs |
| [[Labs/Nivel-2-Intermedio/Lab-029-MITRE-Mapping\|Lab 029]] | Mapear ataque a MITRE |
| [[Labs/Nivel-3-Avanzado/Lab-042-Threat-Hunting\|Lab 042]] | Ejercicio de hunting |

---

## Recursos

- [[Recursos/Cheatsheets/MITRE-Tactics\|Cheatsheet: MITRE Tactics]]
- [[Recursos/Cheatsheets/IOC-Sources\|Cheatsheet: Fuentes de IOCs]]
- [MITRE ATT&CK](https://attack.mitre.org)
- [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)

---

## Siguiente Modulo

Continua con: [[10-Incident-Response/MOC-Incident-Response|Incident Response]]
