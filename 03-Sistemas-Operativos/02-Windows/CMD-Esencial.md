---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 10
status: not-started
difficulty: beginner
tags:
  - concepto
  - windows
  - cmd
  - comandos
---

# CMD Esencial

## Resumen

> [!abstract] En una frase
> CMD (Command Prompt) es la linea de comandos tradicional de Windows, esencial para administracion basica y respuesta a incidentes cuando PowerShell no esta disponible.

---

## Abrir CMD

```
1. Windows + R → cmd → Enter
2. Buscar "cmd" en Start
3. Click derecho → "Run as Administrator" (elevado)
```

---

## Navegacion

### Comandos Basicos

```cmd
:: Ver directorio actual
cd

:: Cambiar directorio
cd C:\Users
cd ..
cd \

:: Listar contenido
dir
dir /a          :: Incluir ocultos
dir /s          :: Recursivo
dir /o:d        :: Ordenar por fecha

:: Crear directorio
mkdir carpeta

:: Eliminar directorio
rmdir carpeta
rmdir /s /q carpeta   :: Recursivo y silencioso
```

---

## Manejo de Archivos

```cmd
:: Copiar
copy archivo.txt destino\
copy *.txt destino\
xcopy /s origen\ destino\    :: Recursivo

:: Mover
move archivo.txt destino\

:: Renombrar
rename viejo.txt nuevo.txt
ren viejo.txt nuevo.txt

:: Eliminar
del archivo.txt
del /f /q archivo.txt   :: Forzar, silencioso

:: Ver contenido
type archivo.txt
more archivo.txt        :: Paginado
```

---

## Informacion del Sistema

```cmd
:: Info del sistema
systeminfo
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"

:: Nombre del equipo
hostname

:: Usuario actual
whoami
whoami /all             :: Grupos y privilegios

:: Variables de entorno
set
echo %USERNAME%
echo %COMPUTERNAME%
echo %PATH%
```

---

## Red

```cmd
:: Configuracion IP
ipconfig
ipconfig /all

:: Renovar IP
ipconfig /release
ipconfig /renew

:: Limpiar cache DNS
ipconfig /flushdns

:: Ver cache DNS
ipconfig /displaydns

:: Ping
ping 8.8.8.8
ping -t 8.8.8.8        :: Continuo

:: Traceroute
tracert google.com

:: Conexiones activas
netstat -an
netstat -ano           :: Con PID
netstat -anob          :: Con nombre de proceso (admin)

:: Tabla ARP
arp -a

:: DNS lookup
nslookup google.com

:: Rutas
route print
```

---

## Usuarios y Grupos

```cmd
:: Listar usuarios locales
net user

:: Info de usuario
net user Administrator

:: Crear usuario
net user nuevo password123 /add

:: Agregar a grupo
net localgroup Administrators nuevo /add

:: Listar grupos
net localgroup

:: Miembros de un grupo
net localgroup Administrators

:: Sesiones activas
query user
query session
```

---

## Procesos y Servicios

```cmd
:: Lista de procesos
tasklist
tasklist /v             :: Verbose
tasklist /svc           :: Con servicios

:: Buscar proceso
tasklist | findstr "chrome"

:: Matar proceso
taskkill /PID 1234
taskkill /IM chrome.exe
taskkill /F /IM chrome.exe   :: Forzar

:: Servicios
sc query
sc query state= all
sc qc ServiceName       :: Config de servicio
sc start ServiceName
sc stop ServiceName
```

---

## Busqueda

```cmd
:: Buscar texto en archivos
findstr "password" archivo.txt
findstr /i "password" archivo.txt   :: Case insensitive
findstr /s "password" *.txt         :: Recursivo
findstr /r "pass.*" archivo.txt     :: Regex

:: Buscar archivos
where /r C:\ archivo.exe
dir /s /b *password*
```

---

## Redirecciones

```cmd
:: Guardar output
dir > lista.txt
dir >> lista.txt       :: Append

:: Descartar errores
comando 2>nul

:: Guardar todo
comando > output.txt 2>&1

:: Pipe
dir | findstr "txt"
tasklist | findstr "chrome"
```

---

## Tareas Programadas

```cmd
:: Listar tareas
schtasks
schtasks /query /fo LIST

:: Crear tarea
schtasks /create /sc daily /tn "MiTarea" /tr "C:\script.bat"

:: Ejecutar tarea
schtasks /run /tn "MiTarea"

:: Eliminar tarea
schtasks /delete /tn "MiTarea"
```

---

## Relevancia SOC

### Comandos de Investigacion

```cmd
:: Conexiones de red sospechosas
netstat -anob | findstr "ESTABLISHED"

:: Procesos y sus conexiones
netstat -ano | findstr ":4444"
tasklist | findstr "PID_encontrado"

:: Usuarios conectados
query user

:: Shares de red
net share
net use

:: Sesiones remotas
net session

:: Archivos abiertos remotamente
net file

:: Ultimos logins
net user Administrator | findstr "Last"
```

### Buscar IOCs

```cmd
:: Archivos ejecutables en temp
dir /s /b C:\Users\*\AppData\Local\Temp\*.exe

:: Archivos recientes
forfiles /p C:\ /s /d +0 /c "cmd /c echo @path"

:: Scheduled tasks sospechosas
schtasks /query /fo LIST /v | findstr /i "Task To Run"
```

### Comandos de Respuesta

```cmd
:: Matar proceso malicioso
taskkill /F /PID 1234

:: Deshabilitar cuenta comprometida
net user hacked /active:no

:: Desconectar sesiones
net session \\IP /delete
```

---

## Preguntas de Repaso

1. **Como ves todas las conexiones de red con su PID?**
2. **Como buscas texto en multiples archivos?**
3. **Como matas un proceso por nombre?**

