# Sustitución de comandos

Al ejecutar `date +%Y` ves el año en pantalla. ¿Cómo podrías usarlo en el nombre de un archivo? La **sustitución de comandos** permite utilizar la salida estándar de una orden como parte de otra.

## Capturar un resultado

```bash
anio=$(date +%Y)
archivo="lecturas-${anio}.txt"
printf 'El archivo se llamará %s\n' "$archivo"
```

Bash ejecuta la orden entre paréntesis en un entorno de subshell, recoge lo que envía a la salida estándar y elimina los saltos de línea finales. Después asigna el resultado a `anio`. En este ejemplo solo hemos construido un nombre, todavía no hemos creado el archivo.

También puedes usar el resultado directamente.

```bash
printf 'Hoy es %s\n' "$(date +%d/%m/%Y)"
```

En scripts antiguos puedes encontrar la forma `` `date +%Y` ``. Se recomienda `$(…)` por su legibilidad y porque resulta más sencillo anidar órdenes.

## Combinar varias herramientas

```bash
printf '%s\n' azul rojo azul verde > tonos.txt
distintos=$(sort -u tonos.txt | wc -l)
printf 'Hay %s tonos diferentes.\n' "$distintos"
```

Dentro de `$(…)`, `sort -u` produce tres líneas y `wc -l` las cuenta. Solo la salida del último programa de la tubería llega a la variable.

## ¿Qué ocurre si hay varias líneas?

```bash
texto=$(printf 'uno\ndos\n\n')
printf 'Inicio[%s]Fin\n' "$texto"
```

```text
Inicio[uno
dos]Fin
```

El salto de línea entre las dos palabras permanece. Los dos saltos finales desaparecen. Esto importa cuando quieres reproducir exactamente un archivo. En ese caso suele ser preferible usar una redirección o una tubería.

```bash
printf '<%s>\n' "$(printf 'Ana Sol\nLuis Gil\n')"
printf '<%s>\n' $(printf 'Ana Sol\nLuis Gil\n')
```

La primera llamada recibe un argumento de datos con un salto interior. La segunda es un ejemplo deliberado de *word splitting*. Con los separadores habituales se generan cuatro argumentos y el formato se repite cuatro veces. También podrían expandirse patrones de archivos.

## Anidar o dividir en pasos

```bash
printf 'Carpeta: %s\n' "$(basename "$(pwd)")"
```

Primero se obtiene la ruta actual y después `basename` conserva el último componente. Cuando hay varios niveles, utilizar nombres intermedios facilita comprobar los resultados.

```bash
ruta=$(pwd)
carpeta=$(basename "$ruta")
printf 'Carpeta: %s\n' "$carpeta"
```

## Salida estándar y código de salida

```bash
dato=$(grep -q '^azul$' tonos.txt)
estado=$?
printf 'Texto: <%s>. Estado: %s\n' "$dato" "$estado"
```

El resultado es `Texto: <>. Estado: 0`. La opción `-q` suprime el texto y la coincidencia produce un estado de éxito. En una asignación simple que contiene una sola sustitución, el estado de la asignación corresponde al del comando sustituido. Los diagnósticos de error siguen saliendo por `stderr`.

| Expresión | Qué obtiene |
| --- | --- |
| `$valor` | El contenido de una variable. |
| `$(orden)` | La salida estándar de una orden, sin saltos finales. |
| `$((expresion))` | El resultado de una operación aritmética entera. |
| `$?` | El estado de la última orden o tubería. |

## Para practicar

Genera un nombre como `notas-2026-03-15.txt` con la fecha del día. Prueba primero `date +%F` y después guarda su salida en una variable. Muestra el nombre con `printf` sin crear el archivo.

---

[← Variables y expansiones](bash-variables.md) · [Parámetros y argumentos en scripts →](bash-parametros.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Sustitución de comandos](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html), [División de palabras](https://www.gnu.org/software/bash/manual/html_node/Word-Splitting.html), [Estados de salida](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
