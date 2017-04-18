# Scanner en Java

La clase Scanner está disponible a partir de Java 5 y facilita la lectura de datos en los programas Java.
La clase Scanner esta diseñado para leer los bytes y convertirlo en valores primitivos (int, double, bool, etc) o en valores String.

## Funcionamiento:

De forma resumida podemos decir que cuando se introducen caracteres por teclado, el objeto Scanner toma toda la cadena introducida y la divide en elementos llamados tokens.

El carácter predeterminado que sirve de separador de tokens es el espacio en blanco.

## Cómo se usa.

1. Escribir el Import La clase Scanner se encuentra en el paquete java.util por lo tanto se debe incluir al inicio del programa la instrucción: import java.util.Scanner;.

2. Crear un objeto Scanner Tenemos que crear un objeto asociado al dispositivo de entrada. Si el dispositivo de entrada en este caso es el teclado, escribiremos: Scanner sc = new Scanner(System.in) Una vez hecho esto ya podremos leer datos por teclado

## Ejemplos de Lectura

### nextXxx()
Devuelve el token como un tipo básico. Xxx es el tipo.

### next()
Devuelve el siguiente token como un string.

### nextLine()
Devuelve la linea entera como un string.

### hasNext()
Devueleve un boolean, indica si existe o no un siguiente token para leer.

### hasNextXxx()
Devueleve un boolean, indica si existe o no un siguiente token del tipo especificado en Xxx.

### useDelimiter(String)
Establece un nuevo delimiador de token.
