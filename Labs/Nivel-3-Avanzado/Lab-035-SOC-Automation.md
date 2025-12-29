---
created: 2025-01-01
type: lab
level: 3
lab-number: 35
estimated-time: 90min
status: not-started
tags:
  - lab
  - automation
  - soar
  - scripting
---

# Lab 035: Automatizacion en SOC

## Objetivo

Aprender a automatizar tareas repetitivas del SOC usando scripts y SOAR.

---

## Prerequisitos

- Python basico
- Conocimiento de APIs
- Acceso a herramientas SOC

---

## Parte 1: Fundamentos de Automatizacion

### Que automatizar

```
BUEN CANDIDATO:
- Tareas repetitivas
- Pasos de triage conocidos
- Enriquecimiento de alertas
- IOC lookups
- Reportes periodicos

MAL CANDIDATO:
- Decisiones complejas
- Investigacion ad-hoc
- Respuestas destructivas
- Casos edge
```

### ROI de automatizacion

```
Calcular:
- Frecuencia de tarea
- Tiempo manual por ejecucion
- Tiempo de desarrollo
- Mantenimiento continuo

Ejemplo:
Tarea: IOC lookup en VT
Frecuencia: 50/dia
Tiempo manual: 2 min
Tiempo automatizado: 5 seg

Ahorro diario: 50 * (2min - 5sec) = ~95 min/dia
```

---

## Parte 2: Python para SOC

### Ejercicio 2.1: IOC Enrichment Script

```python
#!/usr/bin/env python3
"""
IOC Enrichment Script
Enriquece IPs y hashes con multiples fuentes
"""

import requests
import json
import sys
from datetime import datetime

# API Keys (usar variables de entorno en produccion)
VT_API_KEY = "your_api_key"
ABUSEIPDB_KEY = "your_api_key"

def check_virustotal_ip(ip):
    """Consulta VirusTotal para IP"""
    url = f"https://www.virustotal.com/api/v3/ip_addresses/{ip}"
    headers = {"x-apikey": VT_API_KEY}

    try:
        response = requests.get(url, headers=headers)
        if response.status_code == 200:
            data = response.json()
            stats = data.get("data", {}).get("attributes", {}).get("last_analysis_stats", {})
            return {
                "ip": ip,
                "malicious": stats.get("malicious", 0),
                "suspicious": stats.get("suspicious", 0),
                "harmless": stats.get("harmless", 0),
                "verdict": "malicious" if stats.get("malicious", 0) > 5 else "clean"
            }
    except Exception as e:
        return {"ip": ip, "error": str(e)}

def check_abuseipdb(ip):
    """Consulta AbuseIPDB"""
    url = "https://api.abuseipdb.com/api/v2/check"
    headers = {"Key": ABUSEIPDB_KEY, "Accept": "application/json"}
    params = {"ipAddress": ip, "maxAgeInDays": 90}

    try:
        response = requests.get(url, headers=headers, params=params)
        if response.status_code == 200:
            data = response.json().get("data", {})
            return {
                "ip": ip,
                "abuse_score": data.get("abuseConfidenceScore", 0),
                "total_reports": data.get("totalReports", 0),
                "country": data.get("countryCode", "Unknown")
            }
    except Exception as e:
        return {"ip": ip, "error": str(e)}

def enrich_ip(ip):
    """Enriquece IP con multiples fuentes"""
    result = {
        "ip": ip,
        "timestamp": datetime.now().isoformat(),
        "virustotal": check_virustotal_ip(ip),
        "abuseipdb": check_abuseipdb(ip)
    }

    # Calcular verdict combinado
    vt_mal = result["virustotal"].get("malicious", 0)
    abuse_score = result["abuseipdb"].get("abuse_score", 0)

    if vt_mal > 5 or abuse_score > 50:
        result["verdict"] = "MALICIOUS"
    elif vt_mal > 0 or abuse_score > 25:
        result["verdict"] = "SUSPICIOUS"
    else:
        result["verdict"] = "CLEAN"

    return result

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python enrich.py <ip_address>")
        sys.exit(1)

    ip = sys.argv[1]
    result = enrich_ip(ip)
    print(json.dumps(result, indent=2))
```

### Ejercicio 2.2: Bulk IOC Checker

```python
#!/usr/bin/env python3
"""
Bulk IOC Checker
Procesa archivo con IOCs
"""

import csv
import time
from enrich import enrich_ip, check_virustotal_hash

def process_ioc_file(filename, output_file):
    """Procesa archivo de IOCs"""
    results = []

    with open(filename, 'r') as f:
        for line in f:
            ioc = line.strip()
            if not ioc:
                continue

            # Determinar tipo
            if '.' in ioc and len(ioc.split('.')) == 4:
                result = enrich_ip(ioc)
            elif len(ioc) == 32:  # MD5
                result = check_virustotal_hash(ioc)
            elif len(ioc) == 64:  # SHA256
                result = check_virustotal_hash(ioc)
            else:
                result = {"ioc": ioc, "error": "Unknown type"}

            results.append(result)
            print(f"Processed: {ioc} -> {result.get('verdict', 'N/A')}")

            # Rate limiting
            time.sleep(0.5)

    # Guardar resultados
    with open(output_file, 'w') as f:
        json.dump(results, f, indent=2)

    return results

if __name__ == "__main__":
    process_ioc_file("iocs.txt", "results.json")
```

### Tarea

1. Ejecuta script con IP sospechosa
2. Modifica para agregar otra fuente
3. Crea version para hashes

---

## Parte 3: Automatizar Triage

### Ejercicio 3.1: Alert Triage Bot

```python
#!/usr/bin/env python3
"""
Alert Triage Automation
Realiza triage inicial de alertas
"""

import json
from datetime import datetime

class AlertTriager:
    def __init__(self):
        self.whitelist_ips = ["10.0.0.1", "192.168.1.1"]
        self.whitelist_users = ["SYSTEM", "svc_backup"]
        self.vip_users = ["ceo", "cfo", "ciso"]

    def triage_brute_force_alert(self, alert):
        """Triage de alerta de brute force"""
        result = {
            "alert_id": alert.get("id"),
            "timestamp": datetime.now().isoformat(),
            "checks": [],
            "verdict": "NEEDS_ANALYSIS",
            "priority": "MEDIUM"
        }

        src_ip = alert.get("source_ip")
        target_user = alert.get("target_user")
        failed_count = alert.get("failed_count", 0)

        # Check 1: Whitelist
        if src_ip in self.whitelist_ips:
            result["checks"].append({
                "check": "whitelist",
                "result": "Source IP is whitelisted",
                "action": "CLOSE"
            })
            result["verdict"] = "FALSE_POSITIVE"
            result["priority"] = "LOW"
            return result

        # Check 2: VIP user targeted
        if target_user.lower() in self.vip_users:
            result["checks"].append({
                "check": "vip_check",
                "result": "VIP user targeted",
                "action": "ESCALATE"
            })
            result["priority"] = "CRITICAL"

        # Check 3: High volume
        if failed_count > 100:
            result["checks"].append({
                "check": "volume",
                "result": f"High volume: {failed_count} attempts",
                "action": "INVESTIGATE"
            })
            result["priority"] = "HIGH"

        # Check 4: Enrich IP
        from enrich import enrich_ip
        ip_intel = enrich_ip(src_ip)
        result["checks"].append({
            "check": "threat_intel",
            "result": ip_intel
        })

        if ip_intel.get("verdict") == "MALICIOUS":
            result["verdict"] = "LIKELY_MALICIOUS"
            result["priority"] = "HIGH"
            result["recommended_action"] = "BLOCK_IP"

        return result

    def triage_malware_alert(self, alert):
        """Triage de alerta de malware"""
        result = {
            "alert_id": alert.get("id"),
            "timestamp": datetime.now().isoformat(),
            "checks": [],
            "verdict": "NEEDS_ANALYSIS"
        }

        file_hash = alert.get("file_hash")
        file_path = alert.get("file_path")
        host = alert.get("host")

        # Check 1: Known malware hash
        from enrich import check_virustotal_hash
        vt_result = check_virustotal_hash(file_hash)
        result["checks"].append({
            "check": "virustotal",
            "result": vt_result
        })

        # Check 2: Suspicious path
        suspicious_paths = ["\\temp\\", "\\appdata\\", "\\downloads\\"]
        if any(p in file_path.lower() for p in suspicious_paths):
            result["checks"].append({
                "check": "path_analysis",
                "result": "File in suspicious location"
            })

        # Determine verdict
        if vt_result.get("detections", 0) > 10:
            result["verdict"] = "CONFIRMED_MALWARE"
            result["recommended_action"] = "ISOLATE_HOST"
        elif vt_result.get("detections", 0) > 0:
            result["verdict"] = "SUSPICIOUS"
            result["recommended_action"] = "DEEP_ANALYSIS"

        return result

# Uso
triager = AlertTriager()
alert = {
    "id": "ALERT-001",
    "source_ip": "45.33.100.150",
    "target_user": "admin",
    "failed_count": 150
}
result = triager.triage_brute_force_alert(alert)
print(json.dumps(result, indent=2))
```

### Tarea

1. Agrega check de geolocalizacion
2. Implementa triage para phishing
3. Agrega logging de decisiones

---

## Parte 4: SOAR Concepts

### Playbook Automation

```yaml
# Ejemplo: Playbook SOAR para Brute Force
name: Brute Force Response
trigger:
  type: alert
  source: SIEM
  condition: "alert_type == 'brute_force'"

steps:
  - name: Enrich Source IP
    action: virustotal.ip_lookup
    input: "{{ alert.source_ip }}"
    output: vt_result

  - name: Check Reputation
    action: abuseipdb.check
    input: "{{ alert.source_ip }}"
    output: abuse_result

  - name: Decision
    type: condition
    if: "{{ vt_result.malicious > 5 or abuse_result.score > 50 }}"
    then: block_ip
    else: manual_review

  - name: block_ip
    action: firewall.block
    input:
      ip: "{{ alert.source_ip }}"
      duration: "24h"
      reason: "Brute force attack"

  - name: Create Ticket
    action: ticketing.create
    input:
      title: "Brute Force from {{ alert.source_ip }}"
      priority: "{{ 'high' if vt_result.malicious > 5 else 'medium' }}"
      description: |
        Source IP: {{ alert.source_ip }}
        Target User: {{ alert.target_user }}
        VT Result: {{ vt_result }}
        Action Taken: {{ 'Blocked' if blocked else 'Manual Review' }}
```

### Ejercicio 4.1: Simular SOAR Playbook

```python
#!/usr/bin/env python3
"""
Simulated SOAR Playbook Executor
"""

import json
import time

class PlaybookExecutor:
    def __init__(self):
        self.actions = {
            "enrich_ip": self.enrich_ip,
            "check_whitelist": self.check_whitelist,
            "block_ip": self.block_ip,
            "create_ticket": self.create_ticket,
            "send_notification": self.send_notification
        }

    def enrich_ip(self, ip):
        """Simulate IP enrichment"""
        print(f"[ACTION] Enriching IP: {ip}")
        # Simulated result
        return {"ip": ip, "malicious": True, "score": 85}

    def check_whitelist(self, ip):
        """Check whitelist"""
        whitelist = ["10.0.0.1", "192.168.1.1"]
        return ip in whitelist

    def block_ip(self, ip, reason):
        """Simulate IP blocking"""
        print(f"[ACTION] Blocking IP: {ip} - Reason: {reason}")
        return {"status": "blocked", "ip": ip}

    def create_ticket(self, title, description, priority):
        """Simulate ticket creation"""
        ticket_id = f"INC-{int(time.time())}"
        print(f"[ACTION] Created ticket: {ticket_id}")
        return {"ticket_id": ticket_id}

    def send_notification(self, channel, message):
        """Simulate notification"""
        print(f"[ACTION] Notification to {channel}: {message}")
        return {"sent": True}

    def execute_playbook(self, playbook, alert):
        """Execute playbook steps"""
        context = {"alert": alert}
        results = []

        for step in playbook["steps"]:
            print(f"\n[STEP] {step['name']}")

            if step["type"] == "action":
                action_func = self.actions.get(step["action"])
                if action_func:
                    result = action_func(**step.get("params", {}))
                    context[step["output"]] = result
                    results.append({"step": step["name"], "result": result})

            elif step["type"] == "condition":
                condition = eval(step["condition"], context)
                if condition:
                    print(f"[CONDITION] {step['condition']} = True -> {step['then']}")
                else:
                    print(f"[CONDITION] {step['condition']} = False -> {step['else']}")

        return results

# Define playbook
playbook = {
    "name": "Brute Force Response",
    "steps": [
        {
            "name": "Check Whitelist",
            "type": "action",
            "action": "check_whitelist",
            "params": {"ip": "45.33.100.150"},
            "output": "whitelisted"
        },
        {
            "name": "Enrich IP",
            "type": "action",
            "action": "enrich_ip",
            "params": {"ip": "45.33.100.150"},
            "output": "intel"
        },
        {
            "name": "Decision",
            "type": "condition",
            "condition": "intel.get('malicious', False)",
            "then": "block",
            "else": "manual"
        },
        {
            "name": "Block IP",
            "type": "action",
            "action": "block_ip",
            "params": {"ip": "45.33.100.150", "reason": "Brute force"}
        },
        {
            "name": "Create Ticket",
            "type": "action",
            "action": "create_ticket",
            "params": {
                "title": "Brute Force Attack",
                "description": "Automated response",
                "priority": "high"
            },
            "output": "ticket"
        }
    ]
}

# Execute
executor = PlaybookExecutor()
alert = {"id": "ALERT-001", "source_ip": "45.33.100.150"}
results = executor.execute_playbook(playbook, alert)
```

---

## Parte 5: API Integrations

### Ejercicio 5.1: Splunk API

```python
#!/usr/bin/env python3
"""
Splunk API Integration
"""

import requests
import urllib3
urllib3.disable_warnings()

class SplunkClient:
    def __init__(self, host, port, username, password):
        self.base_url = f"https://{host}:{port}"
        self.auth = (username, password)

    def search(self, query, earliest="-24h", latest="now"):
        """Execute Splunk search"""
        url = f"{self.base_url}/services/search/jobs"

        data = {
            "search": f"search {query}",
            "earliest_time": earliest,
            "latest_time": latest,
            "output_mode": "json"
        }

        # Create job
        response = requests.post(url, data=data, auth=self.auth, verify=False)
        job_id = response.json()["sid"]

        # Wait for results
        import time
        while True:
            status_url = f"{self.base_url}/services/search/jobs/{job_id}"
            status = requests.get(status_url, auth=self.auth, verify=False,
                                  params={"output_mode": "json"})
            if status.json()["entry"][0]["content"]["isDone"]:
                break
            time.sleep(1)

        # Get results
        results_url = f"{self.base_url}/services/search/jobs/{job_id}/results"
        results = requests.get(results_url, auth=self.auth, verify=False,
                               params={"output_mode": "json"})

        return results.json()

# Uso
# client = SplunkClient("splunk.company.com", 8089, "user", "pass")
# results = client.search("index=security EventCode=4625 | stats count by src_ip")
```

### Ejercicio 5.2: TheHive API

```python
#!/usr/bin/env python3
"""
TheHive API Integration
"""

import requests

class TheHiveClient:
    def __init__(self, url, api_key):
        self.url = url
        self.headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }

    def create_case(self, title, description, severity=2, tlp=2):
        """Create new case"""
        data = {
            "title": title,
            "description": description,
            "severity": severity,
            "tlp": tlp,
            "flag": False
        }

        response = requests.post(
            f"{self.url}/api/case",
            headers=self.headers,
            json=data
        )
        return response.json()

    def add_observable(self, case_id, data_type, value, message=""):
        """Add observable to case"""
        data = {
            "dataType": data_type,
            "data": value,
            "message": message,
            "tlp": 2,
            "ioc": True
        }

        response = requests.post(
            f"{self.url}/api/case/{case_id}/artifact",
            headers=self.headers,
            json=data
        )
        return response.json()

# Uso
# hive = TheHiveClient("http://thehive:9000", "api_key")
# case = hive.create_case("Malware Incident", "Details...")
# hive.add_observable(case["id"], "ip", "1.2.3.4", "C2 Server")
```

---

## Parte 6: Scheduled Tasks

### Ejercicio 6.1: Daily IOC Report

```python
#!/usr/bin/env python3
"""
Daily IOC Collection and Report
Run via cron: 0 8 * * * python daily_ioc_report.py
"""

import requests
from datetime import datetime
import smtplib
from email.mime.text import MIMEText

def collect_iocs():
    """Collect IOCs from feeds"""
    iocs = []

    # URLhaus
    response = requests.get("https://urlhaus.abuse.ch/downloads/csv_recent/")
    for line in response.text.split('\n')[9:100]:  # Skip header, limit 100
        if line and not line.startswith('#'):
            parts = line.split(',')
            if len(parts) > 2:
                iocs.append({
                    "type": "url",
                    "value": parts[2].strip('"'),
                    "source": "URLhaus"
                })

    # Feodo Tracker
    response = requests.get("https://feodotracker.abuse.ch/downloads/ipblocklist.txt")
    for line in response.text.split('\n')[:50]:
        if line and not line.startswith('#'):
            iocs.append({
                "type": "ip",
                "value": line.strip(),
                "source": "Feodo"
            })

    return iocs

def generate_report(iocs):
    """Generate HTML report"""
    html = f"""
    <html>
    <head><style>
        table {{ border-collapse: collapse; width: 100%; }}
        th, td {{ border: 1px solid black; padding: 8px; text-align: left; }}
        th {{ background-color: #4CAF50; color: white; }}
    </style></head>
    <body>
    <h1>Daily IOC Report - {datetime.now().strftime('%Y-%m-%d')}</h1>
    <p>Total IOCs collected: {len(iocs)}</p>
    <table>
        <tr><th>Type</th><th>Value</th><th>Source</th></tr>
    """

    for ioc in iocs[:50]:
        html += f"<tr><td>{ioc['type']}</td><td>{ioc['value']}</td><td>{ioc['source']}</td></tr>"

    html += "</table></body></html>"
    return html

def send_report(html, recipients):
    """Send report via email"""
    msg = MIMEText(html, 'html')
    msg['Subject'] = f"Daily IOC Report - {datetime.now().strftime('%Y-%m-%d')}"
    msg['From'] = "soc@company.com"
    msg['To'] = ", ".join(recipients)

    # with smtplib.SMTP('smtp.company.com') as server:
    #     server.send_message(msg)
    print("Report would be sent to:", recipients)

if __name__ == "__main__":
    iocs = collect_iocs()
    report = generate_report(iocs)
    send_report(report, ["soc-team@company.com"])
    print(f"Collected {len(iocs)} IOCs")
```

---

## Ejercicio Final: Build Automation Suite

### Requerimiento

Crear suite de automatizacion que incluya:

```
1. IOC Enrichment API
   - Endpoint para enriquecer IP/hash/domain
   - Multiples fuentes
   - Cache de resultados

2. Alert Triage Bot
   - Auto-triage de alertas comunes
   - Decision tree configurable
   - Logging de decisiones

3. Scheduled Reports
   - Daily IOC collection
   - Weekly metrics
   - Monthly summary

4. SOAR Playbook (simulated)
   - Phishing response
   - Malware response
   - Brute force response
```

---

## Verificacion

Responde:
1. Que tareas son buenas para automatizar?
2. Como manejas rate limits de APIs?
3. Que es un SOAR?
4. Por que logging es importante en automatizacion?
