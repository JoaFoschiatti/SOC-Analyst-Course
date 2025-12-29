---
created: 2025-01-01
type: lesson
module: 08-SIEM
lesson: 13
status: not-started
difficulty: beginner
tags:
  - herramienta
  - siem
  - wazuh
  - open-source
---

# Wazuh Introduccion

## Resumen

> [!abstract] En una frase
> Wazuh es una plataforma open source de seguridad que combina SIEM, XDR e integridad de archivos, siendo una excelente opcion gratuita para labs y pequenas organizaciones.

---

## Que es Wazuh

```
Wazuh = SIEM + XDR + Compliance

Capacidades:
- Analisis de logs
- Deteccion de intrusiones
- File integrity monitoring (FIM)
- Vulnerability detection
- Configuration assessment
- Incident response
- Regulatory compliance
```

---

## Arquitectura

```
┌─────────────────────────────────────────────────────┐
│                   WAZUH DASHBOARD                    │
│                (Kibana/OpenSearch)                   │
│                   Puerto 443                         │
├─────────────────────────────────────────────────────┤
│                                                      │
│                   WAZUH INDEXER                      │
│             (OpenSearch/Elasticsearch)               │
│                   Puerto 9200                        │
│                                                      │
├─────────────────────────────────────────────────────┤
│                                                      │
│                   WAZUH MANAGER                      │
│              (Servidor central)                      │
│                   Puerto 1514/1515                   │
│                                                      │
└───────────────────────┬─────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
   ┌────┴────┐    ┌─────┴────┐    ┌─────┴────┐
   │ Agent   │    │  Agent   │    │  Agent   │
   │ Linux   │    │ Windows  │    │  macOS   │
   └─────────┘    └──────────┘    └──────────┘
```

---

## Componentes

### Wazuh Manager

```
Servidor central:
- Recibe datos de agentes
- Analiza eventos
- Genera alertas
- Ejecuta reglas de deteccion
- Almacena configuracion

Puerto 1514: Agentes
Puerto 1515: Registro de agentes
Puerto 55000: API
```

### Wazuh Agent

```
Instalado en endpoints:
- Recolecta logs
- Monitorea archivos (FIM)
- Ejecuta comandos
- Escaneo de vulnerabilidades
- Hardening checks

Soporta:
- Windows
- Linux
- macOS
- Solaris
- AIX
```

### Wazuh Indexer

```
Almacenamiento:
- Basado en OpenSearch
- Indexa alertas y eventos
- Busqueda rapida
- Compatible con Elasticsearch
```

### Wazuh Dashboard

```
Visualizacion:
- Basado en OpenSearch Dashboards
- Dashboards predefinidos
- Gestion de agentes
- Configuracion de reglas
- Reportes de compliance
```

---

## Instalacion

### All-in-One (Lab)

```bash
# Instalar todos los componentes en un servidor
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash ./wazuh-install.sh -a

# Credenciales guardadas en:
# /var/log/wazuh-install.log

# Acceder: https://SERVER_IP
# Usuario: admin
# Password: (ver log)
```

### Instalar Agente Linux

```bash
# Agregar repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | apt-key add -
echo "deb https://packages.wazuh.com/4.x/apt/ stable main" >> /etc/apt/sources.list.d/wazuh.list
apt update

# Instalar
WAZUH_MANAGER="MANAGER_IP" apt install wazuh-agent

# Iniciar
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

### Instalar Agente Windows

```powershell
# Descargar MSI
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.0-1.msi -OutFile wazuh-agent.msi

# Instalar
msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="MANAGER_IP"

# Iniciar servicio
NET START WazuhSvc
```

---

## Deteccion de Amenazas

### Reglas de Deteccion

```xml
<!-- /var/ossec/etc/rules/local_rules.xml -->

<group name="custom_rules">

  <!-- Detectar brute force SSH -->
  <rule id="100001" level="10">
    <if_matched_sid>5710</if_matched_sid>
    <same_source_ip />
    <frequency>5</frequency>
    <timeframe>120</timeframe>
    <description>SSH brute force attempt</description>
  </rule>

  <!-- Detectar PowerShell encoded -->
  <rule id="100002" level="12">
    <if_sid>61603</if_sid>
    <regex>-enc|-EncodedCommand</regex>
    <description>PowerShell encoded command detected</description>
  </rule>

</group>
```

### Niveles de Alerta

```
Level 0-3:   Informativo
Level 4-7:   Bajo
Level 8-11:  Medio
Level 12-14: Alto
Level 15:    Critico
```

---

## File Integrity Monitoring

### Configuracion

```xml
<!-- /var/ossec/etc/ossec.conf -->

<syscheck>
  <frequency>600</frequency>

  <!-- Directorios a monitorear -->
  <directories check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
  <directories check_all="yes">/var/www</directories>

  <!-- Windows -->
  <directories check_all="yes">C:\Windows\System32</directories>
  <directories check_all="yes">%PROGRAMFILES%</directories>

  <!-- Ignorar -->
  <ignore>/etc/mtab</ignore>
  <ignore>/etc/hosts.deny</ignore>

  <!-- Alertar en tiempo real -->
  <directories realtime="yes">/var/www</directories>
</syscheck>
```

### Alertas FIM

```
Alerta cuando:
- Archivo creado
- Archivo modificado
- Archivo eliminado
- Permisos cambiados
- Owner cambiado
```

---

## Vulnerability Detection

### Habilitar

```xml
<!-- /var/ossec/etc/ossec.conf -->

<vulnerability-detector>
  <enabled>yes</enabled>
  <interval>5m</interval>
  <run_on_start>yes</run_on_start>

  <provider name="canonical">
    <enabled>yes</enabled>
    <update_interval>1h</update_interval>
  </provider>

  <provider name="redhat">
    <enabled>yes</enabled>
    <update_interval>1h</update_interval>
  </provider>

  <provider name="msu">
    <enabled>yes</enabled>
    <update_interval>1h</update_interval>
  </provider>
</vulnerability-detector>
```

---

## Dashboard Features

### Vistas Principales

```
Security Events:
- Timeline de alertas
- Filtros por agente/regla
- Drill-down a detalles

Integrity Monitoring:
- Cambios en archivos
- Timeline de modificaciones
- Agentes afectados

Vulnerabilities:
- CVEs por severidad
- Paquetes afectados
- Remediacion

Regulatory Compliance:
- PCI DSS
- GDPR
- HIPAA
- NIST 800-53
```

### Busqueda

```
# Sintaxis similar a Lucene/KQL

# Buscar por regla
rule.id: 5710

# Buscar por agente
agent.name: webserver

# Buscar por severidad
rule.level: >= 10

# Buscar por IP
data.srcip: 192.168.1.100
```

---

## Active Response

### Acciones Automaticas

```xml
<!-- Bloquear IP despues de brute force -->
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5710,5720</rules_id>
  <timeout>3600</timeout>
</active-response>

<!-- Matar proceso malicioso -->
<active-response>
  <command>kill-process</command>
  <location>local</location>
  <rules_id>100002</rules_id>
</active-response>
```

---

## Integracion

### MITRE ATT&CK

```
Wazuh mapea automaticamente:
- Reglas a tacticas
- Alertas a tecnicas
- Dashboard de ATT&CK

Ejemplo:
Rule 5710 → T1110 Brute Force
Rule 92213 → T1059.001 PowerShell
```

### Threat Intelligence

```xml
<!-- Integrar feeds de IOCs -->
<ossec_config>
  <integration>
    <name>virustotal</name>
    <api_key>YOUR_API_KEY</api_key>
    <group>syscheck</group>
    <alert_format>json</alert_format>
  </integration>
</ossec_config>
```

---

## Por Que Wazuh

```
Ventajas:
+ Open source (gratis)
+ Feature-rich
+ Buena documentacion
+ Comunidad activa
+ Compliance built-in
+ Cloud option disponible

Limitaciones:
- Curva de aprendizaje
- Requiere recursos
- Menos integraciones que commercial
- UI menos pulida que Splunk
```

---

## Recursos

```
Documentacion:
- documentation.wazuh.com

Cloud (gratis hasta 2 agentes):
- cloud.wazuh.com

Community:
- Slack de Wazuh
- GitHub issues

Labs:
- TryHackMe Wazuh room
- Wazuh virtual appliance
```

---

## Preguntas de Repaso

1. **Cuales son los componentes principales de Wazuh?**
2. **Que es File Integrity Monitoring y como se configura?**
3. **Como funcionan los niveles de alerta en Wazuh?**

