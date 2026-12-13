# Casos prácticos y resolución de problemas

En esta página vas a combinar las estructuras anteriores en tres programas independientes. Guarda cada script en la carpeta de prácticas, prueba primero las llamadas propuestas y modifica después un solo dato cada vez. Así podrás identificar qué parte del programa cambia el resultado.

## 1. Buscador de frases con opciones

Queremos localizar texto literal en un archivo. Quien ejecuta el programa puede pedir que se ignoren las mayúsculas con `-i` o que se numeren las líneas con `-n`. El texto puede contener espacios y caracteres como el punto.

### Preparar las entradas

```bash
printf '%s\n' 'La luna sale.' 'Luna llena' 'Sol y luna' 'Lunes' > frases.txt
```

Podríamos escribir un `if` para cada combinación de opciones. Resulta más sencillo ir añadiendo las opciones solicitadas a un array y ejecutar una sola búsqueda.

### Script buscar-frase.sh

```bash
#!/bin/bash
uso() {
    printf 'Uso: bash %s [-i] [-n] TEXTO ARCHIVO\n' "$0" >&2
    exit 2
}

opciones=()
while getopts ':in' opcion; do
    case "$opcion" in
        i) opciones+=(-i) ;;
        n) opciones+=(-n) ;;
        *) uso ;;
    esac
done
shift "$((OPTIND - 1))"

(( $# == 2 )) || uso
texto=$1
archivo=$2
[[ -n $texto ]] || uso

if [[ ! -f $archivo || ! -r $archivo ]]; then
    printf 'Archivo no disponible: %s\n' "$archivo" >&2
    exit 2
fi

if grep -F "${opciones[@]}" -- "$texto" < "$archivo"; then
    exit 0
else
    estado=$?
    if (( estado == 1 )); then
        printf 'Sin coincidencias.\n' >&2
    fi
    exit "$estado"
fi
```

### Cómo se interpretan los argumentos

1. `getopts` lee una opción en cada vuelta. Los dos puntos iniciales permiten gestionar los errores en el propio script. Ni `i` ni `n` necesitan un valor.
2. `OPTIND` identifica el siguiente argumento pendiente. `shift` retira los ya procesados. Ahora `$1` es el texto y `$2`, el archivo.
3. `grep -F` interpreta el texto literalmente. El separador `--` marca el final de las opciones de `grep`. La redirección entrega el archivo por la entrada estándar.
4. Si falla la búsqueda, se guarda `$?` antes de imprimir nada. El estado 1 significa que no hubo coincidencias. Un error de lectura conserva su propio diagnóstico.

### Comprobar el resultado

```bash
bash buscar-frase.sh -in luna frases.txt
bash buscar-frase.sh '.' frases.txt
bash buscar-frase.sh nube frases.txt
printf 'Estado: %d\n' "$?"
```

La primera llamada debe mostrar lo siguiente.

```text
1:La luna sale.
2:Luna llena
3:Sol y luna
```

La segunda solo encuentra la primera línea porque contiene un punto literal. La tercera devuelve 1. Prueba también `bash buscar-frase.sh -x luna frases.txt` para comprobar el mensaje de uso y el estado 2.

**Ampliación.** Añade la opción `-v` para seleccionar las líneas que no contengan el texto. Tendrás que modificar la cadena de opciones, el `case` y la ayuda. Con `-iv luna` debería quedar únicamente `Lunes`.

## 2. Resumen de un concurso de palabras

Cada fila de un archivo representa una ronda. El primer campo contiene el nombre del participante y el segundo, los puntos obtenidos, de 0 a 10. Vamos a sumar las rondas por persona, conservar el orden de primera aparición y avisar de los registros incorrectos.

### Preparar las entradas

```bash
printf '%s\n' 'Ana Sol;8' 'Pau;6' 'Ana Sol;5' 'Eva;once' \
    'Pau;10' 'Leo;0' 'Eva;7;extra' > rondas.txt
```

Para guardar las puntuaciones usaremos un **array asociativo**, disponible en Bash 4 y posteriores. Sus claves serán nombres en lugar de índices numéricos. Un segundo array conservará el orden de presentación.

### Script puntos.sh

```bash
#!/bin/bash
if (( $# != 1 )) || [[ ! -f $1 || ! -r $1 ]]; then
    printf 'Uso: bash %s ARCHIVO_LEGIBLE\n' "$0" >&2
    exit 2
fi

declare -A puntos=()
orden=()
linea=0
errores=0
patron='^([[:alpha:]]+([ ][[:alpha:]]+)*);([0-9]|10)$'

while IFS= read -r fila || [[ -n $fila ]]; do
    linea=$((linea + 1))
    if [[ $fila =~ $patron ]]; then
        nombre=${BASH_REMATCH[1]}
        valor=${BASH_REMATCH[3]}
        if [[ -z ${puntos[$nombre]+existe} ]]; then
            orden+=("$nombre")
            puntos[$nombre]=0
        fi
        previo=${puntos[$nombre]}
        puntos[$nombre]=$((previo + valor))
    else
        printf 'Fila %d descartada: %s\n' "$linea" "$fila" >&2
        errores=$((errores + 1))
    fi
done < "$1" || exit 1

for nombre in "${orden[@]}"; do
    printf '%s;%d\n' "$nombre" "${puntos[$nombre]}"
done
printf 'Filas descartadas: %d\n' "$errores" >&2
```

### Leer la expresión regular por partes

| Parte | Significado |
| --- | --- |
| `^` y `$` | La fila entera debe ajustarse al patrón. |
| `[[:alpha:]]+` | Una o más letras según la configuración regional. |
| `([ ][[:alpha:]]+)*` | Cero o más palabras adicionales precedidas por un espacio. |
| `;` | Un único separador entre nombre y puntuación. |
| `([0-9]|10)` | Una cifra o el número 10. |

Los paréntesis crean grupos numerados de izquierda a derecha por su apertura. En `Ana Sol;8`, `BASH_REMATCH[0]` contiene la fila completa, el grupo 1 contiene `Ana Sol` y el grupo 3 contiene `8`. El grupo 2 corresponde a la parte repetida del nombre. Conviene copiar los grupos antes de realizar otra comparación con `=~`.

La expansión `${puntos[$nombre]+existe}` produce la palabra `existe` si ya se asignó esa clave. De esta forma distinguimos un participante nuevo de otro que obtuvo cero puntos. Los nombres se admiten con letras y espacios simples. Para este ejercicio se rechazan guiones, cifras y otros símbolos.

### Separar datos y diagnósticos

```bash
bash puntos.sh rondas.txt > totales.txt 2> incidencias.txt
cat totales.txt
cat incidencias.txt
```

En `totales.txt` deben aparecer estas tres líneas.

```text
Ana Sol;13
Pau;16
Leo;0
```

En `incidencias.txt` se identifican las filas 4 y 7 y se indica que se han descartado dos. El programa considera que completar el resumen con avisos es una ejecución correcta. Si necesitases exigir un archivo íntegramente válido, podrías devolver un código distinto cuando `errores` sea mayor que cero.

**Ampliación.** Añade una ronda `Leo;4`. Comprueba que Leo aparece una sola vez con 4 puntos. Después aplica `sort -t ';' -k2,2nr totales.txt` para consultar la clasificación sin cambiar el orden del archivo.

## 3. Generador de un índice de documentos

Tenemos una carpeta con archivos de texto. Queremos producir un índice Markdown con el nombre de cada archivo y su número de líneas. Al repetir la operación, el índice debe reflejar el contenido actual de la carpeta.

### Preparar las entradas

```bash
mkdir -p cuentos
printf 'Una vez\nFin\n' > "cuentos/El viaje.txt"
printf 'Sol\nMar\nLuz\n' > cuentos/Haiku.txt
: > cuentos/Borrador.txt
```

El programa escribirá en la salida estándar. Así podrás revisar el resultado en pantalla antes de decidir dónde guardarlo.

### Script indice.sh

```bash
#!/bin/bash
emitir_fila() {
    local ruta="$1"
    local nombre="${ruta##*/}"
    local lineas

    lineas=$(awk 'END {print NR+0}' < "$ruta") || return 1
    printf '| %s | %s |\n' "$nombre" "$lineas"
}

if (( $# != 1 )) || [[ ! -d $1 || ! -r $1 || ! -x $1 ]]; then
    printf 'Indica un directorio accesible.\n' >&2
    exit 2
fi

carpeta=$1
cantidad=0
printf '# Índice de lecturas\n\n'
printf '| Documento | Líneas |\n'
printf '| --- | ---: |\n'

for ruta in "$carpeta"/*.txt; do
    [[ -f $ruta ]] || continue
    if ! emitir_fila "$ruta"; then
        printf 'No se pudo procesar %s\n' "$ruta" >&2
        exit 1
    fi
    cantidad=$((cantidad + 1))
done

printf '\nDocumentos: %d\n' "$cantidad"
```

### Seguir el recorrido de un nombre

Para `cuentos/El viaje.txt`, el patrón `"$carpeta"/*.txt` conserva los espacios de la carpeta y deja libre el comodín. La expansión `${ruta##*/}` elimina el prefijo más largo que termina en `/`. El nombre resultante es `El viaje.txt`.

`NR` es el número de registros leídos por `awk`. Con el separador predeterminado cuenta también una última línea sin salto final. En un archivo vacío devuelve 0. La función declara `lineas` y realiza la asignación en otra orden para conservar el estado de la sustitución.

### Comprobar la salida

```bash
bash indice.sh cuentos
bash indice.sh cuentos > indice.md
cat indice.md
```

El resultado, una vez representado como tabla, será similar al siguiente. El orden de los nombres puede variar según la configuración regional.

| Documento | Líneas |
| --- | ---: |
| Borrador.txt | 0 |
| El viaje.txt | 2 |
| Haiku.txt | 3 |

**Documentos** 3

Este ejemplo recorre únicamente archivos visibles con extensión `.txt` del primer nivel. Para simplificar, presupone nombres sin caracteres especiales de Markdown, como barras verticales o acentos graves, y sin saltos de línea.

### Evitar que un fallo sustituya un índice válido

Con `> indice.md`, la redirección abre el destino antes de empezar. Si la lectura falla a mitad, el índice puede quedar incompleto. El siguiente script auxiliar, `publicar-indice.sh`, prepara el resultado en un archivo temporal situado junto al destino.

```bash
#!/bin/bash
tmp=$(mktemp ./indice.XXXXXX) || exit 1
trap 'rm -f -- "$tmp"' EXIT

if bash ./indice.sh "$@" > "$tmp"; then
    mv -T -- "$tmp" ./indice.md || exit 1
    printf 'Índice actualizado.\n'
else
    printf 'Se conserva el índice anterior.\n' >&2
    exit 1
fi
```

Ejecuta `bash publicar-indice.sh cuentos` desde la carpeta que contiene ambos scripts. Después prueba una carpeta inexistente. En la segunda ejecución, `indice.sh` devuelve 2, el archivo temporal se elimina al salir y el índice previo permanece intacto. `mv -T` es una opción de GNU disponible en Linux que trata el destino como nombre de archivo.

**Ampliación.** Prueba una carpeta vacía y otra cuyo nombre incluya espacios. En el primer caso, el índice debe contener la cabecera y un total de cero documentos. En el segundo, pasa la ruta entre comillas.

## Guía rápida de diagnóstico

| Síntoma | Qué revisar primero |
| --- | --- |
| Un nombre se divide en varias partes. | Comprueba las comillas en la llamada y dentro del script. |
| El resultado incluye avisos. | Revisa qué mensajes deberían llevar `>&2`. |
| Se imprime un nombre con asterisco. | Comprueba si el patrón encontró algún archivo. |
| El contador cambia de valor al salir del bucle. | Revisa si la tubería ha creado un subshell. |
| El código de salida parece incorrecto. | Averigua qué orden se ejecutó inmediatamente antes de leer `$?`. |
| Un script funciona desde una carpeta y falla desde otra. | Consulta `pwd` y localiza las rutas relativas. |

Para depurar cualquiera de estos casos, conserva una entrada pequeña, anota la salida esperada y ejecuta `bash -x` sobre el script. Compara el primer paso que se desvía del resultado previsto.

---

[← Gestión de errores, depuración y documentación](bash-depuracion.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html), [Estructuras condicionales](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html), [Órdenes internas de Bourne y getopts](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html).
    * **Recursos complementarios:** [GNU Grep](https://www.gnu.org/software/grep/manual/grep.html), [GNU Awk](https://www.gnu.org/software/gawk/manual/gawk.html), [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
