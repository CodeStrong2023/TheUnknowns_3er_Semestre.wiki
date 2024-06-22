En esta sección veremos los temas aprendidos durante el primer semestre en la clase de Programación III

# Clase 2 Bloques y mucho más
## Argumentos variables
En Java, los argumentos variables (varargs) permiten que un método acepte un número variable de argumentos de un tipo específico. Esto es útil cuando no sabes cuántos argumentos se pasarán a un método. La sintaxis para declarar un método con argumentos variables es colocar tres puntos (...) después del tipo de argumento.
Aquí tienes un ejemplo:

```java
public class EjemploVarargs {

    // Método que usa argumentos variables
    public static void imprimirNumeros(int... numeros) {
        for (int numero : numeros) {
            System.out.println(numero);
        }
    }

    public static void main(String[] args) {
        // Llamada al método con diferentes números de argumentos
        imprimirNumeros(1, 2, 3);    // Imprime 1 2 3
        imprimirNumeros(4, 5);       // Imprime 4 5
        imprimirNumeros(6);          // Imprime 6
        imprimirNumeros();           // No imprime nada
    }
}
```
En este ejemplo:

1. El método `imprimirNumeros` acepta un número variable de argumentos de tipo `int`.
1. Dentro del método, `numeros` se trata como un array de enteros `(int[])`.
1. Puedes llamar al método `imprimirNumeros` con cualquier cantidad de enteros, incluyendo cero.
Reglas y consideraciones:
Solo un varargs por método: Un método solo puede tener un argumento varargs y debe ser el último argumento del método.

### Reglas y consideraciones:
**1. Solo un varargs por método:** Un método solo puede tener un argumento varargs y debe ser el último argumento del método.
```java
public void metodoEjemplo(int fijo, String... varargs) {
    // Código del método
}
```

**2. Compatibilidad con sobrecarga:** Los métodos con varargs pueden coexistir con otros métodos del mismo nombre pero con diferentes parámetros. La llamada al método se resuelve en tiempo de compilación en función de la firma del método.
```java
public void metodoEjemplo(int a) {
    // Código del método
}

public void metodoEjemplo(int... varargs) {
    // Código del método
}
```
**3. Tratar los varargs como un array:** Dentro del método, los argumentos varargs se tratan como un array, por lo que puedes recorrerlos usando un bucle for o acceder a elementos específicos por su índice.

### Ejemplo con diferentes tipos de datos:
```java
public class EjemploVarargs {

    // Método con múltiples tipos de datos
    public static void imprimirElementos(String mensaje, double... valores) {
        System.out.println(mensaje);
        for (double valor : valores) {
            System.out.println(valor);
        }
    }

    public static void main(String[] args) {
        imprimirElementos("Valores:", 1.1, 2.2, 3.3); // Imprime "Valores:", 1.1, 2.2, 3.3
    }
}
```

En este caso, el método `imprimirElementos` tiene un argumento fijo (String mensaje) y un argumento varargs (`double... valores`).

# Clase 3 - forEach, Autoboxing, Unboxing, Modificadores de acceso
## For Each
En Java, forEach es un método que se utiliza para iterar sobre colecciones de datos, como listas, mapas o conjuntos. Permite recorrer cada elemento de la colección de forma más simple y legible que usando un bucle tradicional. Por ejemplo, puedes usar forEach con listas para realizar operaciones en cada elemento sin necesidad de usar un bucle for.
 
```java


































