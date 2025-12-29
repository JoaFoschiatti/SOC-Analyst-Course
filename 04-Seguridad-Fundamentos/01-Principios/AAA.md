---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 2
status: not-started
difficulty: beginner
tags:
  - concepto
  - seguridad
  - aaa
  - autenticacion
---

# AAA - Autenticacion, Autorizacion, Auditoria

## Resumen

> [!abstract] En una frase
> AAA es el framework que controla quien eres (autenticacion), que puedes hacer (autorizacion), y que hiciste (auditoria/accounting).

---

## Los Tres Componentes

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ AUTHENTICATION  │ ──▶ │  AUTHORIZATION  │ ──▶ │   ACCOUNTING    │
│  "¿Quien eres?" │     │"¿Que puedes     │     │ "¿Que hiciste?" │
│                 │     │     hacer?"     │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
    Identidad              Permisos                  Logs
```

---

## Authentication (Autenticacion)

### Definicion

**Verificar que eres quien dices ser.**

### Factores de Autenticacion

| Factor | Descripcion | Ejemplo |
|--------|-------------|---------|
| **Something you know** | Conocimiento | Password, PIN |
| **Something you have** | Posesion | Token, smart card, telefono |
| **Something you are** | Inherencia | Huella, retina, cara |
| **Somewhere you are** | Ubicacion | Geolocalizacion, IP |
| **Something you do** | Comportamiento | Patron de escritura |

### Multi-Factor Authentication (MFA)

Combinar 2 o mas factores diferentes:

```
Password (know) + Token (have) = 2FA
Password + Token + Huella = 3FA
```

> [!tip] MFA es Critico
> La mayoria de brechas se previenen con MFA habilitado.

### Metodos Comunes

```
✓ Username/Password
✓ Certificados digitales
✓ TOTP (Time-based One-Time Password)
✓ FIDO2/WebAuthn (hardware keys)
✓ SMS OTP (no recomendado)
✓ Biometricos
```

---

## Authorization (Autorizacion)

### Definicion

**Determinar que acciones puede realizar un usuario autenticado.**

### Modelos de Control de Acceso

#### DAC - Discretionary Access Control

El propietario decide quien accede:

```
Alice (propietaria) → decide → Bob puede leer archivo.txt
```

Ejemplo: Permisos de archivos en Windows/Linux

#### MAC - Mandatory Access Control

Sistema impone reglas basado en etiquetas:

```
Documento: TOP SECRET
Usuario: SECRET clearance
Resultado: DENEGADO
```

Ejemplo: Sistemas militares, SELinux

#### RBAC - Role-Based Access Control

Permisos basados en roles:

```
Role: "Analista SOC"
    → Puede ver alertas
    → Puede cerrar incidentes
    → NO puede modificar reglas

Role: "SOC Manager"
    → Todo lo anterior
    → Puede modificar reglas
    → Puede ver metricas
```

Ejemplo: La mayoria de aplicaciones empresariales

#### ABAC - Attribute-Based Access Control

Permisos basados en atributos multiples:

```
IF usuario.departamento == "Finanzas"
   AND documento.clasificacion == "Financial"
   AND tiempo.actual BETWEEN 9:00-18:00
   AND ubicacion.ip IN rango_corporativo
THEN PERMITIR acceso
```

### Principio de Least Privilege

Dar solo los permisos minimos necesarios.

---

## Accounting (Auditoria)

### Definicion

**Registrar todas las acciones para revision posterior.**

### Que Registrar

```
WHO    → Quien realizo la accion
WHAT   → Que accion se realizo
WHEN   → Cuando ocurrio
WHERE  → Desde donde (IP, ubicacion)
WHY    → Contexto (si es posible)
HOW    → Metodo utilizado
```

### Tipos de Logs

| Log | Contenido |
|-----|-----------|
| Authentication | Logins exitosos/fallidos |
| Authorization | Accesos permitidos/denegados |
| System | Cambios de configuracion |
| Application | Actividad de apps |
| Network | Trafico de red |

### Importancia para SOC

```
✓ Detectar comportamiento anomalo
✓ Investigar incidentes
✓ Cumplimiento regulatorio
✓ Forense digital
✓ Metricas de seguridad
```

---

## Protocolos AAA

### RADIUS

Remote Authentication Dial-In User Service

```
Cliente ──▶ NAS ──▶ RADIUS Server ──▶ Backend (AD, LDAP)
```

Usos: WiFi enterprise, VPN, dial-up

### TACACS+

Terminal Access Controller Access-Control System Plus

```
✓ Separa Authentication, Authorization, Accounting
✓ Cifra todo el payload
✓ TCP (mas confiable)
```

Usos: Administracion de dispositivos de red (Cisco)

### Comparacion

| Caracteristica | RADIUS | TACACS+ |
|---------------|--------|---------|
| Protocolo | UDP | TCP |
| Cifrado | Solo password | Todo el payload |
| AAA | Combinado | Separado |
| Uso tipico | Network access | Device admin |

---

## Relevancia SOC

### Analisis de Logs de Autenticacion

```
# Eventos a monitorear
- Logins fallidos multiples (brute force)
- Login exitoso despues de muchos fallos
- Login desde ubicacion inusual
- Login fuera de horario
- Uso de cuentas de servicio interactivamente
```

### Detectar Escalacion de Privilegios

```
# Cambios sospechosos en autorizacion
- Usuario agregado a grupo admin
- Cambio de permisos masivo
- Nuevo rol creado con permisos excesivos
```

### Indicadores de Compromiso

```
✓ MFA bypass attempts
✓ Password spray attacks
✓ Kerberoasting (AD)
✓ Token theft/replay
✓ Privilege escalation patterns
```

### Event IDs Relevantes (Windows)

| Event ID | Descripcion |
|----------|-------------|
| 4624 | Login exitoso |
| 4625 | Login fallido |
| 4672 | Privilegios especiales |
| 4728 | Usuario agregado a grupo |
| 4732 | Usuario agregado a grupo local |

---

## Preguntas de Repaso

1. **Cuales son los 3 factores principales de autenticacion?**
2. **Que modelo de autorizacion usa roles?**
3. **Por que es importante el accounting para un SOC?**

