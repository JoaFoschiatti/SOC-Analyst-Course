---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 6
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - usuarios
  - grupos
  - seguridad
---

# Usuarios y Grupos en Linux

## Resumen

> [!abstract] En una frase
> Linux usa un sistema de usuarios y grupos para controlar acceso, donde root es el superusuario y cada archivo tiene un propietario y grupo.

---

## Archivos Clave

### /etc/passwd - Usuarios

```bash
cat /etc/passwd
# usuario:x:UID:GID:comentario:home:shell

# Ejemplo:
alice:x:1001:1001:Alice Smith:/home/alice:/bin/bash
│     │ │    │    │           │           │
│     │ │    │    │           │           └── Shell
│     │ │    │    │           └── Directorio home
│     │ │    │    └── Comentario/Nombre
│     │ │    └── GID (Group ID)
│     │ └── UID (User ID)
│     └── x = password en /etc/shadow
└── Nombre de usuario
```

### /etc/shadow - Passwords

```bash
sudo cat /etc/shadow
# usuario:hash:lastchange:min:max:warn:inactive:expire

# Solo root puede leerlo
# Contiene hashes de passwords
```

### /etc/group - Grupos

```bash
cat /etc/group
# grupo:x:GID:miembros

# Ejemplo:
developers:x:1002:alice,bob,charlie
```

---

## UIDs Importantes

| UID | Usuario | Rol |
|-----|---------|-----|
| 0 | root | Superusuario |
| 1-999 | Sistema | Servicios del sistema |
| 1000+ | Normales | Usuarios humanos |

---

## Comandos de Usuario

### Ver Usuarios

```bash
# Usuario actual
whoami

# Info del usuario
id
# uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo)

# Info de otro usuario
id bob

# Usuarios logueados
who
w

# Ultimo login
last
last alice
lastlog
```

### Crear Usuarios

```bash
# Crear usuario (interactivo)
sudo adduser alice

# Crear usuario (no interactivo)
sudo useradd -m -s /bin/bash bob
# -m = crear home
# -s = shell

# Crear con grupo especifico
sudo useradd -m -g developers -G sudo alice
```

### Modificar Usuarios

```bash
# Cambiar password
passwd           # Propio
sudo passwd bob  # De otro

# Cambiar shell
sudo chsh -s /bin/zsh alice

# Agregar a grupo
sudo usermod -aG docker alice
# -a = append (agregar, no reemplazar)
# -G = grupos secundarios

# Bloquear cuenta
sudo usermod -L alice

# Desbloquear
sudo usermod -U alice
```

### Eliminar Usuarios

```bash
# Eliminar usuario (mantiene home)
sudo userdel bob

# Eliminar con home
sudo userdel -r bob
```

---

## Comandos de Grupo

```bash
# Ver grupos del usuario
groups
groups alice

# Crear grupo
sudo groupadd developers

# Agregar usuario a grupo
sudo usermod -aG developers alice

# Quitar de grupo
sudo gpasswd -d alice developers

# Eliminar grupo
sudo groupdel developers
```

---

## sudo - Superuser Do

### Uso Basico

```bash
# Ejecutar como root
sudo comando

# Abrir shell como root
sudo -i
sudo su -

# Ejecutar como otro usuario
sudo -u alice comando
```

### Configuracion /etc/sudoers

```bash
# NUNCA editar directamente, usar:
sudo visudo

# Sintaxis:
# usuario  hosts=(como_quien) comandos
alice   ALL=(ALL:ALL) ALL      # Alice puede todo
%sudo   ALL=(ALL:ALL) ALL      # Grupo sudo puede todo
bob     ALL=(ALL) /bin/systemctl  # Bob solo systemctl
```

---

## Cambiar de Usuario

```bash
# Cambiar a otro usuario
su alice
su - alice    # Con entorno limpio

# Cambiar a root
su -
sudo su -
sudo -i
```

---

## Relevancia SOC

### Buscar Usuarios Sospechosos

```bash
# Usuarios con UID 0 (ademas de root)
awk -F: '$3 == 0 {print $1}' /etc/passwd

# Usuarios con shell (pueden loguearse)
grep -v '/nologin\|/false' /etc/passwd

# Usuarios creados recientemente
ls -lt /home/

# Usuarios en grupo sudo/wheel
getent group sudo
getent group wheel

# Cuentas sin password
sudo awk -F: '$2 == "" {print $1}' /etc/shadow
```

### Indicadores de Compromiso

```
✓ Usuarios con UID 0 que no sean root
✓ Usuarios nuevos desconocidos
✓ Usuarios de servicio con shell valido
✓ Cambios recientes en /etc/passwd o /etc/shadow
✓ Usuarios en grupos privilegiados sin justificacion
```

### Auditar Cambios

```bash
# Ver cambios en archivos de usuarios
stat /etc/passwd
stat /etc/shadow

# Ver intentos de login
lastlog
faillog -a

# Historial de cambios de password
chage -l usuario
```

---

## Preguntas de Repaso

1. **Donde se guardan los hashes de passwords?**
2. **Como agregas un usuario a un grupo sin quitarlo de otros?**
3. **Que UID tiene el usuario root?**

