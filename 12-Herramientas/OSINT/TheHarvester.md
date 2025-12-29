---
created: 2025-01-01
type: lesson
module: 12-Herramientas
lesson: 14
status: not-started
difficulty: intermediate
tags:
  - herramienta
  - theharvester
  - osint
  - recon
---

# TheHarvester

## Resumen

> [!abstract] En una frase
> TheHarvester es una herramienta OSINT para recolectar emails, subdominios, IPs, y URLs de fuentes publicas sobre un dominio objetivo.

---

## Que es TheHarvester

```
Herramienta de reconnaissance:
- Busca en multiples fuentes
- Recolecta emails
- Encuentra subdominios
- Descubre hosts/IPs
- Identifica empleados

Uso legitimo:
- Evaluar exposicion de tu org
- Threat intel
- Investigacion
```

---

## Instalacion

```bash
# Kali/REMnux (preinstalado)
theHarvester

# Desde pip
pip install theHarvester

# Desde source
git clone https://github.com/laramies/theHarvester
cd theHarvester
pip install -r requirements.txt
python theHarvester.py -h
```

---

## Uso Basico

```bash
# Busqueda basica
theHarvester -d example.com -b google

# Multiples fuentes
theHarvester -d example.com -b google,bing,linkedin

# Todas las fuentes
theHarvester -d example.com -b all

# Limitar resultados
theHarvester -d example.com -b google -l 500

# Guardar output
theHarvester -d example.com -b all -f output
```

---

## Fuentes Disponibles

```
Motores de busqueda:
- google
- bing
- yahoo
- baidu

Redes sociales:
- linkedin
- twitter

DNS/Certificados:
- dnsdumpster
- crtsh (Certificate Transparency)
- certspotter

Threat Intel:
- virustotal
- threatcrowd
- shodan

Otros:
- github
- trello
- hunter (emails)
```

---

## Opciones

```bash
-d DOMAIN      Dominio objetivo
-b SOURCE      Fuente(s) a usar
-l LIMIT       Limite de resultados
-f FILENAME    Guardar a archivo
-n             DNS brute force
-c             DNS brute con wordlist
-t             DNS TLD expansion
-s START       Empezar desde resultado N
-v             Verbose
-h             Help
```

---

## Ejemplos

### Buscar Emails

```bash
theHarvester -d company.com -b google,linkedin,hunter -l 200

Output:
Emails found:
john.smith@company.com
jane.doe@company.com
hr@company.com
support@company.com
```

### Buscar Subdominios

```bash
theHarvester -d company.com -b crtsh,dnsdumpster,virustotal

Output:
Subdomains found:
www.company.com
mail.company.com
vpn.company.com
dev.company.com
api.company.com
```

### Buscar en LinkedIn

```bash
theHarvester -d company.com -b linkedin

Output:
LinkedIn users:
John Smith - Security Analyst
Jane Doe - IT Manager
...
```

---

## Guardar Resultados

```bash
# HTML report
theHarvester -d company.com -b all -f report

# Genera:
# report.html
# report.xml
# report.json
```

---

## Casos de Uso SOC

### Evaluar Exposicion

```bash
# Tu propia organizacion
theHarvester -d tuempresa.com -b all -f exposure_report

Revisar:
- Emails expuestos (phishing targets)
- Subdominios desconocidos
- Empleados visibles
```

### Investigar Dominio Sospechoso

```bash
# Dominio de phishing
theHarvester -d suspicious-domain.com -b all

Identificar:
- Infraestructura relacionada
- Otros dominios del actor
- Patrones de naming
```

### Threat Intel

```bash
# Complementar investigacion
theHarvester -d c2-domain.com -b virustotal,shodan

Ver:
- Subdominios de C2
- IPs asociadas
- Historial
```

---

## Automatizacion

```python
import subprocess
import json

def harvest(domain, sources="google,bing"):
    cmd = [
        "theHarvester",
        "-d", domain,
        "-b", sources,
        "-f", f"results_{domain}"
    ]
    subprocess.run(cmd)

    # Leer resultados
    with open(f"results_{domain}.json") as f:
        return json.load(f)

results = harvest("example.com")
print(results)
```

---

## Limitaciones

```
- Depende de fuentes externas
- Rate limiting de APIs
- Algunas fuentes requieren API keys
- Resultados pueden estar desactualizados
- No siempre completo

APIs keys utiles:
- Shodan
- Hunter.io
- SecurityTrails
- BinaryEdge
```

---

## Configuracion API Keys

```
Archivo: api-keys.yaml

shodan:
  key: YOUR_SHODAN_KEY

hunter:
  key: YOUR_HUNTER_KEY

securityTrails:
  key: YOUR_SECURITYTRAILS_KEY
```

---

## Etica y Legalidad

```
Solo usar para:
✓ Tu propia organizacion
✓ Con autorizacion escrita
✓ Fines legitimos de seguridad
✓ Investigacion de amenazas

NO usar para:
✗ Reconnaissance no autorizado
✗ Preparar ataques
✗ Recolectar PII sin consentimiento
```

---

## Preguntas de Repaso

1. **Que fuente usas para encontrar subdominios via certificados?**
2. **Como guardas resultados en HTML?**
3. **Que informacion puedes obtener de LinkedIn?**
