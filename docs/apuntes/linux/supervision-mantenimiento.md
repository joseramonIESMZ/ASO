# Supervisión y mantenimiento en Linux

Un usuario comenta que el servidor responde con lentitud. Al abrir `top` observas una carga media de 4,50, queda poca memoria libre y el disco está ocupado al 80 %. ¿Cuál de los tres datos explica la lentitud? Con esta información todavía no podemos saberlo. Necesitamos conocer los recursos disponibles, observar su evolución y comprobar qué estaba haciendo el equipo.

En esta unidad aprenderemos a **obtener, interpretar y conservar mediciones de CPU, memoria y almacenamiento** en un servidor Linux. Utilizaremos Ubuntu Server desde una terminal local o una sesión SSH. Los ejemplos se pueden realizar con una cuenta ordinaria, salvo la instalación de paquetes y determinadas consultas de registros.

## 🎯 Relación con el currículo (RA y CE)

Los contenidos de esta unidad se relacionan principalmente con dos resultados de aprendizaje del módulo **Administración de Sistemas Operativos (0374)**, según la programación didáctica del IES Marcos Zaragoza para el curso 2026-2027.

| Resultado de aprendizaje | CE relacionados | Aplicación en esta unidad |
| --- | --- | --- |
| **RA2. Administración de procesos del sistema** | 2.a, 2.c, 2.e y 2.f | Reconocer los estados de un proceso, distinguir procesos e hilos, identificar procesos mediante `/proc` y observar su actividad con `ps`, `top` y `pidstat`. |
| **RA7. Utilización de lenguajes de guiones** | 7.a, 7.b, 7.d, 7.f, 7.i y **7.j** | Elaborar, adaptar, depurar, probar y documentar guiones Bash que recojan y registren mediciones del sistema. |

!!! info "El criterio específico de monitorización"
    El **CE10-RA7 (7.j)** de la programación didáctica del centro establece que «Se han creado y probado guiones de monitorización del sistema». Es una concreción de la programación de ASO 2026-2027. Los apartados 6 y 8 preparan al alumnado para crear y probar sus propios guiones mediante ejemplos parciales.

El **RA3** interviene de forma complementaria cuando se programa la ejecución periódica del guion. El **RA4** se trabaja cuando se administra el equipo a distancia mediante SSH. La tabla resume la relación de los contenidos con los criterios. Para valorar su consecución hay que observar el trabajo práctico del alumnado.

## 🏢 1. Fundamentos de la supervisión

### 1.1. Concepto y objetivos

Supervisar consiste en observar el funcionamiento del sistema, comparar los datos con una referencia y detectar cambios que merecen atención. Si una consulta que normalmente tarda dos segundos ahora tarda doce, interesa saber qué ocurría durante esos doce segundos. Una captura tomada cinco minutos después podría mostrar el equipo en reposo.

### 1.2. Recursos y magnitudes

| Recurso | Pregunta inicial | Magnitud que podemos observar |
| --- | --- | --- |
| Procesador | ¿Se acumula trabajo pendiente? | Tiempo de CPU y número de tareas ejecutables. |
| RAM | ¿Qué margen queda para nuevas aplicaciones? | MiB disponibles. |
| Intercambio | ¿Hay movimiento de páginas entre RAM y swap? | Datos transferidos por segundo. |
| Almacenamiento | ¿Hay espacio? ¿Responde con rapidez? | GiB disponibles y milisegundos por operación. |
| Red | ¿Qué tráfico atraviesa la interfaz? | Bytes recibidos y transmitidos por segundo. |
| Procesos y servicios | ¿Qué programa consume recursos? ¿Responde al usuario? | CPU y memoria por proceso, estado y tiempo de respuesta. |

### 1.3. Tipos de mediciones e intervalo de muestreo

- **Estado en un instante.** A las 10:00 hay 2 048 MiB de memoria disponible. El dato puede cambiar un segundo después.
- **Contador acumulado.** Una interfaz ha recibido 150 MiB desde que comenzó a contar. Para saber cuánto ha recibido en el último minuto necesitamos una lectura anterior.
- **Tasa.** Si el contador pasa de 150 a 180 MiB en 10 segundos, el ritmo medio ha sido de 3 MiB/s.
- **Porcentaje durante un intervalo.** Si una CPU dedica 4 de 10 segundos a ejecutar instrucciones de usuario o del kernel, ese trabajo representa el 40 % del intervalo.

!!! tip "Mediciones con significado"
    Anota el equipo, el recurso observado, el instante o intervalo, la unidad y la actividad que se estaba realizando. «El disco está al 90 %» puede significar que apenas queda espacio o que el dispositivo ha estado atendiendo solicitudes durante gran parte del intervalo.

### 1.4. Comparativa entre Windows Server y Linux

En Windows Server utilizamos contadores de rendimiento y consultamos el estado del sistema mediante CIM. En Linux podemos responder a preguntas similares con varias herramientas. La equivalencia está en la pregunta que hacemos. La forma de medir y los valores obtenidos pueden variar entre sistemas.

| Qué queremos saber | Windows Server | Linux |
| --- | --- | --- |
| ¿Qué porcentaje de tiempo dedica la CPU a ejecutar trabajo? | Contadores de procesador | `top`, `mpstat` y `/proc/stat` |
| ¿Cuánta memoria podría utilizar una aplicación nueva? | Memoria disponible | `free` y `MemAvailable` |
| ¿Qué procesos consumen recursos? | `Get-Process` y CIM | `ps`, `top` y `pidstat` |
| ¿Cuánto espacio queda en un volumen? | `Win32_LogicalDisk` | `df` sobre una ruta |
| ¿Cuánto tardan las operaciones de disco? | Contadores de disco | `iostat` |
| ¿Está activo un servicio? | `Get-Service` | `systemctl` |
| ¿Cómo guardamos una serie de muestras? | PowerShell y archivos de datos | Bash, CSV y herramientas de `sysstat` |

## 💻 2. Procesos del sistema Linux

### 2.1. Procesos e hilos

Un **proceso** es una instancia de un programa en ejecución. Tiene un identificador (`PID`), un proceso padre (`PPID`) y un espacio de direcciones virtuales. Un proceso puede tener varios **hilos** que comparten memoria y que el planificador puede ejecutar en diferentes CPU.

Un **trabajo** del shell puede agrupar varios procesos. Por ejemplo, al ejecutar una tubería, el shell puede gestionar como una sola unidad los programas conectados por ella.

### 2.2. Creación y jerarquía de procesos

En el modelo clásico, `fork()` crea un proceso hijo con un PID propio. Una llamada de la familia `exec` sustituye el programa que ejecuta el proceso y conserva su PID. Podemos observar la relación entre procesos desde la propia terminal.

```bash
echo "$$"
ps -p "$$" -o pid,ppid,user,stat,comm
pstree -p "$$"
```

`$$` contiene el PID del shell en este ejemplo. Si `pstree` no está instalado, puedes consultar el árbol con `ps -ef --forest`.

### 2.3. Estados de los procesos

En la columna `STAT` de `ps`, la primera letra indica el estado y las siguientes añaden información. Por ejemplo, `Ss` combina espera interrumpible con la condición de líder de sesión.

| Estado | Significado |
| --- | --- |
| `R` | En ejecución o preparado para ejecutarse. |
| `S` | Espera interrumpible. Es habitual en procesos que esperan un evento. |
| `D` | Espera ininterrumpible, con frecuencia relacionada con E/S. Si persiste, interesa averiguar qué recurso espera. |
| `T` | Proceso detenido. |
| `Z` | Proceso terminado cuyo estado de salida aún no ha recogido el padre. Si se acumulan, investiga el padre. |

### 2.4. Consulta de procesos mediante `ps`

```bash
ps aux | head -n 6
ps -ef | head -n 6
ps -eo pid,ppid,user,stat,pcpu,pmem,rss,comm --sort=-pcpu | head -n 6
```

La segunda orden selecciona las columnas y ordena por porcentaje de CPU decreciente. `head` conserva la cabecera y hasta cinco procesos. Una salida simplificada podría ser la siguiente.

```text
  PID  PPID USER   STAT %CPU %MEM    RSS COMMAND
 2450  1120 ana    R    38.0  3.1 131072 python3
 1120  1119 ana    Ss    0.1  0.1   4608 bash
```

El proceso 2450 es hijo de 1120. Sus 131 072 KiB residentes equivalen a 128 MiB. La letra `R` indica que está ejecutándose o listo para hacerlo.

| Campo | Cómo se interpreta |
| --- | --- |
| `USER`, `PID` y `PPID` | Usuario efectivo, identificador del proceso e identificador del padre. |
| `%CPU` | En `ps`, relación entre el tiempo de CPU acumulado y el tiempo de vida del proceso. Un pico reciente puede quedar diluido. |
| `%MEM` | Proporción de RAM física que representa su memoria residente. |
| `VSZ` y `RSS` | Espacio virtual y memoria residente en KiB. Parte de la memoria residente puede estar compartida. |
| `TTY` y `STAT` | Terminal de control y estado. `?` en TTY significa que carece de terminal de control. |
| `START` y `TIME` | Momento de inicio y tiempo acumulado de CPU. Un proceso puede llevar horas abierto y haber usado pocos segundos de CPU. |
| `COMMAND` | Nombre del programa o línea de órdenes, según el formato elegido. |

`ps -ef` permite consultar la relación entre PID y PPID. Para buscar por el nombre exacto de un programa, prueba `pgrep -a -x bash`.

## 📊 3. Supervisión interactiva mediante `top`

### 3.1. Estructura de la pantalla

```bash
top -d 2
```

La pantalla se actualiza cada dos segundos. Observa primero la cabecera y, después de varias actualizaciones, identifica los procesos que explican el consumo.

La parte superior resume el sistema completo. En la parte inferior, cada fila representa un proceso o un hilo según el modo seleccionado. Este ejemplo simplificado ilustra cómo leer la cabecera de una VM con cuatro vCPU.

```text
top - 10:15:00 up 2 days,  3:10,  2 users,  load average: 4.50, 2.78, 2.30
Tasks: 140 total, 3 running, 136 sleeping, 1 stopped, 0 zombie
%Cpu(s): 42.0 us, 7.0 sy, 0.0 ni, 20.0 id, 25.0 wa, 0.0 hi, 1.0 si, 5.0 st
MiB Mem : 4096.0 total, 150.0 free, 2296.0 used, 1650.0 buff/cache
MiB Swap: 2048.0 total, 1948.0 free, 100.0 used. 1800.0 avail Mem
```

### 3.2. Tiempo de funcionamiento y carga media

La primera línea muestra la hora, el tiempo desde el arranque, las sesiones de usuario y la carga media. En el ejemplo, la máquina lleva encendida dos días, tres horas y diez minutos.

Las cifras son medias suavizadas de carga asociadas a 1, 5 y 15 minutos. Linux incluye tareas ejecutables y tareas en espera ininterrumpible. El valor reciente es mayor que los otros dos. Para saber por qué, necesitamos contrastarlo con otras mediciones.

| Situación observada durante varias muestras | Qué investigar |
| --- | --- |
| CPU casi sin tiempo inactivo y varias tareas listas para ejecutarse | Posible competencia por CPU. Localiza los procesos con `top` o `pidstat`. |
| CPU con bastante tiempo inactivo y varias tareas en `D` | Posibles esperas de E/S. Comprueba `vmstat` e `iostat`. |
| Una vCPU muy ocupada y el resto con poca actividad | Posible carga concentrada en un hilo. Activa `1` y `H` en `top`. |

**Una carga de 4,50 con cuatro vCPU no demuestra un bloqueo.** Tampoco equivale a un porcentaje de uso. La comparación con el número de vCPU resulta especialmente útil cuando predomina el trabajo de cálculo.

### 3.3. Número y estado de las tareas

En la línea `Tasks` hay 140 tareas, de las que tres están en ejecución o listas para ejecutarse. Las 136 que duermen pueden estar esperando actividad de forma normal. Fíjate en la tarea detenida y consulta su estado en la tabla inferior. Un recuento elevado de tareas por sí solo dice poco sobre el rendimiento.

### 3.4. Interpretación de los tiempos de CPU

| Campo | Tiempo contabilizado |
| --- | --- |
| `us` / `ni` | Ejecución en modo usuario, separando las tareas con valor de nice ajustado. |
| `sy` | Ejecución en modo kernel, por ejemplo durante llamadas al sistema de una aplicación. |
| `hi` / `si` | Atención de interrupciones de hardware y de software. |
| `id` | Tiempo inactivo contabilizado como idle. |
| `wa` | Tiempo contabilizado como espera de E/S con CPU inactiva. Es un indicador aproximado, especialmente en equipos multiprocesador. |
| `st` | En una VM, tiempo que la CPU virtual ha tenido que esperar mientras el hipervisor atendía otros procesadores virtuales. |

Si `id` vale 20, `100 - id` da 80. Esa cifra puede incluir `wa` y `st`. Si además hay 25 puntos de `wa` y 5 de `st`, quedan unos 50 puntos de ejecución efectiva según este desglose. Conviene conservar las categorías por separado.

!!! warning "Dos campos con las mismas letras"
    En la línea de CPU de top, si representa interrupciones de software. En las columnas de intercambio de vmstat, si representa datos leídos desde swap.

### 3.5. Memoria física y espacio de intercambio

Lee por separado las filas de RAM y swap. En el ejemplo hay 150 MiB libres y unos 1 800 MiB disponibles en RAM. Aunque `avail Mem` aparezca al final de la fila de swap, describe **memoria física disponible**. En el apartado 4.3 comprobaremos cómo se obtiene ese dato.

### 3.6. Información individual de los procesos

Localiza el PID, el usuario y el nombre del programa. La columna `S` indica el estado. Compara `%CPU`, que en las actualizaciones de `top` refleja el intervalo reciente, con `%MEM`, que indica qué proporción de RAM física representa la memoria residente.

En la tabla inferior, `VIRT` refleja memoria virtual, `RES` la residente y `SHR` la parte residente potencialmente compartida. Sumar los valores de `RES` de todos los procesos puede contabilizar páginas varias veces. `PR` y `NI` están relacionados con la prioridad. `TIME+` indica CPU acumulada.

!!! note "¿Puede aparecer un proceso al 150 %?"
    Sí. En el modo habitual de top, el 100 % de un proceso equivale a una CPU lógica ocupada durante el intervalo. Un proceso con varios hilos al 150 % ha empleado el equivalente a 1,5 CPU. En una VM con 4 vCPU representa aproximadamente el 37,5 % de la capacidad total durante ese intervalo.

### 3.7. Comandos interactivos de `top`

| Tecla | Acción |
| --- | --- |
| `1` | Alternar entre la vista global y el desglose por CPU lógica. |
| `P` / `M` | Ordenar por CPU o memoria. |
| `H` | Alternar entre procesos e hilos. |
| `N` | Ordenar por PID. |
| `h` / `q` | Consultar la ayuda o salir. |

### 3.8. Alternativa interactiva con `htop`

Si tienes instalado `htop`, ejecútalo en la misma máquina. Con F6 puedes elegir la columna de ordenación y con F5 alternar la vista en árbol. Busca tu sesión de Bash y compara su PID con el que muestra `ps`. Pulsa F10 para salir. El programa es opcional.

## 🛠️ 4. Herramientas específicas de supervisión

### 4.1. Instalación del paquete `sysstat`

Las herramientas `ps`, `top`, `free` y `vmstat` pertenecen al conjunto `procps`. Para las mediciones por intervalo utilizaremos también `mpstat`, `pidstat` e `iostat`. Comprueba si están disponibles.

```bash
command -v mpstat pidstat iostat sar
```

Si faltan, puedes instalar el paquete correspondiente en Ubuntu con permisos de administración.

```bash
sudo apt update
sudo apt install sysstat
```

La consulta en directo funciona sin configurar la recogida histórica de `sar`. Para los ejemplos con archivos de esta unidad, trabaja en una carpeta propia.

```bash
mkdir -p "$HOME/practicas/supervision"
cd "$HOME/practicas/supervision"
```

### 4.2. Supervisión del procesador

Antes de interpretar los datos, identifica la máquina. En una máquina virtual nos interesa saber qué recursos ve el sistema invitado.

```bash
hostname
date --iso-8601=seconds
nproc
lscpu
uptime
mpstat -P ALL 2 5
```

`nproc` indica las unidades de procesamiento disponibles para el proceso actual. `lscpu` permite revisar la configuración de CPU que ve Linux. En una máquina virtual, el número de vCPU puede ser muy distinto del número de núcleos del servidor físico.

`mpstat` toma cinco muestras de dos segundos. La fila `all` describe el conjunto y las filas numeradas permiten descubrir si una sola CPU concentra el trabajo.

### 4.3. Memoria física y espacio de intercambio

```bash
free -h
free -m
vmstat 2 6
```

`free -h` facilita la lectura mediante unidades adaptadas al tamaño. `free -m` expresa las cantidades en MiB. En la fila `Mem:` distingue especialmente estos datos.

- **free** es la RAM que permanece desocupada.
- **buff/cache** incluye búferes y cachés. Linux aprovecha memoria para evitar repetir lecturas. Una parte puede recuperarse cuando otras aplicaciones la necesitan.
- **available** estima cuánta memoria podría utilizarse para iniciar nuevas aplicaciones sin recurrir al intercambio. Es la primera cifra que conviene consultar para valorar el margen disponible.

En una máquina con 4 096 MiB totales, 150 MiB libres y 1 800 MiB disponibles, el margen estimado es cercano al 44 %. Mirar únicamente los 150 MiB libres llevaría a una conclusión equivocada.

`swap` permite mantener determinadas páginas de memoria fuera de la RAM. Que aparezca espacio de intercambio ocupado puede deberse a actividad anterior. Observa si se siguen transfiriendo páginas.

| Columna de `vmstat` | Qué aporta |
| --- | --- |
| `r` | Tareas en ejecución o listas para ejecutarse. |
| `b` | Tareas bloqueadas a la espera de que finalice una operación de E/S. |
| `si` / `so` | Cantidad de datos recuperados desde swap o enviados a swap por segundo. |
| `bi` / `bo` | Datos leídos y escritos en dispositivos de bloques por segundo. |
| `us`, `sy`, `id`, `wa`, `st` | Reparto del tiempo de CPU. |

En `vmstat 2 6`, la primera fila ofrece promedios desde el arranque para las tasas y los tiempos de CPU. Los valores de procesos y memoria reflejan el estado del momento. Utiliza las cinco filas siguientes para estudiar los intervalos de dos segundos. Consulta `available` en `free` o `MemAvailable` en `/proc/meminfo`.

**Indicio de presión de memoria.** Si disminuye la memoria disponible, persisten las transferencias de swap y empeora el tiempo de respuesta, comprueba los procesos con mayor memoria residente. Si la máquina carece de swap, `si` y `so` pueden permanecer a cero incluso con poca RAM.

```bash
ps -eo pid,user,rss,pmem,comm --sort=-rss | head -n 6
```

### 4.4. Almacenamiento. Capacidad y rendimiento

Antes de buscar la causa de un problema, distingue el dispositivo de bloques, el sistema de archivos y el directorio desde donde accedemos a él.

```bash
lsblk -f
findmnt -T /var
df -h / /var
df -i /var
du -xh --max-depth=1 /var | sort -h
```

1. `lsblk` muestra la jerarquía de dispositivos. `findmnt` permite averiguar qué sistema de archivos contiene una ruta.
2. `df` consulta el sistema de archivos completo. Si `/var` pertenece al mismo sistema que `/`, ambas consultas reflejarán la misma capacidad.
3. `df -i` consulta los inodos. En sistemas como ext4, una gran cantidad de archivos pequeños puede agotar los inodos aunque queden bytes libres.
4. `du` recorre el directorio y estima el espacio ocupado. `-x` evita cruzar a otros sistemas de archivos. Si recibes «Permiso denegado», el recuento puede estar incompleto. Puedes practicar con `"$HOME"`.

!!! note "¿Por qué df y du pueden diferir?"
    Un proceso puede mantener abierto un archivo que ya no aparece en el directorio. El sistema conserva sus bloques hasta que se cierra la última referencia abierta. También influyen los permisos y los puntos de montaje. Comprueba qué estás comparando antes de tomar medidas.

Para observar la actividad del dispositivo utiliza el siguiente comando.

```bash
iostat -d -x -y 2 5
```

`-d` selecciona dispositivos, `-x` amplía la información y `-y` realiza el informe desde la ejecución anterior y por tanto, omite el informe desde el arranque, que sería la opción por defecto. Observa varias muestras y localiza el dispositivo relacionado con la ruta que estás investigando.

| Indicador | Interpretación |
| --- | --- |
| `r/s` y `w/s` | Operaciones de lectura y escritura completadas por segundo. |
| `rkB/s` y `wkB/s` | Volumen de datos leído y escrito por segundo, cuando la cabecera usa estas unidades. |
| `r_await` y `w_await` | Tiempo medio de lectura y escritura en milisegundos, incluida la espera en cola. |
| `aqu-sz` | Número medio de solicitudes pendientes, incluidas las que se están atendiendo. |
| `%util` | Porcentaje del intervalo con actividad de E/S. En dispositivos que admiten operaciones en paralelo no determina por sí solo la saturación. |

Un dispositivo puede tener mucho espacio libre y responder lentamente. Si durante una tarea concreta aumentan la latencia y la cola respecto a su comportamiento habitual, conviene identificar qué procesos generan actividad con `pidstat -d 2 5`.

### 4.5. Supervisión individual con `pidstat`

En una terminal Bash, observa el propio intérprete durante tres intervalos de dos segundos.

```bash
pidstat -u -r -d -p "$$" 2 3
```

`-u` muestra actividad de CPU, `-r` datos de memoria y fallos de página, y `-d` actividad de E/S. Al esperar a que termine el comando, el shell suele gastar muy poca CPU. Para seguir otra aplicación de tu usuario, sustituye `"$$"` por su PID. Comprueba antes que sigue activa.

### 4.6. Red como ampliación

```bash
ip -br link
ip -s link
sar -n DEV 2 5
```

`ip -s link` muestra contadores acumulados de recepción (`RX`) y transmisión (`TX`), errores y descartes. `sar` permite observar tasas por interfaz. Selecciona la interfaz que transporta los datos. El tráfico por `lo` corresponde a comunicaciones locales.

Si una aplicación funciona lentamente y la CPU, la memoria y el disco están dentro de sus valores habituales, conviene revisar la conectividad y el tiempo de respuesta del servicio antes de descartar otras causas.

## 📂 5. El sistema de archivos virtual `/proc`

### 5.1. Qué significa que sea virtual

Linux expone información del kernel mediante sistemas de archivos virtuales. Al leer un archivo de `/proc` se obtiene información que el kernel facilita en ese momento. `/sys` presenta, entre otros elementos, dispositivos y sus atributos.

```bash
head -n 1 /proc/stat
grep -E '^(MemTotal|MemAvailable|SwapTotal|SwapFree):' /proc/meminfo
cat /proc/loadavg
```

La primera línea de `/proc/stat` contiene tiempos acumulados para el conjunto de las CPU. En `/proc/meminfo` encontramos cantidades de memoria. El primer valor de `/proc/loadavg` resume la carga reciente. Aunque las tres consultas devuelven números, cada una exige una interpretación distinta.

Podemos usar las mismas órdenes de lectura que con un archivo de texto. Sin embargo, copiar `/proc/meminfo` a un archivo conserva una instantánea, mientras que volver a abrir el original consulta datos actualizados. Que `ls -l` muestre tamaño cero en algunas entradas de `/proc` tampoco significa que estén vacías.

En `/sys/class/net/` puedes ver las interfaces de red y consultar atributos individuales. En `/proc/net/dev` encontrarás una tabla de estadísticas de las interfaces. En esta unidad vamos a limitarnos a la lectura.

### 5.2. Principales fuentes de información

| Archivo | Qué representa | Cómo empezar |
| --- | --- | --- |
| `/proc/cpuinfo` | Características que Linux conoce de los procesadores. Los campos varían con la arquitectura. | `head /proc/cpuinfo` |
| `/proc/stat` | Tiempo acumulado del conjunto de CPU y de cada CPU lógica, entre otras estadísticas. | `head -n 3 /proc/stat` |
| `/proc/meminfo` | Cantidades de RAM, cachés e intercambio. | `head /proc/meminfo` |
| `/proc/loadavg` | Carga media y datos del planificador. | `cat /proc/loadavg` |
| `/proc/uptime` | Segundos desde el arranque y tiempo inactivo acumulado entre CPU. | `cat /proc/uptime` |
| `/proc/diskstats` | Contadores de operaciones de dispositivos de bloques. | `head /proc/diskstats` |
| `/proc/net/dev` | Contadores de recepción y transmisión por interfaz. | `cat /proc/net/dev` |

!!! tip "¿Cómo puede el tiempo inactivo superar el tiempo encendido?"
    Si cuatro vCPU permanecen inactivas durante un segundo, el reloj del sistema avanza un segundo y el tiempo inactivo acumulado aumenta aproximadamente cuatro segundos.

### 5.3. Información individual de los procesos

Linux ofrece un directorio virtual por proceso visible en `/proc`. En la ruta `/proc/[PID]`, sustituimos `[PID]` por el identificador numérico. Vamos a consultar el propio Bash de la terminal para que el ejemplo funcione con independencia del PID que le haya asignado el sistema.

```bash
pid=$
printf 'Directorio del proceso: /proc/%s\n' "$pid"
ps -p "$pid" -o pid,ppid,stat,nlwp,comm
grep -E '^(Name|State|Pid|PPid|Threads):' "/proc/$pid/status"
```

Compara las dos salidas. `Pid` y `PPid` identifican al proceso y a su padre. `Name` corresponde al nombre que muestra `comm`. `Threads` indica el número de hilos, que `ps` presenta en la columna `NLWP`. El estado puede cambiar entre consultas, ya que cada orden lee los datos en un instante distinto.

Abre otra terminal y repite el ejemplo. Aunque ambas ejecuten Bash, tendrán PID distintos. Cuando el proceso termina y el padre recoge su estado de salida, su directorio desaparece. El sistema podrá reutilizar ese número más adelante.

| Entrada bajo `/proc/[PID]/` | Información |
| --- | --- |
| `status` | Campos etiquetados con el estado, identificadores, consumo de memoria e hilos. |
| `stat` | Registro compacto de campos posicionales. El nombre entre paréntesis puede contener espacios. |
| `cmdline` | Argumentos de la línea de órdenes separados por bytes nulos. |
| `fd/` | Enlaces que representan los descriptores de archivo abiertos. |
| `exe` | Enlace al ejecutable del proceso. |

```bash
readlink "/proc/$$/exe"
ls -l "/proc/$$/fd"
tr '\0' '\n' < "/proc/$$/cmdline"
```

En una sesión interactiva suelen aparecer los descriptores 0, 1 y 2 asociados al terminal. Son los mismos canales de entrada, salida y errores que utilizamos en Bash. Los permisos pueden limitar el acceso a procesos de otras cuentas. Evita publicar líneas de órdenes que contengan información privada.

### 5.4. Contrastar la fuente con la herramienta

```bash
cat /proc/loadavg
uptime
grep '^MemAvailable:' /proc/meminfo
free -k
```

Compara las tres primeras cifras de la primera línea con las tres últimas de `uptime`. Después compara `MemAvailable` con la columna `available` de la fila `Mem:`. `free -k` permite comparar en KiB. Las lecturas se realizan en instantes próximos y pueden diferir ligeramente.

Para CPU, `top` calcula porcentajes a partir de cambios en contadores. Para capacidad de un sistema de archivos, `df` consulta su espacio directamente. `/proc/diskstats` mide actividad del dispositivo y no permite deducir cuántos bytes quedan libres en `/var`.

## ⚙️ 6. Obtención de métricas mediante Bash

Cada bloque ilustra una operación concreta. Ejecuta las órdenes en Bash y comprueba qué recibe y qué devuelve cada herramienta antes de combinar fragmentos.

### 6.1. Extraer un campo y conservar su valor

```bash
grep '^MemTotal:' /proc/meminfo
cut -d ' ' -f 1 /proc/uptime
awk '$1 == "MemTotal:" {print $2}' /proc/meminfo
```

`grep` selecciona la línea completa. `cut` es cómodo si conocemos el separador. Cuando hay varios espacios de alineación, `awk` con su separación predeterminada permite acceder a los campos sin contar espacios. `$1` dentro de comillas simples pertenece a `awk`.

```bash
read -r carga1 carga5 carga15 resto < /proc/loadavg
printf 'Carga a cinco minutos: %s\n' "$carga5"
equipo=$(hostname)
printf 'Equipo: %s\n' "$equipo"
```

`read` reparte los campos de una línea entre variables. La última recoge lo que queda. `$(…)` captura la salida estándar de una orden. Al procesar decimales en un archivo de intercambio conviene acordar una configuración regional. En `LC_ALL=C awk …` el cambio afecta únicamente a esa orden.

### 6.2. Memoria y unidades

```bash
awk '$1 == "MemAvailable:" {print $2}' /proc/meminfo
```

`awk` busca la fila por su nombre y muestra el segundo campo. En este archivo el kernel etiqueta como `kB` cantidades expresadas en unidades de 1 024 bytes. Dividir por 1 024 proporciona MiB.

```bash
awk '$1 == "MemAvailable:" {printf "%.1f MiB\n", $2 / 1024}' /proc/meminfo
```

Para practicar porcentajes utiliza dos datos simulados en la misma unidad.

```bash
LC_ALL=C awk 'BEGIN {
    total = 4096
    disponible = 1800
    printf "Disponible: %.1f %%\n", 100 * disponible / total
}'
```

El resultado es `43.9 %`. El complemento hasta el 100 % representa la parte no disponible según esta definición. En una lectura real, intenta obtener ambos campos abriendo `/proc/meminfo` una sola vez. Comprueba que se han encontrado antes de calcular el porcentaje.

### 6.3. Capacidad de un sistema de archivos

Para la capacidad, selecciona explícitamente el sistema de archivos y el campo que te interesa.

```bash
df -B1 --output=avail /
```

Obtendrás una cabecera y una cifra en bytes disponibles. Si vas a registrar datos, conserva una unidad estable y deja la conversión a formatos legibles para la presentación.

```bash
df -B1 --output=avail / | awk 'NR == 2 {print $1}'
df --output=pcent / | awk 'NR == 2 {sub(/%$/, "", $1); print $1}'
```

`NR == 2` selecciona la segunda línea. `sub` retira el signo de porcentaje situado al final del campo. Si el primer comando entrega `10737418240` bytes, divide entre 1 024 tres veces para obtener 10 GiB. La columna `pcent` ya contiene un porcentaje redondeado por `df`.

### 6.4. Procesador y contadores acumulativos

Ejecuta estas tres órdenes seguidas.

```bash
head -n 1 /proc/stat
sleep 2
head -n 1 /proc/stat
```

La línea `cpu` resume el tiempo acumulado de todas las CPU lógicas. Los ocho primeros valores corresponden a `user nice system idle iowait irq softirq steal`. Los campos posteriores `guest` y `guest_nice` ya están incluidos en los tiempos de usuario correspondientes.

Para este ejemplo llamaremos **CPU en ejecución** a la suma de `user`, `nice`, `system`, `irq` y `softirq`. Separaremos el tiempo inactivo, la espera de E/S y el tiempo de CPU virtual no disponible. Es una definición concreta que conviene documentar al comparar herramientas.

| Lectura simplificada | Ejecución | Inactiva | Espera E/S | Steal | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Inicial | 1 000 | 2 800 | 150 | 50 | 4 000 |
| Final | 1 120 | 3 050 | 170 | 60 | 4 400 |
| Diferencia | 120 | 250 | 20 | 10 | 400 |

Durante el intervalo han transcurrido 400 unidades de tiempo acumulado entre las CPU. De ellas, 120 se han dedicado a ejecutar trabajo. El porcentaje buscado es `100 × 120 / 400 = 30 %`. Al usar un cociente, se cancelan las unidades.

!!! warning "Por qué evitamos extraer una columna fija de top"
    El idioma, la configuración y el formato pueden cambiar la posición de los campos. Una primera pantalla aislada tampoco define un intervalo de observación elegido por nosotros. Para inspección directa utiliza top. Para una serie temporal, elige una herramienta con intervalo explícito o calcula diferencias entre lecturas.

#### Identificar los campos con Bash

```bash
read -r etiqueta usuario nice sistema idle espera irq softirq steal resto < /proc/stat
printf 'Fila: %s, usuario: %s, inactivo: %s\n' "$etiqueta" "$usuario" "$idle"
getconf CLK_TCK
```

La etiqueta `cpu` identifica la fila agregada. Las siguientes filas, `cpu0`, `cpu1`, etc., corresponden a CPU lógicas. Los tiempos se expresan en unidades de `USER_HZ`. Si `getconf CLK_TCK` devuelve 100, un incremento de 250 unidades equivale a 2,5 segundos de CPU acumulados. En un equipo con varias CPU el tiempo agregado puede superar el tiempo de reloj.

#### Practicar la resta con los datos de la tabla

```bash
delta_trabajo=$((1120 - 1000))
delta_total=$((4400 - 4000))
LC_ALL=C awk -v t="$delta_trabajo" -v n="$delta_total" 'BEGIN {
    if (n <= 0 || t < 0 || t > n) exit 1
    printf "%.2f %%\n", 100 * t / n
}'
```

La aritmética de Bash permite restar enteros. Con `-v` pasamos las diferencias a `awk` para conservar decimales en la división. Si cambias 1120 por 1121, el resultado será `30.25 %`. Si ambas lecturas del total son iguales, el ejemplo termina con estado 1 sin emitir un porcentaje.

Para pasar de la tabla a una medición real tendrás que conservar los valores iniciales antes de leer los finales, utilizar la misma fila en ambas consultas y decidir qué hacer con un intervalo inválido.

### 6.5. Otras métricas como ampliación

```bash
awk '{printf "Minutos desde el arranque: %.1f\n", $1 / 60}' /proc/uptime
grep '^Threads:' "/proc/$$/status"
cat /proc/net/dev
```

En la tabla de red distingue los bloques de recepción y transmisión. Para obtener una tasa, elige la misma interfaz y dirección en ambas muestras. Un incremento de 2 000 000 bytes en cuatro segundos equivale a 500 000 B/s, es decir, 4 Mbit/s en unidades decimales.

### 6.6. Validar antes de registrar

```bash
valor=0
if [[ $valor =~ ^[0-9]+$ ]]; then
    printf 'Entero recibido: %s\n' "$valor"
else
    printf 'Falta el dato o su formato es incorrecto\n' >&2
fi
```

Repite la prueba con `valor=""` y con `valor="12 MiB"`. El patrón admite enteros no negativos. Para decimales con punto puedes utilizar `^[0-9]+([.][0-9]+)?$`. Comprueba el formato antes de realizar operaciones. Un dato ausente convertido automáticamente a cero puede ocultar un fallo de lectura.

| Comprobación | Ejemplo | Decisión |
| --- | --- | --- |
| Lectura completada | Una ruta consultada con `df` no existe. | Registrar el error y omitir la muestra afectada. |
| Coherencia | La memoria disponible supera el total. | Revisar campos y unidades. |
| Intervalo válido | El total acumulado no ha avanzado. | Evitar la división y repetir la lectura. |
| Continuidad | Un contador de red vuelve a cero al reiniciar. | Establecer una nueva lectura inicial. |
| Contraste | Diferencias con `mpstat` o `free`. | Igualar intervalo, unidad y definición antes de concluir que hay un error. |

Para contrastar la CPU del ejemplo, observa la fila `all` de `mpstat 2 5` y calcula aproximadamente `100 - %idle - %iowait - %steal`. El kernel advierte que `iowait` es difícil de atribuir en sistemas multiprocesador y que el contador puede disminuir. Interpreta el resultado junto con la actividad de E/S.

## 📈 7. Línea base de rendimiento

### 7.1. Qué es una línea base

Una **línea base** describe el comportamiento habitual del equipo en condiciones conocidas. Es útil disponer de una referencia en reposo y otra con una carga representativa. Un proceso de cálculo puede ocupar una CPU completa y estar funcionando correctamente.

### 7.2. Intervalo y número de muestras

En `mpstat 2 5` el intervalo es de dos segundos y el número de informes periódicos es cinco. Cubres unos diez segundos. Si tomas una sola muestra de diez segundos, un pico breve quedará más diluido. Para comparar equipos o franjas horarias utiliza la misma resolución y conserva la hora de inicio y final.

### 7.3. Mediciones en reposo

Abre dos terminales en la misma máquina. En la primera ejecuta `top -d 2` y pulsa `1`. En la segunda consulta `nproc` y recoge cinco muestras con `mpstat -P ALL 2 5`. Anota el porcentaje de tiempo inactivo de la fila `all` y la variación entre muestras. Los servicios en segundo plano siguen trabajando incluso en reposo.

### 7.4. Mediciones bajo carga

Si estás en una **VM de prácticas de uso propio**, puedes observar el efecto de una tarea de cálculo breve. Esta orden calcula durante diez segundos una suma de comprobación sobre un flujo de ceros sin crear un archivo de datos.

```bash
timeout 10s sha256sum /dev/zero
```

Se utiliza un flujo sin fin. `timeout` interrumpe el cálculo a los diez segundos, por lo que es normal que no aparezca una suma final y que el estado de salida sea 124. Mantén el límite de tiempo y evita realizar esta prueba en un servidor compartido en uso.

Observa qué proceso sube en la lista, cómo cambia la CPU global y qué ocurre al terminar. En una VM con cuatro vCPU poco ocupadas, un hilo de cálculo puede acercarse al 100 % en la tabla de procesos y aportar alrededor de 25 puntos de uso global. El planificador puede moverlo entre CPU.

Para repetir la medición por intervalos, inicia `mpstat -P ALL 2 5` en la primera terminal y lanza la tarea de cálculo en la segunda. Anota si el primer o último intervalo incluye tiempo de reposo.

### 7.5. Interpretación y correlación de métricas

La siguiente tabla contiene **datos simulados** de una VM con cuatro vCPU. Las filas representan intervalos comparables de una misma tarea.

| Situación | CPU en ejecución | RAM disponible | Espera media de lectura | Tiempo de la tarea |
| --- | ---: | ---: | ---: | ---: |
| Referencia habitual | 32 % | 1 800 MiB | 2 ms | 8 s |
| Observación A | 94 % | 1 730 MiB | 3 ms | 19 s |
| Observación B | 28 % | 1 790 MiB | 42 ms | 26 s |

### 7.6. Identificar posibles cuellos de botella

En A merece la pena revisar la distribución por CPU y los procesos activos. En B empezaría por la actividad del dispositivo y la cola de E/S. El tiempo de la tarea permite comprobar que la variación de las métricas coincide con una degradación que afecta al usuario.

Diez segundos sirven para aprender a medir. Para establecer una referencia fiable, repite la observación en distintos momentos, conserva la configuración y compara cargas equivalentes. Registra también cambios de RAM, vCPU o almacenamiento que puedan alterar la comparación.

## 📝 8. Registro de mediciones mediante scripts Bash

### 8.1. Estructura de una medición

Una cifra como `0.42` puede representar magnitudes muy distintas. Para interpretar la lectura días después, guarda la fecha, el equipo, el nombre de la métrica, su valor y la unidad. Si mide un intervalo, documenta también la ventana temporal.

| Fecha local con desfase | Equipo | Métrica | Valor | Unidad |
| --- | --- | --- | ---: | --- |
| 2026-10-15T10:20:02+02:00 | aula01 | carga_5min | 0.42 | tareas |

La carga media es un promedio de tareas. Sería incorrecto añadirle un signo de porcentaje.

### 8.2. Hora local y UTC

```bash
date --iso-8601=seconds
date -u '+%Y-%m-%dT%H:%M:%SZ'
```

El primer comando utiliza la zona configurada en el equipo e incluye el desfase. El segundo expresa el instante en UTC. Por ejemplo, `10:20:02+02:00` y `08:20:02Z` del mismo día representan el mismo momento. Para comparar varios equipos, comprueba la sincronización de sus relojes.

### 8.3. Cabecera y filas en un CSV

Trabaja en la carpeta de prácticas del apartado 4.1. Este fragmento prepara un archivo de ejemplo con punto y coma como separador.

```bash
archivo="carga-practica.csv"
if [[ ! -s $archivo ]]; then
    printf 'fecha_local;equipo;metrica;valor;unidad\n' > "$archivo"
fi
```

La prueba `-s` indica si el archivo existe y tiene contenido. La negación permite crear la cabecera cuando falta o el archivo está vacío. Ejecuta el fragmento dos veces y comprueba con `head` que la cabecera aparece una sola vez. Suponemos un único escritor y campos sencillos, sin saltos de línea ni puntos y coma internos.

### 8.4. Separar datos y errores

Una orden puede fallar sin producir datos. Si envías sus diagnósticos al CSV, las filas dejan de tener una estructura uniforme. Prueba el siguiente bloque en la carpeta de prácticas. La ruta consultada es deliberadamente inexistente.

```bash
if df --output=avail /ruta-de-prueba-inexistente > /dev/null 2>> incidencias.log; then
    printf 'Consulta correcta\n'
else
    estado=$?
    printf '%s;fallo de consulta;estado=%s\n' "$(date --iso-8601=seconds)" "$estado" >> incidencias.log
fi
tail -n 2 incidencias.log
```

Guardamos `$?` antes de ejecutar otra orden. Con `2>>` conservamos el diagnóstico original. Esta prueba descarta la salida normal porque solo interesa el estado. En una tubería, `set -o pipefail` ayuda a detectar fallos de comandos anteriores al último.

### 8.5. Ejemplo parcial de registro

Después de preparar la cabecera, añade una lectura de carga a cinco minutos. Ejecuta el bloque desde la misma carpeta.

```bash
read -r uno cinco quince resto < /proc/loadavg
if [[ $cinco =~ ^[0-9]+([.][0-9]+)?$ ]]; then
    printf '%s;%s;carga_5min;%s;tareas\n' \
        "$(date --iso-8601=seconds)" "$(hostname)" "$cinco" >> carga-practica.csv
else
    printf 'Carga de cinco minutos no válida\n' >&2
fi
```

Repite la lectura y consulta `tail -n 3 carga-practica.csv`. Dos filas consecutivas pueden tener el mismo valor, especialmente si consultas una media de cinco minutos con pocos segundos de diferencia.

!!! tip "Comprobar el resultado"
    Compara la última fila con la segunda cifra de carga de `uptime`. Si adaptas la ventana temporal, cambia también el nombre de la métrica. Documenta qué lees, qué unidad utilizas y qué ocurre si la lectura falla.

Para practicar la depuración, guarda el fragmento de lectura como `carga.sh` en tu carpeta de prácticas. Usa `bash -n carga.sh` para comprobar la sintaxis y `bash -x carga.sh 2> traza.txt` para ejecutar el fragmento y revisar las expansiones. Recuerda que la segunda orden añade otra muestra si la lectura es válida.

## 🔎 9. Supervisión de servicios y registros del sistema

Una medición describe el uso de recursos. Para comprobar si una aplicación presta servicio, conviene distinguir el estado del proceso, el puerto y la respuesta funcional.

### 9.1. Comprobar el estado del servicio

En un equipo con OpenSSH Server instalado en Ubuntu, prueba estas órdenes.

```bash
systemctl --failed
systemctl is-active ssh.service
systemctl status ssh.service --no-pager
```

- `systemctl --failed` identifica unidades en estado fallido. Un servicio detenido intencionadamente puede no aparecer.
- `systemctl status` aporta contexto sobre la unidad. Si la instalación utiliza activación por socket, revisa también `systemctl status ssh.socket`.

### 9.2. Comprobar los puertos en escucha

```bash
ss -ltn
```

`-l` selecciona sockets en escucha, `-t` selecciona TCP y `-n` conserva las direcciones y puertos numéricos. Comprueba el puerto configurado y la dirección local. Una escucha limitada a `127.0.0.1` no admite conexiones directas desde otro equipo.

### 9.3. Filtrar registros con `journalctl`

```bash
journalctl -u ssh.service -n 10 --no-pager
journalctl -u ssh.service --since "30 minutes ago" --no-pager
journalctl -b -p warning --no-pager
```

La primera consulta muestra las diez últimas entradas de la unidad. La segunda acota la búsqueda por tiempo. La tercera abarca el arranque actual y los avisos o mensajes de mayor gravedad de todas las unidades. Algunos registros requieren permisos adicionales. Una consulta sin resultados también puede significar que estás buscando en la unidad o el intervalo equivocados.

### 9.4. Comprobación funcional

Como comprobación funcional, abre una segunda conexión desde un cliente autorizado con `ssh usuario@servidor`, utilizando los datos reales del equipo. Mantén abierta la sesión original. Una conexión correcta comprueba también parte del recorrido de red y la autenticación para ese usuario.

#### Del síntoma a la actuación

| Síntoma | Primera comprobación | Antes de intervenir |
| --- | --- | --- |
| El sistema responde lentamente | `uptime`, `top`, `vmstat` | Identifica el recurso y el proceso implicados durante la lentitud. |
| Queda poco espacio | `df -h`, `df -i`, `du` | Identifica qué crece, quién lo genera y qué datos se deben conservar. |
| Un servicio deja de responder | `systemctl`, `ss`, `journalctl` | Conserva los mensajes del intervalo y prueba desde el cliente. |
| La memoria disponible desciende | `free`, `vmstat` y `ps` | Compara varias muestras y revisa si la carga de trabajo ha cambiado. |

La supervisión permite decidir si hace falta intervenir. Cambiar prioridades, finalizar procesos, reiniciar servicios o eliminar archivos exige conocer las consecuencias. Registra la situación inicial y, si realizas una actuación autorizada, repite la misma prueba para comprobar su efecto.

## ⚙️ 10. Ejecución periódica de scripts de supervisión

La observación interactiva ayuda mientras el problema está ocurriendo. Para investigar una incidencia que ocurrió de madrugada necesitamos mediciones anteriores. En Linux podemos programar ejecuciones mediante `cron` o temporizadores de `systemd`. Su configuración se estudiará en el tema de **Programación de tareas**.

Una entrada de `cron` puede lanzar una orden con una frecuencia determinada. En `systemd`, una unidad `.timer` establece cuándo se activa una unidad de servicio `.service`. En ambos casos, comprueba primero que la orden funciona sin intervención del usuario.

- **Intervalo y cobertura.** Si cada minuto ejecutas una medición de CPU de dos segundos, solo observas esos dos segundos. Un pico en los 58 segundos restantes puede pasar inadvertido.
- **Identidad y rutas.** Prueba con la cuenta que realizará la tarea, utiliza rutas absolutas y comprueba que puede leer los datos y escribir el resultado.
- **Conservación.** Una fila por minuto equivale a 1 440 filas diarias por equipo. Define cuándo se archivarán los datos y cuánto tiempo se guardarán.
- **Comprobación de la propia recogida.** Revisa la hora de la última muestra, los huecos, los errores y el espacio que ocupan los registros.

### Para practicar

En una VM de laboratorio, compara dos series breves, una en reposo y otra durante una actividad conocida. Anota el número de vCPU, la unidad de cada magnitud y el intervalo medido. Elige una diferencia que observes y contrástala con otra herramienta. Si el resultado no confirma tu primera interpretación, explica qué dato adicional necesitarías.

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación oficial y recursos en Internet"
    * **Programación didáctica de ASO 2026-2027.** IES Marcos Zaragoza, `2ASIX_ASO_2627.pdf`, págs. 10-12. Criterios de evaluación del módulo, incluido el CE10-RA7.
    * **Material de partida.** José Ramón Soria Nieto, *UD4. Fundamentos de administración de Linux. Supervisión y mantenimiento*, IES Marcos Zaragoza. Organización temática basada en la [página de Windows Server](../windows-server/supervision-mantenimiento.md).
    * **Kernel de Linux.** [Sistema de archivos /proc, memoria y estadísticas de CPU](https://docs.kernel.org/filesystems/proc.html).
    * **Manuales de Linux.** [Procesos en /proc](https://man7.org/linux/man-pages/man5/proc_pid.5.html) y [campos de /proc/stat](https://man7.org/linux/man-pages/man5/proc_stat.5.html).
    * **GNU Bash.** [Manual de referencia](https://www.gnu.org/software/bash/manual/bash.html).
    * **procps-ng.** [ps](https://man7.org/linux/man-pages/man1/ps.1.html), [top](https://man7.org/linux/man-pages/man1/top.1.html), [uptime](https://man7.org/linux/man-pages/man1/uptime.1.html), [free](https://man7.org/linux/man-pages/man1/free.1.html) y [vmstat](https://man7.org/linux/man-pages/man8/vmstat.8.html).
    * **sysstat.** [mpstat](https://man7.org/linux/man-pages/man1/mpstat.1.html), [pidstat](https://man7.org/linux/man-pages/man1/pidstat.1.html), [iostat](https://man7.org/linux/man-pages/man1/iostat.1.html) y [sar](https://man7.org/linux/man-pages/man1/sar.1.html).
    * **GNU Coreutils.** [df](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html) y [du](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html).
    * **systemd.** [systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) y [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html).
    * **Docente y autor del material original.** José Ramón Soria Nieto, Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco curricular.** Administración de Sistemas Operativos, 2.º de ASIR / ASIX. [Real Decreto 1629/2009, módulo 0374](https://www.boe.es/buscar/doc.php?id=BOE-A-2009-18355).
    * **Elaboración.** Adaptación didáctica con apoyo de inteligencia artificial. Los resultados numéricos son ilustrativos. Los ejemplos requieren comprobación en el entorno de aula.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
