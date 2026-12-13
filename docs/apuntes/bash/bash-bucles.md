# Bucles y estructuras repetitivas

Un bucle permite ejecutar el mismo bloque de instrucciones con datos distintos o mientras se cumpla una condición. La elección depende de cómo se reciben los datos.

## for para recorrer una colección

```bash
frutas=(pera "manzana verde" kiwi)
for fruta in "${frutas[@]}"; do
    printf 'Fruta: %s\n' "$fruta"
done
```

En cada vuelta, `fruta` toma uno de los valores del array. Se imprimen tres líneas. Dentro de un script puedes sustituir `"${frutas[@]}"` por `"$@"` para recorrer los argumentos.

La misma estructura sirve para recorrer archivos.

```bash
for archivo in ./*.txt; do
    [[ -f $archivo ]] || continue
    printf 'Archivo: %s\n' "$archivo"
done
```

Bash expande el patrón antes de empezar. Con la configuración habitual, si no hay coincidencias quedará el texto literal `./*.txt`. La comprobación descarta ese caso y también los directorios. Los nombres con espacios se conservan.

!!! warning "Evita recorrer la salida de ls"
    En `for f in $(ls)` la salida se vuelve a dividir en palabras. Un archivo llamado `mis notas.txt` podría convertirse en dos elementos. Para una carpeta, utiliza el patrón directamente.

## for aritmético

```bash
for (( i=1; i<=3; i++ )); do
    printf 'Vuelta %d\n' "$i"
done
```

La primera parte inicializa el contador una vez. La segunda se comprueba antes de cada vuelta. La tercera incrementa el contador al terminar el cuerpo. El resultado contiene las vueltas 1, 2 y 3.

## while y until

```bash
quedan=3
while (( quedan > 0 )); do
    printf '%d\n' "$quedan"
    quedan=$((quedan - 1))
done
printf 'Fin\n'
```

`while` repite el bloque mientras la prueba devuelve éxito. Si la condición es falsa desde el principio, el cuerpo no se ejecuta. Si olvidamos actualizar `quedan`, la prueba seguirá siendo verdadera. Ctrl+C permite interrumpir el ejemplo en la terminal.

```bash
numero=1
until (( numero > 3 )); do
    printf '%d\n' "$numero"
    numero=$((numero + 1))
done
```

`until` repite el bloque hasta que la prueba tiene éxito. En este caso muestra 1, 2 y 3.

## Saltar una vuelta o terminar

```bash
for palabra in sol pausa luna fin nube; do
    [[ $palabra == pausa ]] && continue
    [[ $palabra == fin ]] && break
    printf '%s\n' "$palabra"
done
```

`continue` inicia la siguiente vuelta. `break` sale del bucle. Solo se imprimen `sol` y `luna`.

## Leer un archivo línea a línea

Crea un archivo con tres nombres y una línea vacía.

```bash
printf '%s\n' 'Ana Sol' '' 'Luis Gil' 'Mar Vidal' > nombres.txt
```

Guarda el siguiente script en `contar.sh` y ejecútalo desde esa misma carpeta.

```bash
#!/bin/bash
total=0
while IFS= read -r linea || [[ -n $linea ]]; do
    [[ -z $linea ]] && continue
    total=$((total + 1))
    printf '%d. %s\n' "$total" "$linea"
done < nombres.txt
printf 'Total: %d\n' "$total"
```

La redirección después de `done` alimenta todo el bucle. `read` consume una línea en cada vuelta. La prueba adicional permite procesar la última aunque falte el salto final. La línea vacía no aumenta el contador. El total debe ser 3.

!!! note "¿Por qué a veces se pierde el contador?"
    En `cat nombres.txt | while …`, Bash normalmente ejecuta el bucle en un subshell. Los cambios de `total` pueden desaparecer al terminar la tubería. Con `done < nombres.txt` el bucle se ejecuta en el shell actual.

## Separar campos con IFS

```bash
printf '%s\n' 'Ana Sol;Elche' 'Luis Gil;Altea' > agenda.txt
while IFS=';' read -r nombre ciudad; do
    printf '%s vive en %s.\n' "$nombre" "$ciudad"
done < agenda.txt
```

El valor de `IFS` se aplica a esa llamada de `read`. El espacio forma parte del nombre y el punto y coma separa ambos campos. Este método sirve para registros sencillos. Si un CSV admite separadores entrecomillados o saltos dentro de los campos, utiliza un lector específico de CSV.

## Para practicar

Cambia `contar.sh` para que ignore también las líneas que empiezan por `#`. Añade una línea de comentario y comprueba que el total sigue siendo 3. Puedes comparar con el patrón `\#*` dentro de `[[ ]]`.

---

[← Estructuras condicionales](bash-condicionales.md) · [Funciones en Bash →](bash-funciones.md)

---

## 📚 Referencias y Fuentes Consultadas

!!! info "Documentación Oficial y Recursos en Internet"
    * **Metodología y Fuentes:** Apuntes y ejemplos elaborados con apoyo de inteligencia artificial a partir de documentación técnica. Se ha comprobado la sintaxis de los ejemplos. Quedan pendientes las pruebas de ejecución en Linux y la revisión docente.
    * **GNU Bash Reference Manual:** [Bucles](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html), [Tuberías](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html), [Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html).
    * **Docente / Autor:** José Ramón Soria Nieto — Departamento de Informática del **IES Marcos Zaragoza**.
    * **Marco Curricular:** Módulo profesional de *Administración de Sistemas Operativos (ASO)*, 2.º Curso del Ciclo Formativo de Grado Superior en *Administración de Sistemas Informáticos en Red (2ASIR / 2ASIX)*.

!!! abstract "Soporte Institucional y Fondo Social Europeo"
    * **Órgano Regulador:** Generalitat Valenciana — Conselleria d'Educació, Cultura i Esport.
    * **Acreditación de Financiación:** Proyecto educativo y tecnológico cofinanciado por la **Unión Europea** a través del **Fondo Social Europeo (FSE)**.
    * *«El FSE invierte en tu futuro»* — Acciones destinadas a impulsar la educación digital avanzada, la modernización de entornos y laboratorios informáticos de Formación Profesional y la capacitación técnica cualificada en infraestructuras de red.
