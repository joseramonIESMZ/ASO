# Introducción a los scripts en Bash

Imagina que cada vez que recibes una lista de palabras tienes que ordenarla, eliminar las repeticiones y contar cuántas palabras diferentes contiene. Puedes recuperar las órdenes del historial, pero resulta más cómodo conservar la secuencia en un archivo y darle un nombre.

Un **script** es un archivo de texto que contiene instrucciones para un intérprete. La extensión `.sh` ayuda a reconocerlo. En Linux es posible ejecutarlo sin esa extensión.

## Del terminal al archivo

Desde la carpeta de prácticas, prepara unos datos.

```bash
printf '%s\n' pera manzana pera kiwi > frutas.txt
sort -u frutas.txt
```

`sort -u` ordena las líneas y deja una sola copia de cada valor. Vamos a reutilizar esa operación.

Abre `nano lista.sh` o utiliza tu editor habitual. Copia únicamente el bloque siguiente. Si usas Nano, guarda con Ctrl+O, confirma con Intro y sal con Ctrl+X.

```bash
#!/bin/bash

# Preparar una lista sin repeticiones
sort -u frutas.txt > unicas.txt

printf 'Frutas diferentes:\n'
cat unicas.txt
printf 'Total: '
wc -l < unicas.txt
```

La primera línea se denomina *shebang*. Cuando ejecutas directamente el archivo, indica al sistema qué intérprete debe utilizar. Debe comenzar en el primer carácter del archivo. En el resto del script, `#` al inicio de una palabra fuera de comillas permite añadir comentarios.

## Ejecutar el script

```bash
bash lista.sh
```

La salida esperada es la siguiente.

```text
Frutas diferentes:
kiwi
manzana
pera
Total: 3
```

Ahora dale permiso de ejecución a tu usuario y lánzalo directamente.

```bash
chmod u+x lista.sh
./lista.sh
```

`./` indica que el archivo se encuentra en el directorio actual. Si escribes únicamente `lista.sh`, el intérprete lo buscará como comando y es posible que ese directorio no figure en `PATH`.

| Forma | Qué ocurre |
| --- | --- |
| `bash lista.sh` | Bash lee el archivo. Basta con poder leerlo y acceder a su ruta. |
| `./lista.sh` | El sistema utiliza el *shebang*. Se necesita permiso de ejecución. |
| `source lista.sh` o `. lista.sh` | La sesión actual interpreta las órdenes. Sus cambios pueden permanecer en ella. |

!!! warning "Directorio de trabajo"
    `frutas.txt` se busca en el directorio desde el que ejecutas el script. Si cambias de carpeta y lanzas el script mediante su ruta absoluta, puede no encontrar los datos. En el tema de parámetros aprenderás a pasarle una ruta.

## Procesos y subshells

Los paréntesis agrupan órdenes en un entorno de Bash separado, denominado *subshell*. Observa la primera y la última ruta.

```bash
pwd
( cd / && pwd )
pwd
```

El cambio a `/` solo dura dentro de los paréntesis. Algo parecido ocurre cuando arrancas otro Bash con `bash lista.sh`. En cambio, un `cd` dentro de un archivo cargado con `source` puede cambiar el directorio de tu sesión.

## Cómo saber si una orden ha funcionado

Cada orden devuelve un **código de salida**. El valor cero expresa éxito. Los demás valores dependen del programa. Bash guarda el último estado en `$?`.

```bash
true
printf 'Estado de true: %s\n' "$?"
false
printf 'Estado de false: %s\n' "$?"
```

Obtendrás 0 y 1. Consulta `$?` inmediatamente, porque la siguiente orden volverá a modificarlo.

Por defecto, el script termina con el estado de la última orden ejecutada. Una orden posterior puede ocultar un fallo anterior. Sustituye la línea de `sort` en `lista.sh` por esta versión.

```bash
sort -u frutas.txt > unicas.txt || exit 1
```

Si falla la orden, `exit 1` finaliza el script antes de mostrar un informe incorrecto. Prueba esta línea dentro del archivo. Ejecutar `exit` directamente en la terminal cerraría la sesión.

## Para practicar

Añade otra línea con `printf 'kiwi\n' >> frutas.txt` y vuelve a lanzar el script. El total seguirá siendo 3. Añade después una fruta nueva y comprueba que cambia a 4.

---

[← Redirecciones y tuberías](bash-redirecciones.md) · [Variables y expansiones →](bash-variables.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Scripts de shell](https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html), [Invocación de Bash](https://www.gnu.org/software/bash/manual/html_node/Invoking-Bash.html), [Estados de salida](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
