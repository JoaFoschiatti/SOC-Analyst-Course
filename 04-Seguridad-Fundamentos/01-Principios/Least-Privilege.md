---
created: 2025-01-01
type: lesson
module: 04-Seguridad-Fundamentos
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - seguridad
  - least-privilege
  - acceso
---

# Principio de Minimo Privilegio

## Resumen

> [!abstract] En una frase
> El principio de minimo privilegio establece que usuarios, procesos y sistemas solo deben tener los permisos estrictamente necesarios para realizar su funcion.

---

## Concepto

```
❌ MALO: Dar acceso a todo "por si acaso"
┌──────────────────────────────────────┐
│     Usuario con Admin Rights         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐    │
│  │ All │ │ DB  │ │Files│ │Admin│    │
│  │Apps │ │     │ │     │ │Panel│    │
│  └─────┘ └─────┘ └─────┘ └─────┘    │
└──────────────────────────────────────┘

✓ BUENO: Solo lo necesario
┌──────────────────────────────────────┐
│     Usuario con Permisos Limitados   │
│  ┌─────┐                             │
│  │ App │  Solo acceso a lo que       │
│  │Usada│  realmente necesita         │
│  └─────┘                             │
└──────────────────────────────────────┘
```

---

## Por Que es Importante?

### Limita el Dano

Si una cuenta es comprometida:

```
Con Admin:     Atacante tiene control total
Con Minimo:    Atacante tiene acceso limitado
```

### Reduce Superficie de Ataque

```
Menos permisos = Menos cosas que explotar
```

### Facilita Auditoria

```
Permisos claros = Saber quien puede hacer que
```

---

## Aplicaciones

### Usuarios

| Malo | Bueno |
|------|-------|
| Todos son admin local | Admin solo IT |
| Acceso a todas las carpetas | Acceso solo a su departamento |
| Puede instalar software | Solicitar instalacion a IT |

### Cuentas de Servicio

```bash
# MALO: Servicio web como root
User=root

# BUENO: Usuario dedicado con permisos minimos
User=www-data
ReadWritePaths=/var/www/html
NoNewPrivileges=true
```

### Aplicaciones

```
# MALO: App con acceso a toda la base de datos
GRANT ALL PRIVILEGES ON *.* TO 'webapp'@'localhost';

# BUENO: Solo lo necesario
GRANT SELECT, INSERT ON app_db.users TO 'webapp'@'localhost';
GRANT SELECT ON app_db.products TO 'webapp'@'localhost';
```

### Red

```
# MALO: Servidor puede conectar a cualquier lado
[Servidor] ←→ [Internet] ←→ [Todo]

# BUENO: Solo conexiones necesarias
[Servidor] → [DB en puerto 3306]
           → [API externa especifica]
           X  [Todo lo demas bloqueado]
```

---

## Implementacion Practica

### En Windows

```powershell
# Quitar admin local a usuarios
Remove-LocalGroupMember -Group "Administrators" -Member "usuario"

# Agregar a grupo con permisos especificos
Add-LocalGroupMember -Group "Remote Desktop Users" -Member "usuario"

# Verificar grupos
Get-LocalGroupMember -Group "Administrators"
```

### En Linux

```bash
# Crear usuario con shell restringido
useradd -s /bin/rbash usuario

# Limitar comandos con sudo
visudo
# usuario ALL=(ALL) /usr/bin/systemctl restart nginx

# Permisos de archivos minimos
chmod 600 /etc/shadow  # Solo root
chmod 640 /var/log/auth.log  # Root y grupo
```

### En Bases de Datos

```sql
-- Crear usuario con permisos especificos
CREATE USER 'readonly'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT ON database.* TO 'readonly'@'localhost';

-- Usuario para aplicacion
CREATE USER 'webapp'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE ON webapp.users TO 'webapp'@'localhost';
GRANT SELECT ON webapp.products TO 'webapp'@'localhost';
-- NO dar DELETE si no es necesario
```

### En Cloud

```yaml
# AWS IAM Policy - Solo lectura de S3
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::my-bucket",
                "arn:aws:s3:::my-bucket/*"
            ]
        }
    ]
}
```

---

## Conceptos Relacionados

### Need-to-Know

Solo acceder a informacion necesaria para la tarea actual.

### Separation of Duties

Dividir responsabilidades para prevenir fraude:

```
Persona A: Puede aprobar pagos
Persona B: Puede ejecutar pagos
Ninguno puede hacer ambos
```

### Just-in-Time (JIT) Access

Permisos temporales, no permanentes:

```
Normal:    Usuario sin acceso a produccion
Emergencia: Usuario solicita → Aprobacion → Acceso por 4 horas → Revocado
```

---

## Errores Comunes

### Permisos Heredados

```
Usuario nuevo → Copia de usuario existente → Hereda permisos innecesarios
```

**Solucion**: Basarse en rol, no copiar

### Permisos Acumulados

```
Usuario cambia de rol → Mantiene permisos anteriores
```

**Solucion**: Revisiones periodicas de acceso

### "Temporary" Permanente

```
"Solo necesito acceso temporal" → Nunca se revoca
```

**Solucion**: Expiracion automatica

---

## Relevancia SOC

### Detectar Violaciones

```powershell
# Usuarios con privilegios excesivos
Get-LocalGroupMember -Group "Administrators" |
    Where-Object {$_.Name -notlike "*IT*"}

# Cuentas de servicio interactivas
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624} |
    Where-Object {$_.Properties[5].Value -like "*svc*"}
```

### Indicadores de Compromiso

```
✓ Cuenta de usuario agregada a Administrators
✓ Cuenta de servicio usada interactivamente
✓ Escalacion de privilegios
✓ Acceso a recursos fuera de rol normal
```

### Respuesta a Incidentes

Al contener un incidente, el minimo privilegio:
- Limita que puede hacer el atacante
- Facilita determinar que fue afectado
- Reduce tiempo de contencion

### Recomendaciones Post-Incidente

```
1. Revisar privilegios de cuenta comprometida
2. Identificar accesos innecesarios
3. Implementar JIT access donde sea posible
4. Auditar cuentas de servicio
```

---

## Preguntas de Repaso

1. **Que significa el principio de minimo privilegio?**
2. **Por que las cuentas de servicio no deberian ser admin?**
3. **Que es JIT access y cuando usarlo?**

