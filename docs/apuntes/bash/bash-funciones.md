# Funciones en Bash

Cuando varias partes de un script realizan la misma operación, podemos agruparla bajo un nombre. Una **función** permite llamar a ese bloque tantas veces como sea necesario y darle datos diferentes en cada llamada.

## Definir y llamar

```bash
saludar() {
    printf 'Hola, %s.\n' "$1"
}

saludar "Ana Sol"
saludar Luis
```

La definición registra la función. El cuerpo se ejecuta al escribir su nombre como si se tratara de un comando. Los paréntesis vacíos forman parte de la definición. Al llamarla, los argumentos se escriben detrás del nombre, separados por espacios.

## Los parámetros de la función

Guarda el ejemplo en `ficha-funcion.sh` y prueba `bash ficha-funcion.sh viernes`.

```bash
#!/bin/bash
mostrar_ficha() {
    local nombre="$1"
    local ciudad="$2"
    printf '%s vive en %s.\n' "$nombre" "$ciudad"
    printf 'Datos de la función: %d\n' "$#"
}

mostrar_ficha "Ana Sol" Elche
printf 'Primer dato del script: %s\n' "$1"
```

Dentro de la función, `$1` representa a Ana Sol, `$2` contiene Elche y `$#` vale 2. Al regresar se recuperan los parámetros del script. La última línea muestra viernes. `$0` sigue identificando el script.

## Ámbito de las variables

```bash
color=azul
mostrar_color() {
    local color=verde
    printf 'Dentro: %s\n' "$color"
}

mostrar_color
printf 'Fuera: %s\n' "$color"
```

`local` crea una variable cuyo valor deja de estar disponible al terminar la llamada. En este ejemplo, dentro se imprime verde y fuera azul. Si eliminas `local`, la asignación modifica la variable exterior. En Bash, una función llamada desde otra también puede ver las variables locales de quien la llama. Pasar explícitamente los datos facilita seguir el programa.

## Devolver un estado con return

```bash
es_par() {
    local n="$1"
    (( n % 2 == 0 )) && return 0
    return 1
}

if es_par 8; then
    printf 'Es par\n'
else
    printf 'Es impar\n'
fi
```

Este ejemplo presupone un entero válido. `return` finaliza la función y comunica un estado al código que la llamó. `return 0` indica éxito. Si omites `return`, se utiliza el estado de la última orden ejecutada. `exit` puede terminar el script completo, por lo que conviene reservarlo para cuando deba finalizar el programa.

## Obtener un dato mediante la salida estándar

```bash
formar_nombre() {
    local base="$1"
    local extension="$2"
    printf '%s.%s\n' "$base" "$extension"
}

archivo=$(formar_nombre "Mis notas" txt)
printf 'Resultado: %s\n' "$archivo"
```

El resultado es `Mis notas.txt`. Para producir texto utilizamos `printf` y capturamos la salida con `$(…)`. Si la función escribe también un aviso en la salida estándar, ese aviso pasará a formar parte de `archivo`. Envía los diagnósticos a `stderr` con `>&2`.

!!! tip "Una función puede comunicar dos cosas"
    Una función de búsqueda puede imprimir la línea encontrada y devolver estado 0. Si no encuentra nada, puede dejar la salida vacía y devolver 1. Diseña ambos comportamientos antes de escribir la función.

## Compartir funciones entre scripts

Crea `utilidades.sh` con esta definición. El archivo solo declara la función.

```bash
rotulo() {
    printf '\n=== %s ===\n' "$1"
}
```

En la misma carpeta, guarda `principal.sh`.

```bash
#!/bin/bash
source ./utilidades.sh || exit 1

rotulo "Listado"
printf '%s\n' pera kiwi
rotulo "Fin"
```

Ejecuta `bash principal.sh` desde esa carpeta. `source` carga las definiciones en el intérprete actual. Con `bash utilidades.sh` se crearían en otro proceso y no quedarían disponibles al terminar. Carga únicamente archivos de confianza, ya que también se ejecutaría cualquier orden escrita fuera de las funciones.

## Para practicar

Añade a `utilidades.sh` una función `despedir` que reciba un nombre. Llámala dos veces desde `principal.sh` y comprueba que funciona con nombres compuestos. Después sustituye `rotulo "Fin"` por una llamada que utilice el primer argumento del script con el valor predeterminado `Fin`.

---

[← Bucles y estructuras repetitivas](bash-bucles.md) · [Gestión de errores, depuración y documentación →](bash-depuracion.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Funciones de shell](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html), [Parámetros posicionales](https://www.gnu.org/software/bash/manual/html_node/Positional-Parameters.html), [Órdenes internas de Bourne y getopts](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
