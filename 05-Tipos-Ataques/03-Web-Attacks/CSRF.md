---
created: 2025-01-01
type: lesson
module: 05-Tipos-Ataques
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - ataques
  - csrf
  - web
---

# Cross-Site Request Forgery (CSRF)

## Resumen

> [!abstract] En una frase
> CSRF es un ataque que fuerza al navegador de un usuario autenticado a ejecutar acciones no deseadas en una aplicacion web sin su conocimiento.

---

## Concepto

```
1. Victima esta logueada en banco.com
2. Victima visita pagina del atacante
3. Pagina tiene form oculto que hace POST a banco.com
4. Navegador envia cookies de banco.com automaticamente
5. Banco.com procesa request como si fuera legitimo
6. Dinero transferido sin consentimiento

        Victima logueada en banco.com
                    │
        Visita pagina maliciosa
                    │
                    ▼
    ┌─────────────────────────────────┐
    │ <form action="banco.com/transfer">
    │   <input name="to" value="atacante">
    │   <input name="amount" value="1000">
    │ </form>
    │ <script>form.submit()</script>
    └─────────────────────────────────┘
                    │
                    ▼
         Request con cookies de victima
                    │
                    ▼
           Banco procesa transferencia
```

---

## Diferencia XSS vs CSRF

| Aspecto | XSS | CSRF |
|---------|-----|------|
| Que explota | Confianza del usuario en sitio | Confianza del sitio en usuario |
| Codigo malicioso | Se ejecuta en navegador | No ejecuta codigo |
| Objetivo | Robar datos, sesion | Ejecutar acciones |
| Requiere | Vulnerabilidad en output | Sesion activa de victima |

---

## Ejemplos de Ataque

### GET Request

```html
<!-- En pagina del atacante -->
<img src="https://banco.com/transfer?to=atacante&amount=1000">

<!-- Navegador hace GET automaticamente -->
<!-- Si banco acepta GET para transferencias = vulnerable -->
```

### POST Request

```html
<form id="csrf" action="https://banco.com/transfer" method="POST">
  <input type="hidden" name="to" value="atacante">
  <input type="hidden" name="amount" value="1000">
</form>
<script>document.getElementById('csrf').submit();</script>
```

### Cambio de Email/Password

```html
<form action="https://vulnerable.com/change-email" method="POST">
  <input type="hidden" name="email" value="attacker@evil.com">
</form>
<script>document.forms[0].submit();</script>

<!-- Atacante ahora puede hacer password reset -->
```

---

## Condiciones para CSRF

```
Para que CSRF funcione:

1. Accion relevante
   ✓ Cambiar email, password
   ✓ Transferir dinero
   ✓ Cambiar permisos

2. Sesion basada en cookies
   ✓ Navegador envia cookies automaticamente

3. Sin validacion adicional
   ✗ Sin CSRF token
   ✗ Sin verificacion de origen
```

---

## Mitigacion

### CSRF Tokens

```html
<!-- Servidor genera token unico por sesion -->
<form action="/transfer" method="POST">
  <input type="hidden" name="csrf_token" value="abc123xyz789">
  <input name="to" value="">
  <input name="amount" value="">
  <button>Transferir</button>
</form>

<!-- Servidor valida token antes de procesar -->
<!-- Atacante no puede predecir el token -->
```

### SameSite Cookies

```
Set-Cookie: session=abc123; SameSite=Strict

SameSite=Strict:
  Cookie solo se envia en requests same-site
  No se envia desde otros dominios

SameSite=Lax:
  Cookie se envia en navegacion top-level
  No se envia en POST desde otros sitios

SameSite=None; Secure:
  Se envia siempre (comportamiento antiguo)
  Requiere HTTPS
```

### Verificar Origin/Referer

```
Servidor verifica header Origin:

Origin: https://banco.com ✓ (mismo sitio)
Origin: https://evil.com  ✗ (rechazar)

Menos confiable:
- Referer puede ser modificado/omitido
- Algunos proxies lo eliminan
```

### Re-autenticacion

```
Para acciones criticas, pedir password:

"Para confirmar la transferencia, ingrese su password:"

Atacante no tiene password = no puede completar
```

---

## Deteccion

### En Logs

```
Buscar:
- Requests sin Referer desde paginas internas
- Origin diferente del sitio
- CSRF token invalido/faltante
- Acciones sensitivas sin token

Indicadores:
- Referer: https://otro-sitio.com
- Origin: https://evil.com
- Missing CSRF token
```

### SIEM

```
# Splunk - Requests sin referer valido
index=web sourcetype=access_log uri="/transfer*" method=POST
| where NOT match(referer, "^https://banco\.com")
| stats count by src_ip, uri, referer

# Fallos de CSRF token
index=app "CSRF token validation failed"
| stats count by src_ip, user
```

### Monitoreo de Aplicacion

```
Alertar cuando:
- Muchos CSRF failures de misma IP
- Acciones criticas sin token
- Patron de requests sospechoso
```

---

## Relevancia SOC

### Indicadores de Ataque

```
✓ POST requests a acciones sensitivas sin Referer/Origin valido
✓ Muchos CSRF token failures
✓ Acciones criticas inusuales (cambio masivo de emails)
✓ Reportes de usuarios de acciones no realizadas
```

### Investigacion

```
1. Identificar origen de requests
   - IP del cliente (no util si victima real)
   - Referer/Origin headers

2. Determinar impacto
   - Que acciones fueron ejecutadas?
   - Cuantos usuarios afectados?

3. Buscar vector
   - Donde esta el payload CSRF?
   - Email phishing?
   - Sitio comprometido?

4. Remediar
   - Revertir acciones si es posible
   - Notificar usuarios afectados
   - Implementar protecciones
```

### MITRE ATT&CK

```
No tiene tecnica especifica
Relacionado con:
- T1189 - Drive-by Compromise (vector de entrega)
- T1185 - Browser Session Hijacking
```

---

## Login CSRF

```
Variante especial:

1. Atacante tiene cuenta en sitio
2. Fuerza a victima a loguearse como atacante
3. Victima realiza acciones pensando que es su cuenta
4. Atacante revisa actividad en "su" cuenta

Ejemplo: Login a servicio de almacenamiento
- Victima sube archivos sensibles
- Atacante los ve en su cuenta
```

---

## Preguntas de Repaso

1. **Cual es la diferencia fundamental entre XSS y CSRF?**
2. **Como protege SameSite=Strict contra CSRF?**
3. **Por que un CSRF token debe ser unico por sesion?**

