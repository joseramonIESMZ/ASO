# Gestión de errores, depuración y documentación

Un script que funciona con los datos del ejemplo todavía puede fallar si falta un argumento, si el archivo no puede leerse o si se ejecuta desde otra carpeta. Vamos a distinguir tres tipos de problema y a comprobarlos por separado.

| Tipo de problema | Ejemplo | Primera comprobación |
| --- | --- | --- |
| Sintaxis | Falta `fi` al cerrar un condicional. | `bash -n archivo.sh` |
| Ejecución | La ruta recibida no existe. | Leer el diagnóstico y comprobar el estado. |
| Lógica | Se cuentan líneas vacías por error. | Comparar el resultado con una entrada conocida. |

## Un script con un contrato claro

Guarda este archivo como `lineas.sh`. Su salida estándar contiene únicamente el recuento. Los avisos y errores tienen su propio canal.

```bash
#!/bin/bash
# Uso: bash lineas.sh ARCHIVO
# Cuenta líneas con al menos un carácter que no sea un espacio en blanco.
# Estados: 0 correcto, 1 fallo de lectura o proceso, 2 uso incorrecto.

if (( $# != 1 )); then
    printf 'Uso: bash %s ARCHIVO\n' "$0" >&2
    exit 2
fi

archivo=$1
if [[ ! -f $archivo || ! -r $archivo ]]; then
    printf 'No puedo leer el archivo: %s\n' "$archivo" >&2
    exit 1
fi

awk 'NF > 0 {n++} END {print n+0}' < "$archivo" || exit 1
```

`NF` es el número de campos que `awk` ha encontrado en el registro. Con su separación predeterminada, una línea vacía o formada solo por espacios y tabuladores tiene cero campos. `END` se ejecuta al acabar la lectura. Sumar cero garantiza una salida numérica incluso si no hubo datos.

La comprobación de la ruta permite dar un mensaje comprensible. Aun así, el archivo podría desaparecer después. Por eso también comprobamos la orden de lectura.

## Diseñar pruebas pequeñas

```bash
printf '%s\n' 'uno' '' '   ' 'dos' > "mis datos.txt"
bash lineas.sh "mis datos.txt"
printf 'Estado: %d\n' "$?"
bash lineas.sh
printf 'Estado: %d\n' "$?"
bash lineas.sh no-existe.txt
printf 'Estado: %d\n' "$?"
```

| Entrada | Resultado esperado | Estado |
| --- | --- | --- |
| `"mis datos.txt"` | Imprime 2. | 0 |
| Sin argumentos | Explica el uso por `stderr`. | 2 |
| Ruta inexistente | Identifica el archivo por `stderr`. | 1 |

Los códigos 1 y 2 son una decisión de diseño de este ejemplo. Consulta el manual antes de atribuir ese significado a otros programas.

## Comprobar la sintaxis y seguir la ejecución

```bash
bash -n lineas.sh
bash -x lineas.sh "mis datos.txt" 2> traza.txt
cat traza.txt
```

`-n` lee las instrucciones sin ejecutarlas. Una comprobación correcta suele terminar sin texto. `-x` ejecuta el script y muestra las órdenes tras expandir sus argumentos. Puedes activar la traza solo en una zona mediante `set -x` y desactivarla con `set +x`. Evita registrar datos privados o contraseñas.

Si tienes instalado ShellCheck, ejecuta `shellcheck lineas.sh`. Esta herramienta analiza el código sin ejecutarlo y señala problemas frecuentes, por ejemplo expansiones sin comillas. Revisa cada aviso y vuelve a probar el comportamiento.

## Opciones que cambian el tratamiento de errores

| Opción | Efecto y precaución |
| --- | --- |
| `set -u` | Detecta expansiones de variables sin definir. Para argumentos opcionales utiliza valores predeterminados como `${1:-}`. |
| `set -e` | Puede finalizar el script al fallar una orden. Tiene excepciones, entre ellas las pruebas de `if` y determinadas posiciones de `&&` y `||`. |
| `set -o pipefail` | Una tubería devuelve el estado del último componente que falló, o cero si todos tuvieron éxito. |

Prueba el comportamiento de `pipefail` sin cambiar permanentemente las opciones de tu terminal.

```bash
(
    set +o pipefail
    false | true
    printf 'Sin pipefail: %d\n' "$?"
    set -o pipefail
    false | true
    printf 'Con pipefail: %d\n' "$?"
)
```

Primero se imprime 0 y después 1. Una búsqueda sin coincidencias también puede devolver 1 de forma prevista. Trata explícitamente esos casos antes de adoptar opciones globales.

## Registrar actividad y limpiar archivos temporales

```bash
registrar() {
    printf '[%s] %s\n' "$(date '+%F %T')" "$1" >> actividad.log
}
registrar "Comienza la lectura"
```

`>>` conserva las entradas anteriores. Esta elección es adecuada para un registro. En un informe que se vuelve a generar con los mismos datos, añadir repetidamente las mismas filas produciría duplicados.

Cuando necesites un archivo temporal, deja que `mktemp` elija una ruta libre. Prueba este ejemplo como script independiente.

```bash
#!/bin/bash
temporal=$(mktemp) || exit 1
trap 'rm -f -- "$temporal"' EXIT
trap 'exit 130' INT
printf 'Dato provisional\n' > "$temporal" || exit 1
cat "$temporal"
```

`trap` deja preparada una acción para un evento. Las comillas simples retrasan la expansión de `$temporal` hasta la salida. Si se recibe una interrupción `INT`, la segunda acción pide terminar con estado 130 y se ejecuta la limpieza de `EXIT`. Un cierre forzado como `SIGKILL` impide ejecutar esa limpieza.

## Documentar y repetir

La **idempotencia** consiste en alcanzar el mismo estado al repetir una operación con los mismos datos. Por ejemplo, `mkdir -p resultados` deja preparado el directorio tanto la primera vez como las siguientes. El registro de actividad, en cambio, crece intencionadamente en cada ejecución.

Documenta qué acepta el script, qué produce, qué modifica y qué estados devuelve. Explica en los comentarios las decisiones que no se deducen fácilmente de las órdenes.

## Para practicar

Crea un archivo vacío con `: > vacio-prueba.txt` en la carpeta de prácticas. Comprueba que `lineas.sh` imprime 0 y termina con estado 0. Son dos datos independientes. El primero es el recuento y el segundo confirma que el cálculo se ha completado.

---

[← Funciones en Bash](bash-funciones.md) · [Casos prácticos y resolución de problemas →](bash-troubleshooting.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Opciones de set](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html), [Estados de salida](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html), [Órdenes internas de Bourne y getopts](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html).
    * **Recursos complementarios:** [ShellCheck](https://www.shellcheck.net/).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
