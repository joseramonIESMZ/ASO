# Variables y expansiones

Una variable da nombre a un dato para poder reutilizarlo. Una **expansión** ocurre cuando Bash sustituye una expresión por el valor que corresponde antes de ejecutar la orden.

## Asignar y consultar un valor

```bash
nombre="Ana Pérez"
curso=2
printf 'Nombre: %s. Curso: %s\n' "$nombre" "$curso"
printf 'Archivo: %s\n' "${curso}_grupo.txt"
```

En la asignación escribimos el nombre sin `$` y sin espacios alrededor de `=`. Para consultar el valor usamos `$nombre` o `${nombre}`. Las llaves delimitan el nombre cuando le sigue texto que podría formar parte de él. `$curso_grupo` consultaría otra variable.

Usa letras, cifras y el guion bajo, sin empezar por una cifra. Bash distingue `nombre` de `Nombre`. Conviene reservar nombres como `PATH` y `HOME` para el entorno del sistema.

## El efecto de las comillas

```bash
titulo="La isla misteriosa"
printf '<%s>\n' "$titulo"
printf '<%s>\n' '$titulo'
printf '<%s>\n' $titulo
```

Observa cuántas veces aparece el par de signos `< >` en cada llamada.

| Expresión | Argumentos de datos que recibe `printf` |
| --- | --- |
| `"$titulo"` | Un argumento con las tres palabras. |
| `'$titulo'` | Un argumento con el texto literal `$titulo`. |
| `$titulo` | Con la configuración habitual, tres argumentos. También podrían expandirse comodines. |

La barra inversa protege caracteres fuera de comillas o determinados caracteres dentro de comillas dobles. Por ejemplo, `printf "%s\n" "\$titulo"` imprime el nombre literal con el signo de dólar.

!!! tip "Regla práctica"
    Cuando una variable representa un nombre, una ruta o una frase que debe viajar como un solo argumento, utiliza comillas dobles. Las comillas de la asignación no se almacenan en el valor.

## Variables del shell y del entorno

```bash
materia_taller=Bash
printf '%s\n' "$materia_taller"
bash -c 'printf "Hijo: %s\n" "${materia_taller:-sin dato}"'
export materia_taller
bash -c 'printf "Hijo: %s\n" "$materia_taller"'
unset materia_taller
```

Partiendo de una variable nueva, el primer proceso hijo muestra `sin dato`. Tras `export`, los nuevos procesos reciben una copia de la variable. `unset` la elimina de la sesión. La expresión `${variable:-alternativa}` usa la alternativa si la variable no existe o está vacía.

Puedes proteger un valor frente a posteriores asignaciones con `readonly`. Aquí lo probamos dentro de un subshell para limitar su duración.

```bash
( readonly idioma=es; printf '%s\n' "$idioma" )
```

## Leer una respuesta del teclado

Guarda este ejemplo como `saludo.sh` y ejecútalo con `bash saludo.sh`.

```bash
#!/bin/bash
printf '¿Cómo te llamas? '
IFS= read -r nombre
printf 'Hola, %s\n' "${nombre:-visitante}"
```

`read` toma una línea de la entrada estándar. `-r` conserva las barras inversas e `IFS=` evita eliminar espacios iniciales y finales. Prueba a pulsar Intro sin escribir nada.

## Texto, números y operaciones

```bash
cantidad=7
precio=3
printf '%s\n' "$cantidad*$precio"
total=$((cantidad * precio))
printf 'Importe: %d euros\n' "$total"
printf 'Cociente: %d. Resto: %d\n' "$((7 / 3))" "$((7 % 3))"
```

La primera orden imprime el texto `7*3`. La expansión aritmética `$((…))` calcula 21. Bash trabaja aquí con enteros, por lo que la división da 2 y el resto es 1. Valida las entradas del usuario antes de utilizarlas en expresiones aritméticas.

## Arrays indexados

Un array permite asociar varios valores a un nombre. Los índices empiezan en cero.

```bash
ciudades=("Elche" "La Vila Joiosa" "Altea")
printf 'Segunda: %s\n' "${ciudades[1]}"
printf 'Cantidad: %s\n' "${#ciudades[@]}"
printf 'Destino: %s\n' "${ciudades[@]}"
```

Dentro de comillas dobles, `${ciudades[@]}` entrega un argumento por elemento. La Vila Joiosa se mantiene como una sola ciudad. El mismo principio se aplica a los argumentos de un script.

## Para practicar

Añade `ciudades+=("Sant Joan")` y repite las dos últimas órdenes. Debes obtener cuatro destinos en cuatro líneas. Después compara `"${ciudades[*]}"`, que reúne los elementos en un único argumento.

---

[← Introducción a los scripts en Bash](bash-scripts.md) · [Sustitución de comandos →](bash-sustitucion.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Expansión de parámetros](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html), [Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html), [Órdenes internas de Bash](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
