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
int[] numeros = {1, 2, 3, 4, 5};

for(int numero : numeros) {
    System.out.println(numero);
}
```
En este caso, el bucle "for each" recorre cada elemento del array "numeros" y lo imprime en la consola.

## Autoboxing y Unboxing
Autoboxing es la conversión automática que realiza el compilador de un tipo primitivo a su correspondiente objeto envoltorio (wrapper). Unboxing es el proceso inverso, es decir, convertir un objeto envoltorio a su tipo primitivo.

```java
public class EjemploBoxing {
    public static void main(String[] args) {
        // Autoboxing: convertir tipo primitivo a objeto envoltorio
        int primitivo = 10;
        Integer objeto = primitivo;  // Equivalente a Integer.valueOf(primitivo)

        // Unboxing: convertir objeto envoltorio a tipo primitivo
        Integer otroObjeto = new Integer(20);
        int otroPrimitivo = otroObjeto;  // Equivalente a otroObjeto.intValue()

        // Uso en colecciones
        List<Integer> lista = new ArrayList<>();
        lista.add(primitivo);  // Autoboxing
        int valor = lista.get(0);  // Unboxing

        System.out.println("Primitivo: " + primitivo);
        System.out.println("Objeto: " + objeto);
        System.out.println("Otro Primitivo: " + otroPrimitivo);
        System.out.println("Valor de la lista: " + valor);
    }
}
```
##  Modificadores de Acceso
Los modificadores de acceso en Java controlan la visibilidad y el alcance de clases, métodos y variables. Hay cuatro niveles de acceso:

**1. public:** El miembro es accesible desde cualquier otra clase.

**2. protected:** El miembro es accesible dentro de su propio paquete y por las subclases (incluso si están en diferentes paquetes).

**3. default (sin modificador):** El miembro es accesible solo dentro de su propio paquete. Este modificador no se declara explícitamente.

**4. private:** El miembro es accesible solo dentro de su propia clase.

Ejemplo:
```java
public class EjemploModificadores {
    public int publico;        // Accesible desde cualquier clase
    protected int protegido;   // Accesible dentro del mismo paquete y subclases
    int porDefecto;            // Accesible solo dentro del mismo paquete
    private int privado;       // Accesible solo dentro de esta clase

    public void metodoPublico() {
        // Código del método público
    }

    protected void metodoProtegido() {
        // Código del método protegido
    }

    void metodoPorDefecto() {
        // Código del método por defecto
    }

    private void metodoPrivado() {
        // Código del método privado
    }
}
```
En este ejemplo, los campos y métodos tienen diferentes niveles de acceso, lo que controla quién puede acceder a ellos.

![Snapshot_76](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/a66a8eb0-fe8a-4ff4-82b8-7b39c363d80a)

## Ejemplo completo de uso de modificadores de acceso
```java
// Clase pública accesible desde cualquier lugar
public class EjemploModificadores {
    public int publico;        // Campo accesible desde cualquier clase
    protected int protegido;   // Campo accesible dentro del mismo paquete y subclases
    int porDefecto;            // Campo accesible solo dentro del mismo paquete
    private int privado;       // Campo accesible solo dentro de esta clase

    // Constructor público accesible desde cualquier lugar
    public EjemploModificadores() {
        this.publico = 1;
        this.protegido = 2;
        this.porDefecto = 3;
        this.privado = 4;
    }

    // Método público accesible desde cualquier lugar
    public void metodoPublico() {
        System.out.println("Método público");
    }

    // Método protegido accesible dentro del mismo paquete y subclases
    protected void metodoProtegido() {
        System.out.println("Método protegido");
    }

    // Método por defecto accesible solo dentro del mismo paquete
    void metodoPorDefecto() {
        System.out.println("Método por defecto");
    }

    // Método privado accesible solo dentro de esta clase
    private void metodoPrivado() {
        System.out.println("Método privado");
    }

    public void mostrarAccesos() {
        System.out.println("Acceso desde la misma clase:");
        System.out.println("publico: " + publico);
        System.out.println("protegido: " + protegido);
        System.out.println("porDefecto: " + porDefecto);
        System.out.println("privado: " + privado);
    }
}

// Clase en el mismo paquete que EjemploModificadores
class OtraClaseMismoPaquete {
    public void mostrarAccesos() {
        EjemploModificadores ejemplo = new EjemploModificadores();
        System.out.println("Acceso desde otra clase en el mismo paquete:");
        System.out.println("publico: " + ejemplo.publico);
        System.out.println("protegido: " + ejemplo.protegido);
        System.out.println("porDefecto: " + ejemplo.porDefecto);
        // System.out.println("privado: " + ejemplo.privado); // No se puede acceder
        ejemplo.metodoPublico();
        ejemplo.metodoProtegido();
        ejemplo.metodoPorDefecto();
        // ejemplo.metodoPrivado(); // No se puede acceder
    }
}

// Clase en un paquete diferente que extiende EjemploModificadores
package otro.paquete;

import EjemploModificadores;

public class SubClase extends EjemploModificadores {
    public void mostrarAccesos() {
        System.out.println("Acceso desde una subclase en un paquete diferente:");
        System.out.println("publico: " + publico);
        System.out.println("protegido: " + protegido);
        // System.out.println("porDefecto: " + porDefecto); // No se puede acceder
        // System.out.println("privado: " + privado); // No se puede acceder
        metodoPublico();
        metodoProtegido();
        // metodoPorDefecto(); // No se puede acceder
        // metodoPrivado(); // No se puede acceder
    }
}

// Clase en un paquete diferente sin relación de herencia
package otro.paquete;

import EjemploModificadores;

public class OtraClaseOtroPaquete {
    public void mostrarAccesos() {
        EjemploModificadores ejemplo = new EjemploModificadores();
        System.out.println("Acceso desde otra clase en un paquete diferente:");
        System.out.println("publico: " + ejemplo.publico);
        // System.out.println("protegido: " + ejemplo.protegido); // No se puede acceder
        // System.out.println("porDefecto: " + ejemplo.porDefecto); // No se puede acceder
        // System.out.println("privado: " + ejemplo.privado); // No se puede acceder
        ejemplo.metodoPublico();
        // ejemplo.metodoProtegido(); // No se puede acceder
        // ejemplo.metodoPorDefecto(); // No se puede acceder
        // ejemplo.metodoPrivado(); // No se puede acceder
    }
}
```
### Explicación
1. Clase EjemploModificadores:
* Tiene campos y métodos con diferentes modificadores de acceso.
* El método mostrarAccesos muestra cómo se pueden acceder los miembros dentro de la misma clase.
2. Clase OtraClaseMismoPaquete:
* Muestra cómo se pueden acceder los miembros de EjemploModificadores desde otra clase en el mismo paquete.
3. Clase SubClase:
* Está en un paquete diferente y extiende EjemploModificadores.
* Muestra cómo se pueden acceder los miembros heredados en una subclase en un paquete diferente.
4. Clase OtraClaseOtroPaquete:
* Está en un paquete diferente y no tiene relación de herencia con EjemploModificadores.
* Muestra cómo se pueden acceder los miembros desde una clase en un paquete diferente sin relación de herencia.

### Resumen
   * public: Accesible desde cualquier lugar.
   * protected: Accesible dentro del mismo paquete y subclases.
   * default (sin modificador): Accesible solo dentro del mismo paquete.
   * private: Accesible solo dentro de la misma clase.
Estos modificadores de acceso te permiten controlar el nivel de encapsulamiento y visibilidad de los miembros de tus clases, lo que es crucial para diseñar aplicaciones robustas y seguras.

































