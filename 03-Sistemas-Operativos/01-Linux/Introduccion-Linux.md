---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 1
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - sistemas
---

# Introduccion a Linux

## Resumen

> [!abstract] En una frase
> Linux es un sistema operativo de codigo abierto basado en Unix, fundamental para servidores, ciberseguridad y como base de herramientas como Kali Linux.

---

## Por que Linux para SOC

| Razon | Explicacion |
|-------|-------------|
| Servidores | 96% de servidores web usan Linux |
| Herramientas | Kali, REMnux, SIFT son Linux |
| Logs | Muchos logs vienen de sistemas Linux |
| Scripting | Bash y Python son nativos |
| Gratuito | Ideal para labs |

---

## Distribuciones Importantes

| Distro | Uso | Base |
|--------|-----|------|
| **Ubuntu** | Servidores, desktop | Debian |
| **Kali Linux** | Pentesting, seguridad | Debian |
| **CentOS/Rocky** | Servidores enterprise | Red Hat |
| **REMnux** | Analisis malware | Ubuntu |
| **SIFT** | Forense digital | Ubuntu |

---

## Arquitectura Linux

```
┌─────────────────────────────────────────┐
│              APLICACIONES               │
│        (Firefox, Vim, Python)           │
├─────────────────────────────────────────┤
│                SHELL                    │
│          (Bash, Zsh, Fish)              │
├─────────────────────────────────────────┤
│               KERNEL                    │
│    (Gestiona hardware y recursos)       │
├─────────────────────────────────────────┤
│              HARDWARE                   │
│       (CPU, RAM, Disco, Red)            │
└─────────────────────────────────────────┘
```

---

## Terminal y Shell

### Abrir Terminal

- **Ubuntu**: Ctrl + Alt + T
- **Kali**: Ctrl + Alt + T

### Prompt

```bash
usuario@hostname:directorio$
│         │         │      │
│         │         │      └── $ = usuario normal, # = root
│         │         └── Directorio actual (~ = home)
│         └── Nombre de la maquina
└── Tu nombre de usuario
```

### Shell Comun: Bash

**B**ourne **A**gain **Sh**ell - el shell por defecto en la mayoria de distribuciones.

---

## Comandos Basicos Primeros

```bash
# Quien soy
whoami

# Donde estoy
pwd

# Listar archivos
ls

# Limpiar pantalla
clear

# Ver manual de comando
man ls

# Salir
exit
```

---

## Usuarios y Privilegios

### Usuario Normal vs Root

| Usuario | Simbolo | Poder |
|---------|---------|-------|
| Normal | $ | Limitado a su directorio |
| Root | # | Acceso total al sistema |

### Ejecutar como Root

```bash
# Ejecutar un comando como root
sudo comando

# Cambiar a usuario root
sudo su -

# Ver que comandos puedo usar con sudo
sudo -l
```

> [!warning] Cuidado con Root
> Como root puedes destruir el sistema. Usa sudo solo cuando sea necesario.

---

## Sistema de Archivos

```
/                          # Raiz (root directory)
├── bin/                   # Binarios esenciales
├── etc/                   # Configuracion del sistema
├── home/                  # Directorios de usuarios
│   └── usuario/           # Tu home directory
├── var/                   # Datos variables (logs!)
│   └── log/               # LOGS DEL SISTEMA
├── tmp/                   # Archivos temporales
├── root/                  # Home de root
└── usr/                   # Programas de usuario
```

---

## Ayuda en Linux

```bash
# Manual completo
man ls

# Ayuda rapida
ls --help

# Buscar comando
apropos "copy file"

# Descripcion corta
whatis ls
```

---

## Relevancia SOC

### Lo que haras en Linux

```
✓ Analizar logs en /var/log/
✓ Ejecutar herramientas de seguridad
✓ Escribir scripts de automatizacion
✓ Investigar sistemas comprometidos
✓ Configurar honeypots y labs
```

### Distros que usaras

1. **Kali Linux**: Herramientas de seguridad
2. **Ubuntu Server**: Servidores a investigar
3. **REMnux**: Analisis de malware seguro

---

## Preguntas de Repaso

1. **Que porcentaje de servidores web usan Linux?**
2. **Cual es la diferencia entre $ y # en el prompt?**
3. **Donde estan los logs del sistema?**
