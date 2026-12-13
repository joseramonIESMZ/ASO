# Parámetros y argumentos en scripts

Un mismo script puede trabajar con archivos o textos diferentes en cada ejecución. Para conseguirlo, podemos pasarle esos datos en la línea de comandos.

En `bash ficha.sh "Ana Sol" Alicante`, los **argumentos** son los valores que proporcionamos al script. Los **parámetros posicionales** son los nombres que permiten consultarlos desde dentro.

## Una ficha con dos datos

Guarda el siguiente contenido en `ficha.sh`.

```bash
#!/bin/bash
printf 'Archivo: %s\n' "$0"
printf 'Argumentos recibidos: %s\n' "$#"
printf 'Nombre: %s\n' "$1"
printf 'Ciudad: %s\n' "${2:-sin indicar}"
```

Prueba estas tres llamadas y compara el número de argumentos.

```bash
bash ficha.sh "Ana Sol" Alicante
bash ficha.sh Ana Sol Alicante
bash ficha.sh "Ana Sol"
```

| Llamada | `$#` | Nombre | Ciudad |
| --- | --- | --- | --- |
| Primera | 2 | Ana Sol | Alicante |
| Segunda | 3 | Ana | Sol |
| Tercera | 1 | Ana Sol | sin indicar |

Las comillas se interpretan antes de iniciar el script. En la segunda llamada el valor Alicante queda en `$3` y el programa no lo utiliza. `$0` identifica la forma en que se ha invocado el script y queda fuera del recuento. A partir del décimo parámetro usa llaves, por ejemplo `${10}`.

## Todos los argumentos juntos o por separado

Guarda este segundo ejemplo como `argumentos.sh`.

```bash
#!/bin/bash
printf 'Por separado:\n'
printf '  <%s>\n' "$@"
printf 'En conjunto:\n'
printf '  <%s>\n' "$*"
```

Ejecuta `bash argumentos.sh "Ana Sol" Luis "Mar Gil"`.

```text
Por separado:
  <Ana Sol>
  <Luis>
  <Mar Gil>
En conjunto:
  <Ana Sol Luis Mar Gil>
```

`"$@"` conserva los límites de los argumentos, incluso los vacíos. `"$*"` los reúne en una cadena usando el primer carácter de `IFS`, habitualmente un espacio. Si vas a reenviar los argumentos a otro comando, normalmente te interesará `"$@"`.

## Consumir un argumento con shift

En `etiquetas.sh` el primer dato será una categoría y el resto serán elementos. La expresión `${1:?mensaje}` interrumpe el script con un diagnóstico si falta el parámetro o está vacío.

```bash
#!/bin/bash
categoria=${1:?Falta la categoría}
shift
: "${1:?Indica al menos un elemento}"
printf 'Categoría: %s\n' "$categoria"
printf '  - %s\n' "$@"
```

```bash
bash etiquetas.sh Frutas pera "manzana verde"
```

`shift` descarta el primer parámetro posicional y desplaza los demás. Ahora `$1` contiene `pera` y `$#` vale 2. La orden interna `:` permite evaluar la comprobación sin imprimir un resultado. En la próxima página veremos cómo hacer estas validaciones con `if` y mensajes personalizados.

## Opciones con nombre

En `bash saludo.sh -n Ana`, `-n` puede indicar que el dato siguiente es un nombre. Bash incorpora `getopts` para leer opciones cortas. Este fragmento de `saludo.sh` procesa una sola opción y anticipa el uso de `if`.

```bash
#!/bin/bash
nombre=visitante
if getopts 'n:' opcion; then
    nombre=$OPTARG
fi
printf 'Hola, %s\n' "$nombre"
```

En `n:`, los dos puntos indican que `-n` necesita un valor. Al reconocerla, `getopts` guarda la letra en `opcion` y el dato en `OPTARG`. Esta versión introductoria presupone una llamada correcta. En los casos prácticos veremos cómo leer varias opciones y rechazar las desconocidas.

## Para practicar

Modifica `ficha.sh` para aceptar un tercer dato, el idioma. Si no se proporciona o está vacío, muestra `es`. Comprueba los dos casos con `bash ficha.sh "Ana Sol" Elche` y `bash ficha.sh "Ana Sol" Elche val`.

---

[← Sustitución de comandos](bash-sustitucion.md) · [Estructuras condicionales →](bash-condicionales.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Parámetros posicionales](https://www.gnu.org/software/bash/manual/html_node/Positional-Parameters.html), [Parámetros especiales](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html), [Órdenes internas de Bourne y getopts](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
