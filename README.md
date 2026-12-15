# kata2

Kata 2 de Ingeniería de Software 2 (ULPGC): entrada, salida y carga de datos.

## Objetivo

Practicar cómo un programa recibe datos mediante streams. La kata lee un fichero TSV de empleados desde una URL con `InputStream`, convierte cada fila en un objeto del dominio e imprime el resultado por consola. Antes de llegar ahí se practican la codificación de textos (UTF-8 e ISO-8859-1), la lectura de ficheros con `FileInputStream` y `FileReader`, y la escritura de un fichero con `FileOutputStream`.

## Cómo compilar y ejecutar

Requisitos:

- JDK 26 o superior (desarrollada con JDK 27). El `main` usa la forma `static void main()` de las versiones recientes de Java.
- Maven.
- Conexión a Internet, porque el dataset se descarga de una URL.

Desde la raíz del proyecto:

```bash
mvn compile
java -cp target/classes software.ulpgc.katas.Main
```

Sin Maven:

```bash
javac -d out $(find src -name '*.java')
java -cp out software.ulpgc.katas.Main
```

En Windows con PowerShell, la compilación sin Maven es:

```powershell
javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
```

Se ejecuta siempre desde la raíz, porque `document.txt`, `document-legacy.txt` y `employees.tsv` se buscan allí.

## Dependencias

No usa librerías externas. Solo la biblioteca estándar de Java.

## Estructura

```text
pom.xml
document.txt            texto de ejemplo en UTF-8
document-legacy.txt     texto de ejemplo en ISO-8859-1
employees.tsv           dataset descargado de la URL
src/main/java/software/ulpgc/katas
├── Main.java
├── io
│   ├── EmployeeReader.java
│   └── UrlEmployeeReader.java
└── model
    ├── Employee.java
    └── Gender.java
```

- `Employee`: registro con el nombre y el género de cada fila.
- `Gender`: enumeración con los valores `Male` y `Female`.
- `EmployeeReader`: interfaz con el método `load()`, que devuelve una lista de empleados.
- `UrlEmployeeReader`: implementación que abre el `InputStream` de una URL, lee las líneas, salta la cabecera, separa los campos por tabulador y crea cada `Employee`.
- `Main`: crea la URL, pide la lista al lector e imprime cada empleado.

## Ejemplo de salida

```text
Employee[name=Jitesh, gender=Male]
Employee[name=Sanjit, gender=Male]
Employee[name=John, gender=Male]
Employee[name=Sandra, gender=Female]
...
```

## Vídeo explicativo

[ENLACE AL VÍDEO]

## Cómo se repitió la kata

La kata se hizo tres veces, cada una en su rama: `repeticion-1`, `repeticion-2` y `repeticion-3`. Todas parten del mismo commit inicial de `main` y repiten los mismos 5 commits:

1. Codificación de textos.
2. Lectura de un fichero con `FileInputStream`.
3. Lectura del fichero con `FileReader`.
4. Lectura de la URL y escritura en un fichero.
5. Modelo, `EmployeeReader`, `UrlEmployeeReader` y `Main` final.

No se introdujo ninguna variación: es el mismo ejercicio rehecho con más soltura. La rama `main` contiene el resultado final.

## Verificación

Verificación manual, ejecutando el programa en cada commit:

- Las lecturas de `document-legacy.txt` con ISO-8859-1 muestran `¡Viva España!` sin caracteres erróneos.
- El programa descarga la URL y crea `employees.tsv`.
- El `Main` final imprime un `Employee` por cada fila del dataset, y los primeros coinciden con las primeras filas de `employees.tsv`.

## Alcance

El código cubre un origen de entrada (URL) y un destino de salida (consola). Si falla la lectura, `UrlEmployeeReader` relanza la `IOException` como `RuntimeException`. No hay mensajes específicos para ficheros inexistentes, filas mal formadas ni ficheros vacíos, y no hay pruebas automatizadas.