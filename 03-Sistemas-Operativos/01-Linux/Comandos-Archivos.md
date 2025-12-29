---
created: 2025-01-01
type: lesson
module: 03-Sistemas-Operativos
lesson: 4
status: not-started
difficulty: beginner
tags:
  - concepto
  - linux
  - comandos
---

# Comandos de Archivos Linux

## Resumen

> [!abstract] En una frase
> Comandos para ver, crear, copiar, mover y manipular archivos - habilidades fundamentales para investigar sistemas Linux.

---

## Ver Contenido de Archivos

### cat - Concatenate

```bash
# Ver archivo completo
cat archivo.txt

# Numerar lineas
cat -n archivo.txt

# Multiples archivos
cat archivo1.txt archivo2.txt

# Crear archivo simple
cat > nuevo.txt
Escribo contenido
Ctrl+D para terminar
```

### less - Visualizador Paginado

```bash
less archivo.txt

# Navegacion:
# Space/Page Down - Avanzar pagina
# b/Page Up - Retroceder
# g - Inicio
# G - Final
# /texto - Buscar
# n - Siguiente coincidencia
# q - Salir
```

### head / tail - Ver Inicio/Final

```bash
# Primeras 10 lineas
head archivo.txt

# Primeras 20 lineas
head -n 20 archivo.txt

# Ultimas 10 lineas
tail archivo.txt

# Ultimas 50 lineas
tail -n 50 archivo.txt

# ★ Seguir archivo en tiempo real
tail -f /var/log/auth.log
```

> [!tip] tail -f
> Muy util para monitorear logs en vivo durante investigaciones.

---

## Buscar en Archivos

### grep - Global Regular Expression Print

```bash
# Buscar texto
grep "error" archivo.log

# Ignorar mayusculas
grep -i "ERROR" archivo.log

# Mostrar numero de linea
grep -n "error" archivo.log

# Buscar recursivo en directorio
grep -r "password" /var/log/

# Invertir (lineas que NO contienen)
grep -v "debug" archivo.log

# Contar coincidencias
grep -c "error" archivo.log

# Mostrar contexto (3 lineas antes y despues)
grep -C 3 "error" archivo.log
grep -B 3 "error" archivo.log  # Solo antes
grep -A 3 "error" archivo.log  # Solo despues

# Expresiones regulares
grep -E "error|warning" archivo.log
grep "^Start" archivo.log      # Empieza con
grep "end$" archivo.log        # Termina con

# Solo nombres de archivo
grep -l "password" *.txt
```

### Combinaciones Utiles

```bash
# Buscar en logs comprimidos
zgrep "error" /var/log/syslog.1.gz

# Multiples patrones
grep -E "failed|error|denied" auth.log

# Excluir binarios
grep -I "texto" *
```

---

## Manipular Archivos

### cp - Copiar

```bash
# Copiar archivo
cp origen.txt destino.txt

# Copiar a directorio
cp archivo.txt /tmp/

# Copiar directorio (recursivo)
cp -r directorio/ backup/

# Preservar atributos
cp -p archivo.txt copia.txt

# Interactivo (preguntar antes de sobrescribir)
cp -i archivo.txt destino.txt
```

### mv - Mover/Renombrar

```bash
# Mover archivo
mv archivo.txt /tmp/

# Renombrar
mv viejo.txt nuevo.txt

# Mover directorio
mv directorio/ /backup/
```

### rm - Eliminar

```bash
# Eliminar archivo
rm archivo.txt

# Eliminar sin preguntar
rm -f archivo.txt

# Eliminar directorio y contenido
rm -r directorio/

# Peligroso: eliminar todo recursivo sin preguntar
rm -rf directorio/
```

> [!warning] Cuidado con rm -rf
> No hay papelera de reciclaje. Una vez eliminado, es muy dificil recuperar.

### mkdir - Crear Directorio

```bash
# Crear directorio
mkdir nuevo_directorio

# Crear con padres
mkdir -p /ruta/padre/hijo/nieto
```

### touch - Crear/Actualizar

```bash
# Crear archivo vacio
touch nuevo.txt

# Actualizar timestamp
touch existente.txt
```

---

## Informacion de Archivos

### file - Tipo de Archivo

```bash
file archivo
# archivo: ASCII text

file imagen.png
# imagen.png: PNG image data, 800 x 600

file ejecutable
# ejecutable: ELF 64-bit LSB executable
```

### stat - Estadisticas

```bash
stat archivo.txt
# Muestra: tamaño, permisos, fechas de acceso/modificacion/cambio
```

### wc - Contar

```bash
# Lineas, palabras, caracteres
wc archivo.txt
# 100 500 3000 archivo.txt

# Solo lineas
wc -l archivo.txt

# Solo palabras
wc -w archivo.txt
```

---

## Redirecciones y Pipes

### Redireccion

```bash
# Guardar output a archivo (sobrescribe)
ls > lista.txt

# Agregar a archivo
echo "nueva linea" >> lista.txt

# Redirigir errores
comando 2> errores.txt

# Redirigir todo
comando > output.txt 2>&1

# Descartar output
comando > /dev/null 2>&1
```

### Pipe |

Conecta output de un comando al input de otro:

```bash
# Buscar en output
cat archivo.log | grep "error"

# Contar lineas con error
grep "error" archivo.log | wc -l

# Ver paginado
cat archivo_grande.log | less

# Ordenar y eliminar duplicados
cat lista.txt | sort | uniq

# Cadena de pipes
cat access.log | grep "POST" | grep -v "200" | wc -l
```

---

## Relevancia SOC

### Analisis de Logs

```bash
# Ver ultimos intentos de login fallidos
grep "Failed password" /var/log/auth.log | tail -20

# Contar IPs con login fallido
grep "Failed password" /var/log/auth.log | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort | uniq -c | sort -rn

# Monitorear logs en vivo
tail -f /var/log/auth.log | grep --line-buffered "Failed"

# Buscar comandos sospechosos en historial
grep -E "wget|curl|nc|bash -i" ~/.bash_history
```

### Buscar Indicadores

```bash
# Buscar IPs en archivos
grep -rE '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' /var/log/

# Buscar URLs
grep -rE 'https?://[^ ]+' /var/log/

# Buscar base64 (posible ofuscacion)
grep -rE '^[A-Za-z0-9+/]{50,}={0,2}$' /tmp/
```

---

## Preguntas de Repaso

1. **Como monitoreas un log en tiempo real?**
2. **Como buscas la palabra "error" ignorando mayusculas?**
3. **Como cuentas cuantas lineas tienen "failed" en auth.log?**
