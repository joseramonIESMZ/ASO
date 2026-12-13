# Introducción al shell de Linux

Cuando escribes `pwd` y pulsas Intro, aparece la ruta del directorio en el que estás trabajando. ¿Quién ha leído lo que has escrito? ¿Quién ha decidido qué ejecutar? Para entenderlo, conviene separar tres elementos.

| Elemento | Función |
| --- | --- |
| Terminal | Proporciona la interfaz en la que escribes y ves la respuesta. |
| Shell o intérprete de órdenes | Interpreta lo que escribes, realiza las expansiones y ejecuta las órdenes. |
| Comando | Indica la operación que quieres realizar. Puede estar integrado en el shell o corresponder a un programa externo. |

La **consola** es el terminal que permite interactuar directamente con el sistema, por ejemplo una consola virtual de Linux. En el escritorio solemos abrir un emulador de terminal. En ambos casos podemos trabajar con Bash.

## Primer contacto con Bash

Bash (*Bourne Again Shell*) es uno de los intérpretes disponibles en Linux. Existen otros, como Dash y Zsh. La ruta `/bin/sh` puede apuntar a distintos intérpretes según el sistema. Algunas construcciones de Bash, como los arrays, no forman parte del lenguaje estándar de `sh`.

Abre una terminal en Linux con tu usuario habitual. Para iniciar una sesión de Bash y consultar su versión, escribe estas órdenes una a una.

```bash
bash
printf 'Versión de Bash: %s\n' "$BASH_VERSION"
pwd
```

`printf` muestra texto con un formato. Sustituye `%s` por el dato que viene a continuación y convierte `\n` en un salto de línea. `BASH_VERSION` es una variable que el propio Bash define.

En muchos ejemplos de documentación verás una línea similar a esta.

```text
ana@aula:~$ pwd
```

La parte `ana@aula:~$` es el **prompt**, la señal de que el intérprete espera una orden. En este ejemplo identifica al usuario, al equipo y al directorio personal (`~`). Solo debes escribir `pwd`. El aspecto del prompt es configurable.

## ¿Cómo localiza Bash un comando?

```bash
type cd
type -a printf
type -a ls
command -v bash
```

`type` explica cómo interpreta Bash un nombre. Con `-a` puede mostrar varias posibilidades. Por ejemplo, `printf` suele existir como orden interna y como ejecutable. También puedes encontrar un alias de `ls` que añade opciones de color.

Cuando necesita localizar un ejecutable sin ruta explícita, Bash busca en los directorios de `PATH`. `command -v` permite consultar qué resolvería el shell. La utilidad externa `which` suele buscar ejecutables en `PATH` y puede omitir funciones o comandos internos.

## ¿Por qué cd es una orden interna?

Prueba esta secuencia desde tu directorio personal.

```bash
cd ~
pwd
bash -c 'cd / && pwd'
pwd
```

La opción `-c` pide a otro Bash que ejecute el texto entre comillas. Ese Bash cambia a la raíz y, si el cambio tiene éxito, muestra `/`. Al terminar, el último `pwd` sigue mostrando tu directorio personal. Un proceso hijo puede cambiar su propio directorio de trabajo. Para cambiar el de la sesión actual, esta tiene que ejecutar `cd` por sí misma.

## Trabajo interactivo y ejecución de scripts

En modo interactivo, Bash muestra el prompt y espera tus instrucciones. En un script lee órdenes de un archivo. También puede ejecutar una cadena con `bash -c`, como acabas de comprobar.

En la terminal puedes recuperar órdenes con ↑ y ↓, buscar en el historial con Ctrl+R y completar nombres con el tabulador. `history 5` muestra las últimas cinco entradas del historial.

| Necesitas consultar… | Prueba |
| --- | --- |
| Una orden interna | `help cd` |
| Las opciones de un programa GNU | `ls --help` |
| El manual de una herramienta | `man ls` |
| La documentación ampliada, si está instalada | `info coreutils` |

En `man` puedes buscar con `/` seguido de una palabra y salir con `q`.

## Para practicar

Ejecuta `type -a pwd` y comprueba si hay más de una implementación. Después prueba `bash -c 'pwd'`. El nuevo intérprete comienza en el directorio desde el que lo has lanzado. Usa `exit` una vez para cerrar el Bash que abriste al principio.

---

[Comandos básicos y procesamiento de texto →](bash-comandos.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Fundamentos del shell](https://www.gnu.org/software/bash/manual/html_node/Basic-Shell-Features.html), [Órdenes internas de Bash](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html), [Invocación de Bash](https://www.gnu.org/software/bash/manual/html_node/Invoking-Bash.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
