# Comandos básicos y procesamiento de texto

Vamos a trabajar con un pequeño catálogo de libros. Cada línea representa un ejemplar y contiene tres campos separados por `;`. El objetivo es aprender a seleccionar líneas, extraer campos y ordenar resultados.

## Anatomía de un comando

```bash
ls -l -a .
```

`ls` es el nombre del comando. Las opciones `-l` y `-a` solicitan el formato largo y la inclusión de archivos ocultos. El argumento `.` indica el directorio actual. Con `ls -la .` obtienes el mismo resultado. Cada programa define qué opciones admite.

## Preparación de los ejemplos

En una terminal Bash, crea una carpeta de prácticas nueva dentro de tu directorio personal. Si ya existe, elige otro nombre para evitar sobrescribir archivos. Utiliza esta carpeta para los ejemplos del resto de páginas.

```bash
mkdir ~/taller-bash
cd ~/taller-bash
pwd
```

Comprueba la ruta antes de continuar. Crea el archivo con esta orden. La barra inversa al final de una línea permite continuar la misma orden en la siguiente. El símbolo `>` guarda la salida en el archivo, como veremos en la página siguiente.

```bash
printf '%s\n' 'Duna;novela;1965' 'Solaris;novela;1961' \
    'Ficciones;relato;1944' 'Rayuela;novela;1963' > libros.txt
```

`printf` reutiliza el formato `%s\n` para cada argumento. Así obtenemos una línea por libro.

## Navegar, copiar y localizar archivos

```bash
mkdir copias
cp libros.txt copias/catalogo.txt
mv copias/catalogo.txt copias/original.txt
ls -l copias
find . -type f -name '*.txt'
```

`cp` crea una copia y `mv` cambia su nombre o ubicación. `find` inicia el recorrido en `.` y selecciona archivos normales (`-type f`) cuyo nombre termina en `.txt`. Para subir al directorio padre se utiliza `cd ..`. Aquí seguiremos trabajando en `taller-bash`.

## Ver el contenido

```bash
cat libros.txt
head -n 2 libros.txt
tail -n 1 libros.txt
wc -l libros.txt
```

`cat` muestra el archivo entero. `head` toma las dos primeras líneas y `tail` la última. `wc -l` cuenta saltos de línea, cuatro en este fichero. Para recorrer un archivo extenso por páginas utiliza `less libros.txt` y pulsa `q` para salir.

## Seleccionar líneas y columnas

```bash
grep -i 'solaris' libros.txt
grep -E '^R.*;novela;' libros.txt
cut -d ';' -f 1 libros.txt
sort -t ';' -k 3,3n libros.txt
```

- `grep -i` ignora diferencias entre mayúsculas y minúsculas.
- Con `grep -E` usamos una expresión regular extendida. `^R` exige una R al principio y `.*` admite cero o más caracteres. Solo pasa la línea de Rayuela.
- `cut` usa `;` como delimitador y extrae el primer campo.
- `sort` usa el mismo separador y ordena numéricamente por el tercer campo. Ficciones aparece primero. El archivo original conserva su orden.

## Comodines y expresiones regulares

```bash
printf '%s\n' *.txt
printf '%s\n' 'libros.txt' 'librosXtxt' | grep -E '\.txt$'
```

En la primera orden, Bash expande `*.txt` a los nombres visibles que coinciden en el directorio actual. Este mecanismo se llama *globbing*. `?` representa un carácter y `[abc]` uno de los caracteres indicados. Si no hay coincidencias, Bash normalmente conserva el patrón literal.

En la segunda orden, `grep` recibe dos líneas mediante la tubería. La expresión `\.txt$` exige un punto literal seguido de `txt` al final. Las comillas simples protegen el patrón para que lo interprete `grep`. Por el mismo motivo escribimos `find … -name '*.txt'` entre comillas.

## Transformar texto

```bash
sed 's/;/: /g' libros.txt
awk -F ';' '$3 < 1962 {print $1}' libros.txt
cut -d ';' -f 2 libros.txt | sort | uniq -c
printf 'bash\n' | tr '[:lower:]' '[:upper:]'
```

`sed` sustituye todas las apariciones de `;` en cada línea de salida. `awk` divide cada registro en campos y muestra el título si el año es anterior a 1962. Dentro de las comillas simples, `$3` y `$1` pertenecen a `awk`.

`uniq -c` cuenta repeticiones **consecutivas**. Ordenar antes agrupa las tres novelas. `tr` transforma caracteres, en este caso de minúsculas a mayúsculas.

## Para practicar

Muestra únicamente los años, ordenados de menor a mayor. Comprueba que obtienes 1944, 1961, 1963 y 1965. Puedes combinar `cut` con `sort -n` mediante `|`.

---

[← Introducción al shell de Linux](bash-fundamentos.md) · [Redirecciones y tuberías →](bash-redirecciones.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Expansión de nombres de archivo](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html).
    * **Recursos complementarios:** [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html), [GNU Grep](https://www.gnu.org/software/grep/manual/grep.html), [GNU sed](https://www.gnu.org/software/sed/manual/sed.html), [GNU Awk](https://www.gnu.org/software/gawk/manual/gawk.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
