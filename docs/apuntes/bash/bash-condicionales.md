# Estructuras condicionales

Una decisión en Bash parte del resultado de ejecutar una orden. El bloque que sigue a `then` se ejecuta cuando la orden devuelve el estado **0**. Este detalle ayuda a entender por qué podemos colocar tanto una comparación como un comando directamente detrás de `if`.

## La estructura if

Guarda este ejemplo como `buscar.sh`. Crea antes el archivo con `printf '%s\n' azul verde > colores.txt`.

```bash
#!/bin/bash
if grep -qx 'azul' colores.txt; then
    printf 'La lista contiene azul.\n'
else
    printf 'No se ha podido confirmar la coincidencia.\n'
fi
```

`-q` evita imprimir la coincidencia y `-x` exige que coincida la línea completa. El punto y coma separa la orden de `then` cuando ambas están en la misma línea. `fi` cierra la estructura. El bloque `else` es opcional.

`grep` devuelve 1 si no encuentra coincidencias y un valor mayor si se produce un error. Por eso el mensaje del ejemplo es prudente. En la última página trataremos los estados por separado.

## test, corchetes simples y dobles

```bash
nombre="Ana Sol"
test -n "$nombre" && printf 'Hay un nombre\n'
[ -n "$nombre" ] && printf 'Hay un nombre\n'
[[ -n $nombre ]] && printf 'Hay un nombre\n'
```

Las tres comprobaciones verifican que la longitud del texto sea mayor que cero. `[` es una orden equivalente a `test` que exige un último argumento `]`. Los espacios interiores son necesarios. En `[ ]` conviene entrecomillar las expansiones para conservar cada argumento.

`[[ … ]]` es una construcción de Bash que evita la división de palabras y la expansión de nombres de archivo en sus operandos. Permite, además, comparar con patrones.

| Expresión | Interpretación |
| --- | --- |
| `[[ -z $texto ]]` | Cadena vacía. |
| `[[ $a == "$b" ]]` | Igualdad literal de dos cadenas. |
| `[[ $a != "$b" ]]` | Cadenas diferentes. |
| `[[ $archivo == *.txt ]]` | Nombre que termina en `.txt`. |
| `[[ $valor =~ ^[0-9]+$ ]]` | Una o más cifras de principio a fin. |
| `[[ -f $ruta ]]` | Archivo normal. |
| `[[ -d $ruta ]]` | Directorio. |
| `[[ -r $ruta && -s $ruta ]]` | Ruta legible y de tamaño mayor que cero. |

En `[[ $archivo == "*.txt" ]]` el asterisco entre comillas pierde su significado especial. Solo coincidiría con un nombre que contuviera literalmente `*.txt`.

## Comparar números con elif

`[ "$a" -lt "$b" ]` compara enteros. Sus operadores son `-eq`, `-ne`, `-lt`, `-le`, `-gt` y `-ge`. En Bash también puedes escribir `(( a < b ))`. Dentro de `(( ))` una expresión numérica distinta de cero se considera verdadera y la orden devuelve estado 0.

Guarda este ejemplo en `nota.sh`. Solo admite enteros de 0 a 10 escritos sin ceros iniciales.

```bash
#!/bin/bash
nota=${1:-}

if [[ ! $nota =~ ^([0-9]|10)$ ]]; then
    printf 'Indica un entero del 0 al 10.\n' >&2
    exit 2
elif (( nota >= 9 )); then
    printf 'Sobresaliente\n'
elif (( nota >= 5 )); then
    printf 'Aprobado\n'
else
    printf 'Suspenso\n'
fi
```

`!` invierte la condición. La primera rama rechaza entradas incorrectas antes del cálculo. Las siguientes se prueban en orden y solo se ejecuta la primera que se cumple. Si comprobáramos primero `nota >= 5`, el 9 también entraría en esa rama.

## Elegir entre varios patrones con case

```bash
archivo="viaje.jpg"
case "$archivo" in
    *.jpg|*.png) printf 'Imagen\n' ;;
    *.txt|*.md)  printf 'Texto\n' ;;
    *)           printf 'Otro formato\n' ;;
esac
```

Cada rama comienza con uno o varios patrones separados por `|`. `;;` termina la rama y `*` sirve de alternativa general. Aquí se usan patrones del shell, no expresiones regulares.

## Combinar condiciones

`&&` exige que la primera prueba tenga éxito para ejecutar la segunda. `||` ejecuta la segunda si falla la primera. Úsalos para comprobaciones breves. En `A && B || C` también se ejecutaría `C` si `A` tuvo éxito pero falló `B`. Para expresar dos ramas excluyentes, utiliza `if … else`.

## Para practicar

Ejecuta `bash nota.sh` con 4, 5, 9, 10, 11 y una palabra. Los dos últimos casos deben producir un diagnóstico. Comprueba el estado con `echo "$?"` inmediatamente después de cada prueba.

---

[← Parámetros y argumentos en scripts](bash-parametros.md) · [Bucles y estructuras repetitivas →](bash-bucles.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Estructuras condicionales](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html), [Expresiones condicionales](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html), [Estados de salida](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
