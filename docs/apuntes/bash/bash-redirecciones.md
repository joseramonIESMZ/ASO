# Redirecciones y tuberías

Una orden puede leer datos de un sitio, enviar el resultado a otro y comunicar los errores por un canal distinto. Bash permite conectar esos canales antes de ejecutar el programa.

## Los tres canales habituales

| Descriptor | Nombre | Uso habitual | Destino u origen inicial en una terminal |
| --- | --- | --- | --- |
| 0 | `stdin` | Datos de entrada | Teclado |
| 1 | `stdout` | Resultados | Pantalla |
| 2 | `stderr` | Diagnósticos | Pantalla |

Aunque los dos últimos aparezcan en la misma pantalla, son canales independientes. Vamos a separarlos con un ejemplo que funciona en una carpeta de prácticas vacía.

## Crear, añadir y leer

```bash
printf '%s\n' azul verde azul > colores.txt
printf '%s\n' rojo >> colores.txt
cat colores.txt
wc -l < colores.txt
```

`>` crea el archivo o vacía su contenido previo. `>>` añade al final. Con `<`, el shell abre el fichero como entrada de `wc`. El programa recibe cuatro líneas y muestra el número 4. Compara el resultado con `wc -l colores.txt`, que también muestra el nombre del archivo.

!!! warning "El orden importa"
    En `sort colores.txt > colores.txt` Bash vaciaría el archivo antes de que `sort` pudiera leerlo. Para practicar, escribe el resultado en otro archivo, por ejemplo `sort colores.txt > ordenados.txt`.

## Separar resultados y errores

La siguiente prueba incluye deliberadamente el nombre de un archivo inexistente.

```bash
cat colores.txt ausente.txt > resultado.txt 2> errores.txt
cat resultado.txt
cat errores.txt
```

El primer archivo contiene los colores. El segundo contiene el mensaje de `cat` sobre `ausente.txt`. El número 2 va pegado a `>` porque identifica el descriptor que queremos redirigir.

```bash
cat colores.txt ausente.txt > todo.txt 2>&1
```

Bash procesa las redirecciones de izquierda a derecha. Primero conecta la salida estándar a `todo.txt`. Después hace que el descriptor 2 apunte al mismo destino que el 1. Si escribieras `2>&1 > todo.txt`, el error seguiría apareciendo en la terminal, porque esa era la salida estándar cuando se hizo la copia.

`/dev/null` descarta todo lo que recibe. Por ejemplo, `cat colores.txt > /dev/null` descarta el contenido y deja visibles los posibles errores. Evita ocultar diagnósticos mientras investigas un problema.

## Construir una tubería paso a paso

```bash
sort colores.txt
sort colores.txt | uniq -c
sort colores.txt | uniq -c | sort -nr
```

Ejecuta cada línea por separado. La primera agrupa valores iguales. La segunda cuenta los grupos. La tercera ordena el recuento en sentido descendente. El primer resultado será `2 azul`, con posibles espacios de alineación.

El operador `|` conecta la salida estándar de la izquierda con la entrada estándar de la derecha. Los programas pueden trabajar simultáneamente. Los errores siguen su propio canal.

!!! note "Si vienes de PowerShell"
    Entre cmdlets de PowerShell suelen circular objetos con propiedades. Aquí circulan bytes que estas herramientas interpretan como líneas de texto. Si cambia el separador entre campos, habrá que adaptar el comando que los lee.

## Guardar una copia mientras pasan los datos

```bash
sort colores.txt | uniq -c | tee resumen.txt | wc -l
```

`tee` escribe el recuento en `resumen.txt` y envía otra copia al siguiente programa. La pantalla muestra 3 porque hay tres colores distintos. `tee -a` permite añadir al archivo.

## Encadenar órdenes

| Operador | Cuándo se ejecuta la segunda orden |
| --- | --- |
| `;` | Al terminar la primera, cualquiera que sea su resultado. |
| `&&` | Si la primera termina con éxito. |
| `||` | Si la primera devuelve un estado distinto de cero. |

```bash
grep -q '^azul$' colores.txt && printf 'Hay azul\n'
```

`grep -q` busca en silencio. El mensaje depende del estado de la búsqueda. Más adelante distinguiremos una búsqueda sin coincidencias de un error de lectura.

## Para practicar

Cambia el último ejemplo con `tee` para guardar los colores únicos sin los recuentos. El archivo debería contener tres líneas y la pantalla seguir mostrando 3. Basta con retirar `-c` de `uniq`.

---

[← Comandos básicos y procesamiento de texto](bash-comandos.md) · [Introducción a los scripts en Bash →](bash-scripts.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Redirecciones](https://www.gnu.org/software/bash/manual/html_node/Redirections.html), [Tuberías](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html).
    * **Recursos complementarios:** [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
