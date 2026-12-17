# 🛡️ Cheatsheet: Comandos Windows (CMD & PowerShell) para Ciberseguridad

Guía de referencia rápida construida durante mi práctica en laboratorios de **TryHackMe** y respuesta a incidentes (*Blue Team / SOC*). Reúne los comandos esenciales de **CMD clásico** y **PowerShell** para navegación, enumeración del sistema, monitoreo de red y análisis forense básico.

---

## 📑 Índice
1. [Navegación y Ubicación (`cd`)](#1-navegación-y-ubicación-todos-los-cd)
2. [Exploración, Búsqueda y Lectura de Archivos](#2-exploración-búsqueda-y-lectura-de-archivos)
3. [Creación, Manipulación y Eliminación de Archivos y Carpetas](#3-creación-manipulación-y-eliminación-de-archivos-y-carpetas)
4. [Reconocimiento del Sistema y Red](#4-reconocimiento-del-sistema-y-red)
5. [Gestión de Procesos](#5-gestión-de-procesos)
6. [Filtrado de Texto y Búsqueda en Salidas](#6-filtrado-de-texto-y-búsqueda-en-salidas)
7. [Mantenimiento, Energía y Utilidad de Consola](#7-mantenimiento-energía-y-utilidad-de-consola)
8. [PowerShell – Enumeración y Respuesta a Incidentes](#8-powershell-windows--enumeración-y-respuesta-a-incidentes)
   - [8.1 Familia `Get-*` (Consultas, Enumeración y Monitoreo)](#81-familia-get--consultas-enumeración-y-monitoreo)
   - [8.2 Filtrado, Selección de Columnas y Ejecución Remota](#82-filtrado-selección-de-columnas-y-ejecución-remota)
   - [8.3 Equivalencias CMD vs. PowerShell](#83-chuleta-rápida-equivalencias-cmd-vs-powershell)

---

## 1. Navegación y Ubicación (Todos los `cd`)

* **`cd`**: Muestra la ruta exacta de la carpeta donde estás parado actualmente (equivale a `pwd` en Linux).
  ```cmd
  cd
  ```
* **`cd nombre_carpeta`**: Entra a una subcarpeta dentro de tu ubicación actual.
  ```cmd
  cd Documents
  ```
* **`cd ..`**: Retrocede un nivel hacia la carpeta padre.
  ```cmd
  cd ..
  ```
* **`cd \`**: Salta directo a la raíz del disco (`C:\`), sin importar qué tan profundo estés.
  ```cmd
  cd \
  ```
* **`cd %USERPROFILE%`**: Salta directo a la carpeta personal de tu usuario activo (`C:\Users\Administrator`), equiv. a `cd ~` en Linux.
  ```cmd
  cd %USERPROFILE%
  ```
* **`cd \ruta\completa`**: Salta directamente a una ruta específica partiendo desde la raíz `C:\`.
  ```cmd
  cd \Users\Administrator\Documents
  ```

---

## 2. Exploración, Búsqueda y Lectura de Archivos

* **`dir`**: Lista los archivos y carpetas visibles en tu ubicación actual (equivale a `ls` en Linux).
  ```cmd
  dir
  ```
* **`dir /a`**: Lista todos los archivos y carpetas, incluidos los ocultos y de sistema (equivale a `ls -la` en Linux).
  ```cmd
  dir /a
  ```
* **`dir /s`**: Búsqueda recursiva que lista el contenido de la carpeta actual y todas sus subcarpetas.
  ```cmd
  dir /s
  ```
* **`dir /s /b /a archivo.txt`**: Busca un archivo en toda la carpeta y subcarpetas (`/s`), muestra solo su ruta limpia (`/b`) e incluye archivos ocultos (`/a`).
  ```cmd
  dir /s /b /a task_brief.txt
  ```
* **`tree`**: Dibuja visualmente en forma de árbol toda la jerarquía de subcarpetas (agrega `/f` para incluir archivos).
  ```cmd
  tree /f
  ```
* **`where /r . archivo.txt`**: Busca un archivo recursivamente (`/r`) desde la carpeta actual (`.`), aunque no detecta archivos ocultos.
  ```cmd
  where /r . task_brief.txt
  ```
* **`type archivo.txt`**: Imprime en pantalla el contenido de un archivo de texto (equivale a `cat` en Linux).
  ```cmd
  type task_brief.txt
  ```
* **`more archivo.txt`**: Muestra archivos largos página por página (`Espacio` avanza, `Enter` línea, `Q` sale). Funciona con tuberías: `comando | more`.
  ```cmd
  more notas.txt
  ```

---

## 3. Creación, Manipulación y Eliminación de Archivos y Carpetas

* **`mkdir nombre_carpeta`**: Crea una carpeta nueva (también funciona `md`).
  ```cmd
  mkdir Evidencia_SOC
  ```
* **`rmdir nombre_carpeta`**: Elimina una carpeta vacía (agrega `/s /q` para borrarla a la fuerza con todo su contenido sin confirmar).
  ```cmd
  rmdir /s /q Evidencia_SOC
  ```
* **`copy origen destino`**: Duplica uno o más archivos hacia otra ubicación dejando el original intacto.
  ```cmd
  copy reporte.txt C:\Users\user\Desktop\
  ```
* **`copy con archivo.txt`**: Permite escribir un archivo de varias líneas directo desde consola (`Ctrl + Z` y luego `Enter` para guardar).
  ```cmd
  copy con notas.txt
  ```
* **`move origen destino`**: Traslada un archivo o carpeta; también sirve para renombrar archivos dentro de la misma carpeta.
  ```cmd
  move viejo.txt nuevo.txt
  ```
* **`del archivo.txt`**: Elimina uno o más archivos de forma permanente sin pasar por la Papelera (`erase` es su sinónimo).
  ```cmd
  del temporal.tmp
  ```
* **`echo texto > archivo.txt`**: Crea un archivo o sobrescribe su contenido (usa `>>` para agregar líneas al final sin borrar lo anterior).
  ```cmd
  echo Hello > hello.txt
  ```
* **`notepad archivo.txt`**: Abre el Bloc de notas gráfico para editar un archivo (solo en entornos con GUI, no en Server Core/SSH).
  ```cmd
  notepad notas.txt
  ```

---

## 4. Reconocimiento del Sistema y Red

* **`whoami`**: Muestra el dominio/equipo y usuario de la sesión actual (usa `/all` o `/priv` para ver grupos y privilegios).
  ```cmd
  whoami /priv
  ```
* **`hostname`**: Muestra el nombre de red de la computadora o servidor.
  ```cmd
  hostname
  ```
* **`ver`**: Imprime rápidamente la versión numérica exacta y compilación (*Build*) de Windows.
  ```cmd
  ver
  ```
* **`set`**: Muestra todas las variables de entorno actuales del sistema, incluida la ruta `Path=`.
  ```cmd
  set
  ```
* **`systeminfo`**: Reporte técnico completo: versión de Windows, arquitectura, RAM y parches instalados (*Hotfixes*).
  ```cmd
  systeminfo
  ```
* **`driverquery`**: Lista todos los controladores (*drivers*) instalados (útil para auditar drivers vulnerables o rootkits).
  ```cmd
  driverquery | more
  ```
* **`ipconfig`**: Configuración de red básica: dirección IPv4, máscara de subred y puerta de enlace (*Default Gateway*).
  ```cmd
  ipconfig
  ```
* **`ipconfig /all`**: Detalle completo de los adaptadores de red, incluyendo MAC, DHCP y servidores DNS.
  ```cmd
  ipconfig /all
  ```
* **`ping destino`**: Envía paquetes ICMP para comprobar conectividad y latencia (el TTL ayuda a intuir si es Windows o Linux).
  ```cmd
  ping 10.10.10.5
  ```
* **`tracert destino`**: Rastrea cada salto (router o firewall) hasta llegar al destino final.
  ```cmd
  tracert 8.8.8.8
  ```
* **`nslookup dominio`**: Consulta servidores DNS para traducir un dominio a su IP o revisar registros DNS.
  ```cmd
  nslookup tryhackme.com
  ```
* **`netstat -abon`**: Muestra conexiones activas y puertos en escucha (`-a`), ejecutable/servicio dueño (`-b`), PID (`-o`) y formato numérico (`-n`).
  ```cmd
  netstat -abon
  ```

---

## 5. Gestión de Procesos

* **`tasklist`**: Muestra todos los procesos activos en RAM junto con su PID y consumo de memoria (equivale a `ps` en Linux).
  ```cmd
  tasklist
  ```
* **`tasklist /FI "PID eq numero"`**: Filtra la lista de procesos para identificar exactamente qué ejecutable corresponde a un PID sospechoso.
  ```cmd
  tasklist /FI "PID eq 820"
  ```
* **`taskkill /PID numero`**: Solicita cerrar un proceso activo usando su PID.
  ```cmd
  taskkill /PID 2116
  ```
* **`taskkill /F /PID numero`**: Fuerza el cierre inmediato de un proceso (equivale a `kill -9` en Linux; agrega `/T` para procesos hijos).
  ```cmd
  taskkill /F /PID 2116
  ```

---

## 6. Filtrado de Texto y Búsqueda en Salidas

* **`find "texto"`**: Filtro básico para buscar una cadena simple en archivos o salidas con tubería (`|`).
  ```cmd
  netstat -abon | find "TermService"
  ```
* **`findstr /C:"texto"`**: Búsqueda avanzada (equivale a `grep` en Linux); permite cadenas literales (`/C:`), múltiples patrones y regex.
  ```cmd
  systeminfo | findstr /B /C:"Host Name"
  ```

---

## 7. Mantenimiento, Energía y Utilidad de Consola

* **`cls`**: Limpia la pantalla de la terminal (equivale a `clear` en Linux).
  ```cmd
  cls
  ```
* **`comando /?`**: Muestra el manual de ayuda, sintaxis y banderas de cualquier comando (`help comando` también funciona).
  ```cmd
  tasklist /?
  ```
* **`chkdsk`**: Comprueba el sistema de archivos y volúmenes del disco en busca de errores.
  ```cmd
  chkdsk
  ```
* **`sfc /scannow`**: Analiza archivos protegidos del sistema en busca de daños o alteraciones y los repara automáticamente.
  ```cmd
  sfc /scannow
  ```
* **`shutdown /s`**: Apaga completamente el sistema operativo.
  ```cmd
  shutdown /s
  ```
* **`shutdown /r`**: Reinicia el sistema operativo.
  ```cmd
  shutdown /r
  ```
* **`shutdown /a`**: Aborta un apagado o reinicio programado.
  ```cmd
  shutdown /a
  ```

---

## 8. PowerShell (Windows) – Enumeración y Respuesta a Incidentes

> **Regla de oro en PowerShell:** Todos los *cmdlets* siguen la estructura `Verbo-Sustantivo`. Los que empiezan con **`Get-`** son de **solo lectura/consulta**: nunca modifican el sistema, por lo que son ideales para enumerar, auditar y cazar amenazas de forma segura.

### 8.1 Familia `Get-*` (Consultas, Enumeración y Monitoreo)

* **`Get-Help comando`**: Muestra el manual de ayuda integrado. Agrega `-Examples` para ver sintaxis real.
  ```powershell
  Get-Help Invoke-Command -Examples
  ```
* **`Get-ComputerInfo`**: Inventario estático detallado del equipo: SO, build, arquitectura, dominio y RAM.
  ```powershell
  Get-ComputerInfo | Select-Object CsName, OsName, OsVersion
  ```
* **`Get-LocalUser`**: Lista cuentas de usuario locales junto con su estado (`Enabled`) y descripción (`Description`).
  ```powershell
  Get-LocalUser -Name p1r4t3 | Select-Object -ExpandProperty Description
  ```
* **`Get-ChildItem`**: Lista archivos y subcarpetas. Usa `-Recurse` para entrar en subcarpetas y `-Force` para ver ocultos.
  ```powershell
  Get-ChildItem -Path C:\Users\p1r4t3 -Recurse -Force
  ```
* **`Get-Content`**: Lee e imprime el contenido completo de un archivo de texto.
  ```powershell
  Get-Content -Path "C:\Users\p1r4t3\hidden-treasure-chest\big-treasure.txt"
  ```
* **`Get-Item -Stream *`**: Inspecciona metadatos y flujos de datos NTFS para detectar **ADS** (*Alternate Data Streams*) ocultos.
  ```powershell
  Get-Item -Path "C:\House\house_log.txt" -Stream *
  ```
* **`Get-Process`**: Muestra procesos activos en RAM, uso de CPU/memoria y su `Id` (PID) para cruzar datos con `OwningProcess`.
  ```powershell
  Get-Process -Id 1444
  ```
* **`Get-Service`**: Muestra servicios en segundo plano, estado (`Running`/`Stopped`), `Name` y `DisplayName`.
  ```powershell
  Get-Service | Where-Object -Property DisplayName -like "*merry*"
  ```
* **`Get-NetTCPConnection`**: Muestra conexiones TCP activas y puertos en escucha. La columna `OwningProcess` indica el PID dueño de la conexión.
  ```powershell
  Get-NetTCPConnection -State Established
  ```
* **`Get-NetIPConfiguration` / `Get-NetIPAddress`**: Configuración de red de los adaptadores en formato de objetos filtrables.
  ```powershell
  Get-NetIPConfiguration
  ```
* **`Get-FileHash`**: Genera la huella digital única (por defecto **SHA256**, 64 caracteres) para verificar integridad o buscar malware en VirusTotal sin ejecutarlo.
  ```powershell
  (Get-FileHash -Path "C:\Users\p1r4t3\hidden-treasure-chest\big-treasure.txt").Hash
  ```

### 8.2 Filtrado, Selección de Columnas y Ejecución Remota

* **`Where-Object`**: Filtra objetos que llegan por una tubería (`|`). Con `-like` y comodines (`*`) busca texto parcial.
  ```powershell
  Get-Service | Where-Object -Property DisplayName -like "*merry*"
  ```
* **`Select-Object`**: Elige columnas específicas para una salida limpia. Usa `-ExpandProperty` para evitar que se recorte el texto.
  ```powershell
  Get-LocalUser -Name p1r4t3 | Select-Object -ExpandProperty Description
  ```
* **`Invoke-Command`**: Ejecuta un comando (`-ScriptBlock { ... }`) o script (`-FilePath`) en un equipo remoto (`-ComputerName`).
  ```powershell
  Invoke-Command -ComputerName RoyalFortune -ScriptBlock { Get-Service }
  ```
* **`exit`**: Cierra limpiamente la sesión de PowerShell (y si se ejecuta otra vez fuera de PowerShell, cierra la conexión SSH).
  ```powershell
  exit
  ```

### 8.3 Chuleta rápida: Equivalencias CMD vs. PowerShell

| Acción en Ciberseguridad | CMD Clásico | PowerShell |
| :--- | :--- | :--- |
| Listar archivos (incl. ocultos) | `dir /a` | `Get-ChildItem -Force` |
| Leer un archivo de texto | `type archivo.txt` | `Get-Content -Path "archivo.txt"` |
| Ver procesos activos | `tasklist` | `Get-Process` |
| Ver conexiones de red y PID | `netstat -abon` | `Get-NetTCPConnection` |
| Buscar texto / filtrar salida | `findstr` / `find` | `Where-Object -like` |