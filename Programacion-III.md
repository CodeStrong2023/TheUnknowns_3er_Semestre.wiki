En esta sección veremos los temas aprendidos durante el primer semestre en la clase de Programación III.

El IDE utilizado para el lenguaje Java es Apache NetBeans.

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

![Snapshot_77](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/65ef42e6-c63b-4a72-ad4c-97e4b667a6b4)

## Modificadores de acceso público

En Java, el modificador de acceso public se utiliza para especificar que un método, clase o variable es accesible desde cualquier otra clase en el mismo proyecto o paquete.
Cuando se declara un método, clase o variable como public, significa que no hay restricciones en su acceso y cualquier otra clase puede utilizarlo. Aquí tienes un ejemplo de cómo se utiliza el modificador public en Java:

```java
public class MiClase {
    public int miVariablePublica;
    
    public void miMetodoPublico() {
        // Código del método
    }
}

public class OtraClase {
    public static void main(String[] args) {
        MiClase objeto = new MiClase();
        objeto.miVariablePublica = 10; // Accediendo a la variable pública
        objeto.miMetodoPublico(); // Llamando al método público
    }
}
```
En este ejemplo, la clase `MiClase` tiene una variable `miVariablePublica` y un método `miMetodoPublico` declarados como `public`, lo que permite que sean accesibles desde cualquier otra clase en el proyecto.

![Snapshot_78](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/0c0eeade-1408-4ff3-9d25-2b4da3d833ba)

## Modificadores de acceso protected 

En Java, el modificador de acceso protected se utiliza para especificar que un método, variable o clase es accesible dentro del mismo paquete y por subclases (herencia), pero no desde clases fuera del paquete en el que se encuentra.
Cuando se declara un método, variable o clase como protected, significa que solo las clases dentro del mismo paquete y las subclases (independientemente del paquete en el que se encuentren) pueden acceder a él. Aquí tienes un ejemplo de cómo se utiliza el modificador protected en Java:

```java
package miPaquete;

public class ClaseProtegida {
    protected int variableProtegida;
    
    protected void metodoProtegido() {
        // Código del método protegido
    }
}

public class SubClase extends ClaseProtegida {
    public static void main(String[] args) {
        SubClase subClase = new SubClase();
        subClase.variableProtegida = 5; // Accediendo a la variable protegida desde la subclase
        subClase.metodoProtegido(); // Llamando al método protegido desde la subclase
    }
}
```
En este ejemplo, la clase `ClaseProtegida` tiene una variable `variableProtegida` y un método `metodoProtegido` declarados como `protected`, lo que permite que sean accesibles desde la subclase `SubClase` que hereda de `ClaseProtegida`.


![Snapshot_79](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/2e2cacb2-3d8c-4c56-9872-9ac5c258339a)

## Modificador de acceso por default o package

En Java, el modificador de acceso por defecto, también conocido como "default" o "package-private", se aplica cuando no se especifica ningún modificador de acceso. Este modificador restringe el acceso a elementos (clases, métodos o variables) dentro del mismo paquete, lo que significa que solo las clases en el mismo paquete pueden acceder a ellos.
Aquí tienes un ejemplo que muestra cómo se utiliza el modificador de acceso por defecto en Java:

```java
package miPaquete;

class ClaseDefault {
    int variableDefault;
    
    void metodoDefault() {
        // Código del método con acceso por defecto
    }
}

public class OtraClase {
    public static void main(String[] args) {
        ClaseDefault claseDefault = new ClaseDefault();
        claseDefault.variableDefault = 10; // Accediendo a la variable con acceso por defecto
        claseDefault.metodoDefault(); // Llamando al método con acceso por defecto
    }
}
```
En este ejemplo, la clase `ClaseDefault` no tiene un modificador de acceso especificado, lo que significa que su acceso está restringido al paquete `miPaquete`. La clase `OtraClase`, que está fuera de este paquete, no puede acceder directamente a la clase `ClaseDefault` ni a sus miembros.

![Snapshot_80](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/695cf235-d4c2-47ab-8edc-578714ccb653)

## Modificador de acceso private

En Java, el modificador de acceso private se utiliza para restringir el acceso a variables y métodos dentro de la misma clase en la que se definen. Esto significa que los miembros marcados como private solo son accesibles desde la misma clase y no pueden ser accedidos desde clases externas, ni siquiera desde subclases.
Aquí tienes un ejemplo que muestra cómo se utiliza el modificador de acceso private en Java:

```java
public class MiClase {
    private int variablePrivada;
    
    private void metodoPrivado() {
        // Código del método privado
    }
    
    public static void main(String[] args) {
        MiClase objeto = new MiClase();
        objeto.variablePrivada = 10; // Esto generará un error, ya que variablePrivada es privada
        objeto.metodoPrivado(); // Esto generará un error, ya que metodoPrivado es privado
    }
}
```
En este ejemplo, la variable `variablePrivada` y el método `metodoPrivado` están marcados como `private`, lo que significa que solo pueden ser utilizados dentro de la clase `MiClase`. Intentar acceder a ellos desde fuera de la clase resultará en un error de compilación.


# Clase 4 Sobreescritura, Polimorfismo y instanceof

## Sobreescritura (Override)

En Java, la sobreescritura (override) es un concepto de la programación orientada a objetos que permite a una subclase proporcionar una implementación específica de un método que ya está definido en su superclase. Esto significa que la subclase redefine la implementación de un método heredado de la superclase para adaptarlo a sus propias necesidades.
Para que la sobreescritura funcione correctamente, se deben cumplir ciertas reglas:
1. El método en la subclase debe tener el mismo nombre, tipo de retorno y lista de parámetros que el método en la superclase.

2. El modificador de acceso del método en la subclase no puede ser más restrictivo que el modificador de acceso del método en la superclase.

3. El método en la subclase no puede lanzar excepciones nuevas o excepciones más generales que las lanzadas por el método en la superclase.

Aquí tienes un ejemplo que ilustra la sobreescritura de un método en Java:

```java
class Animal {
    public void hacerSonido() {
        System.out.println("Sonido genérico de un animal");
    }
}

class Perro extends Animal {
    @Override
    public void hacerSonido() {
        System.out.println("Guau guau");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Animal();
        animal.hacerSonido(); // Imprime: Sonido genérico de un animal
        
        Perro perro = new Perro();
        perro.hacerSonido(); // Imprime: Guau guau
    }
}
```

En este ejemplo, la clase `Perro` hereda de la clase `Animal` y sobrescribe el método `hacerSonido()` para que un perro haga el sonido "Guau guau" en lugar del sonido genérico de un animal. Al llamar al método `hacerSonido()` en una instancia de Perro, se ejecutará la implementación específica de la subclase.

La sobreescritura es fundamental en la programación orientada a objetos para lograr el polimorfismo, donde un objeto puede comportarse de diferentes maneras según el tipo al que pertenece en tiempo de ejecución.

El polimorfismo en Java es un concepto clave de la programación orientada a objetos que permite a un objeto comportarse de múltiples formas. Esto se logra a través de la capacidad de una clase base para ser referenciada como una clase derivada. En otras palabras, el polimorfismo permite que un objeto de una clase base pueda representar a sus subclases.

Existen dos tipos de polimorfismo en Java: _polimorfismo de sobrecarga (overloading)_ y _polimorfismo de sobreescritura (overriding)_.

* **Polimorfismo de sobrecarga (Overloading):** Se refiere a la capacidad de una clase de tener múltiples métodos con el mismo nombre pero diferentes listas de parámetros. Java determina cuál método llamar en función de la cantidad y tipo de parámetros pasados.

* **Polimorfismo de sobreescritura (Overriding):** Se refiere a la capacidad de una subclase de proporcionar una implementación específica de un método que ya está definido en su superclase. Esto permite que un objeto de la subclase se comporte de manera distinta a su superclase.

Aquí tienes un ejemplo que ilustra el polimorfismo de sobreescritura en Java:

```java
class Animal {
    public void hacerSonido() {
        System.out.println("Sonido genérico de un animal");
    }
}

class Perro extends Animal {
    @Override
    public void hacerSonido() {
        System.out.println("Guau guau");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal miPerro = new Perro();
        miPerro.hacerSonido(); // Imprime: Guau guau
    }
}
```
En este ejemplo, la clase `Perro` sobrescribe el método `hacerSonido()` de la clase `Animal`. Al crear una instancia de Perro y referenciarla como un objeto de tipo `Animal`, se demuestra el polimorfismo de `sobreescritura`, ya que el método llamado será el de la subclase `Perro`.
El polimorfismo es una característica poderosa de la programación orientada a objetos que permite escribir un código más flexible, reutilizable y `mantenible`. 

## InstanceOf 

En Java, instanceof es un operador que se utiliza para verificar si un objeto es una instancia de una clase específica, una subclase de esa clase o una clase que implementa una interfaz determinada. El operador instanceof devuelve true si el objeto es una instancia de la clase especificada o de una de sus subclases, y false en caso contrario.

Aquí tienes un ejemplo que ilustra cómo se utiliza el operador instanceof en Java:

```java
class Animal {
    // Clase base Animal
}

class Perro extends Animal {
    // Subclase Perro que hereda de la clase Animal
}

public class Main {
    public static void main(String[] args) {
        Animal miAnimal = new Perro();
        
        if (miAnimal instanceof Animal) {
            System.out.println("miAnimal es una instancia de la clase Animal");
        }
        
        if (miAnimal instanceof Perro) {
            System.out.println("miAnimal es una instancia de la clase Perro");
        }
    }
}
```

En este ejemplo, creamos un objeto `miAnimal` de tipo `Perro`, que es una subclase de `Animal`. Luego, utilizamos el operador `instanceof` para verificar si `miAnimal` es una instancia de la clase `Animal` y de la clase `Perro`. En este caso, ambas comprobaciones serán verdaderas, ya que `miAnimal` es tanto una instancia de la clase `Animal` como de la clase `Perro`.

El operador instanceof es útil para realizar comprobaciones de tipo dinámicas en tiempo de ejecución y para garantizar la correcta manipulación de objetos en situaciones donde la jerarquía de clases es importante.

# Clase 5 Conversión de objetos, Downcasting, Upcasting, hashcode, equals, abstracción

En Java, la conversión de objetos se refiere a la capacidad de convertir un objeto de un tipo a otro. Hay dos tipos principales de conversiones de objetos en Java: la conversión implícita y la conversión explícita.

**1. Conversión implícita:** También conocida como "upcasting", ocurre cuando un objeto de una subclase se convierte en un objeto de su superclase de forma automática. Esto es seguro y no requiere ninguna acción adicional. La conversión implícita es segura ya que el objeto de la subclase es un tipo de su superclase.

```java
class Animal {
    // Clase base Animal
}

class Perro extends Animal {
    // Subclase Perro que hereda de la clase Animal
}

public class Main {
    public static void main(String[] args) {
        Perro miPerro = new Perro();
        Animal miAnimal = miPerro; // Conversión implícita (upcasting)
    }
}
```

**2. Conversión explícita:** También conocida como "downcasting", ocurre cuando un objeto de una superclase se convierte en un objeto de una subclase. En este caso, es necesario realizar una conversión explícita y verificar si la conversión es segura utilizando el operador instanceof.

```java
class Animal {
    // Clase base Animal
}

class Perro extends Animal {
    // Subclase Perro que hereda de la clase Animal
}

public class Main {
    public static void main(String[] args) {
        Animal miAnimal = new Perro();
        if (miAnimal instanceof Perro) {
            Perro miPerro = (Perro) miAnimal; // Conversión explícita (downcasting)
        }
    }
}
```
En el ejemplo anterior, primero verificamos si miAnimal es una instancia de la clase `Perro` utilizando `instanceof`, y luego realizamos la conversión explícita de` miAnimal` a un objeto de la clase `Perro`.
Es importante recordar que la conversión explícita puede generar una excepción `ClassCastException` si la conversión no es válida. Por lo tanto, es fundamental realizar una verificación de tipo segura utilizando `instanceof` antes de realizar la conversión explícita.

## Upcasting y Downcasting

En Java, el upcasting y downcasting son dos tipos de conversiones utilizadas para manipular objetos en una jerarquía de clases, donde una clase es una extensión de otra.

**1. Upcasting (Conversión hacia arriba):**

* El upcasting es la conversión de un objeto de una subclase a un objeto de su superclase.
* Es implícito y seguro, ya que un objeto de una subclase se puede tratar como un objeto de su superclase.
* No se requiere una conversión explícita.
* Se utiliza cuando se necesita una referencia de la superclase para acceder a métodos y propiedades comunes a todas las subclases.

Ejemplo de Upcasting:
```java
class Animal {
    // Clase base Animal
}

class Perro extends Animal {
    // Subclase Perro que hereda de la clase Animal
}

public class Main {
    public static void main(String[] args) {
        Perro miPerro = new Perro();
        Animal miAnimal = miPerro; // Upcasting implícito
    }
}
```

**2. Downcasting (Conversión hacia abajo):**
* El downcasting es la conversión de un objeto de una superclase a un objeto de una subclase.

* Es explícito y requiere una conversión manual utilizando el operador de casting (nombreDeClase).

* Puede generar una excepción ClassCastException si el objeto de la superclase no es realmente una instancia de la subclase.

* Se utiliza cuando se necesita acceder a métodos y propiedades específicos de la subclase que no están presentes en la superclase.

Ejemplo de Downcasting:

```java
class Animal {
    // Clase base Animal
}

class Perro extends Animal {
    // Subclase Perro que hereda de la clase Animal
}

public class Main {
    public static void main(String[] args) {
        Animal miAnimal = new Perro();
        if (miAnimal instanceof Perro) {
            Perro miPerro = (Perro) miAnimal; // Downcasting explícito
            // Ahora podemos acceder a métodos y propiedades específicos de la clase Perro
        }
    }
}
```
En resumen, el upcasting se refiere a convertir un objeto de una subclase a su superclase de forma implícita y segura, mientras que el downcasting implica convertir un objeto de una superclase a una subclase de forma explícita y puede generar una excepción si no se hace correctamente.

## hashcode y equals

En Java, hashCode() y equals() son dos métodos fundamentales que se utilizan para comparar objetos y trabajar con estructuras de datos basadas en hash, como HashMap, HashSet, entre otros. Aquí tienes una explicación detallada de cada uno:

**1. hashCode():**

* El método hashCode() devuelve un valor entero que representa la identidad del objeto.

* Se utiliza para indexar objetos en estructuras de datos basadas en hash para una búsqueda eficiente.

* Dos objetos iguales según el método equals() deben tener el mismo valor de hash.

* Es importante sobrescribir este método cuando se sobrescribe el método equals() para garantizar la coherencia en la comparación de objetos.

**2. equals():**

* El método equals() se utiliza para comparar la igualdad de dos objetos.

* Por defecto, el método equals() en Java compara la identidad de los objetos (si son la misma instancia en memoria).

* Es recomendable sobrescribir este método en las clases personalizadas para definir la igualdad de objetos basada en sus atributos.

* Al sobrescribir el método equals(), también se debe sobrescribir el método hashCode() para mantener la coherencia entre ambos métodos.

Aquí tienes un ejemplo que muestra cómo se implementan `hashCode()` y `equals()` en una clase en Java:
```java
import java.util.Objects;

class Persona {
    private String nombre;
    private int edad;

    // Constructor, getters, setters, etc.

    @Override
    public int hashCode() {
        return Objects.hash(nombre, edad);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }
        if (obj == null || getClass() != obj.getClass()) {
            return false;
        }
        Persona persona = (Persona) obj;
        return edad == persona.edad && Objects.equals(nombre, persona.nombre);
    }
}
```

En este ejemplo, la clase Persona sobrescribe los métodos `hashCode()` y `equals()` para garantizar una comparación adecuada de objetos de tipo `Persona` basada en sus atributos `nombre` y `edad`.

## Abstracción 

En Java, la abstracción es un concepto fundamental de la programación orientada a objetos que se refiere a la capacidad de definir clases abstractas con métodos abstractos que deben ser implementados por las subclases. La abstracción permite definir una estructura general y luego implementar detalles específicos en las subclases.

Aquí tienes una explicación detallada de la abstracción en Java:

**1. Clases Abstractas:**

* Una clase abstracta es una clase que no puede ser instanciada directamente, es decir, no se pueden crear objetos de una clase abstracta.

* Puede contener métodos abstractos (sin implementación) y métodos concretos (con implementación).

* Se define utilizando la palabra clave abstract.

**2. Métodos Abstractos:**

* Un método abstracto es un método declarado en una clase abstracta pero sin implementación.
* Debe ser implementado por las subclases que heredan de la clase abstracta.
* Se define utilizando la palabra clave abstract y no tiene llaves {} con un cuerpo de método.

**3. Uso de la Abstracción:**

* La abstracción se utiliza para definir una estructura general en una clase abstracta y permitir que las subclases proporcionen implementaciones específicas de los métodos abstractos.

* Ayuda a ocultar los detalles de implementación y centrarse en la funcionalidad general de un objeto.

Aquí tienes un ejemplo que ilustra la abstracción en Java:

```java
abstract class Figura {
    abstract void dibujar();
}

class Circulo extends Figura {
    @Override
    void dibujar() {
        System.out.println("Dibujando un círculo");
    }
}

class Cuadrado extends Figura {
    @Override
    void dibujar() {
        System.out.println("Dibujando un cuadrado");
    }
}

public class Main {
    public static void main(String[] args) {
        Figura circulo = new Circulo();
        Figura cuadrado = new Cuadrado();
        
        circulo.dibujar(); // Salida: Dibujando un círculo
        cuadrado.dibujar(); // Salida: Dibujando un cuadrado
    }
}
```

En este ejemplo, la clase `Figura` es una clase abstracta con un método abstracto `dibujar()`. Las subclases `Circulo` y `Cuadrado` heredan de la clase `Figura` y proporcionan implementaciones concretas del método `dibujar()`.

La abstracción en Java permite crear una jerarquía de clases donde las clases abstractas definen la estructura general y las subclases implementan detalles específicos. 

# Clase 6 - Una nueva herramienta de trabajo en programación: DOCKER 

**¿Qué es Docker?**

* **Contenedores:** Docker utiliza contenedores para empaquetar y ejecutar aplicaciones junto con todas sus dependencias en un entorno aislado y portátil.

* **Imágenes:** Las imágenes de Docker son plantillas de solo lectura que contienen el sistema operativo, bibliotecas, dependencias y código de una aplicación.

* **Dockerfile:** Un Dockerfile es un archivo de texto que contiene instrucciones para construir una imagen de Docker.

* **Docker Hub:** Es un repositorio de imágenes de Docker públicas y privadas que facilita el intercambio de imágenes y la colaboración entre desarrolladores.

![1_3ds-PdxGGMN-ZzJH95_lsA](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/bea0eda8-1a70-45e7-b9a8-6d0349ac24ac)

![docker-engine-1](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/1c0fff7d-d5bb-4e17-a82b-71f1c95900f2)

**¿Cómo funciona Docker?**

* **Contenedores y Capas:** Docker utiliza un enfoque de capas para construir imágenes y contenedores. Cada instrucción en un Dockerfile crea una nueva capa en la imagen, lo que permite la reutilización y la eficiencia en el almacenamiento.
* **Docker Engine:** Es la parte central de Docker que gestiona la creación, ejecución y administración de contenedores. Incluye el Docker daemon, la API de Docker y la interfaz de línea de comandos de Docker (CLI).
* **Docker Compose:** Es una herramienta que se utiliza para definir y ejecutar aplicaciones Docker multi-contenedor. Permite definir la configuración de la aplicación en un archivo YAML.
* **Docker Swarm y Kubernetes:** Son herramientas de orquestación de contenedores que permiten administrar y escalar contenedores en clústeres de servidores.

**Beneficios de Docker:**

* **Portabilidad:** Las aplicaciones empaquetadas en contenedores son portátiles y se pueden ejecutar en cualquier entorno compatible con Docker.

* **Eficiencia:** Los contenedores comparten recursos del sistema operativo subyacente, lo que los hace más eficientes en términos de uso de recursos.

* **Escalabilidad:** Docker facilita la escalabilidad horizontal al permitir la ejecución de múltiples instancias de contenedores de una aplicación.

En resumen, Docker es una tecnología que simplifica el desarrollo, implementación y administración de aplicaciones al utilizar contenedores para empaquetar y ejecutar aplicaciones de forma aislada y portátil. 

# Clase 7 - Interfaces en Java

El manejo de interfaces en Java es un tema fundamental en la programación orientada a objetos. Una interfaz en Java es una referencia abstracta que es utilizada para especificar un comportamiento que las clases deben implementar. Aquí hay una explicación detallada sobre cómo funcionan y cómo se utilizan las interfaces en Java:

Definición de una interfaz
Una interfaz en Java se define utilizando la palabra clave interface. Una interfaz puede contener métodos abstractos (métodos sin cuerpo) y desde Java 8, también puede contener métodos con implementación (default y static). Aquí tienes un ejemplo básico:

```java
public interface Animal {
    void makeSound();  // Método abstracto
}

```
## Implementación de una interfaz
Una clase que implementa una interfaz debe proporcionar implementaciones para todos los métodos abstractos definidos en la interfaz. Se utiliza la palabra clave implements para indicar que una clase implementa una interfaz. Aquí tienes un ejemplo:
```java
public class Dog implements Animal {
    @Override
    public void makeSound() {
        System.out.println("Woof");
    }
}

```

## Interfaces con métodos default y static
Desde Java 8, las interfaces pueden tener métodos con implementación. Los métodos default son métodos de instancia que pueden tener una implementación por defecto, y los métodos static son métodos estáticos de la interfaz. Aquí tienes un ejemplo:

```java
public interface Animal {
    void makeSound();  // Método abstracto

    default void sleep() {
        System.out.println("Zzz");
    }

    static void info() {
        System.out.println("This is an animal");
    }
}

```
## Herencia múltiple a través de interfaces
Una clase en Java puede implementar múltiples interfaces, lo que permite una forma de herencia múltiple. Aquí tienes un ejemplo:

```java
public interface Animal {
    void makeSound();
}

public interface Pet {
    void play();
}

public class Dog implements Animal, Pet {
    @Override
    public void makeSound() {
        System.out.println("Woof");
    }

    @Override
    public void play() {
        System.out.println("The dog is playing");
    }
}

```
## Uso de interfaces como tipos
Las interfaces pueden ser utilizadas como tipos para variables, parámetros de métodos y valores de retorno. Esto permite la programación orientada a interfaces, promoviendo el uso de abstracciones en lugar de implementaciones concretas. Aquí tienes un ejemplo:

```java
public class Zoo {
    public void makeAnimalSound(Animal animal) {
        animal.makeSound();
    }
}

public class Main {
    public static void main(String[] args) {
        Animal dog = new Dog();
        Zoo zoo = new Zoo();
        zoo.makeAnimalSound(dog);  // Salida: Woof
    }
}

```
## Beneficios del uso de interfaces

**1. Abstracción:** Permiten definir qué debe hacer una clase sin especificar cómo lo hace.

**2. Desacoplamiento:** Facilitan la programación orientada a interfaces, donde las clases dependen de abstracciones y no de implementaciones concretas.

**3. Polimorfismo:** Permiten que una clase o método funcione con cualquier clase que implemente una interfaz, aumentando la flexibilidad y reusabilidad del código.

**4. Herencia múltiple:** Proporcionan una forma de herencia múltiple, permitiendo que una clase implemente múltiples interfaces.

En resumen, las interfaces en Java son una herramienta poderosa para definir contratos y promover la reutilización y flexibilidad del código.

# Clase 8 - Excepciones en Java

Las excepciones en Java son un mecanismo que permite manejar errores y otras condiciones excepcionales en un programa de manera controlada. Aquí tienes una explicación detallada sobre cómo funcionan las excepciones en Java y cómo se utilizan:

## Conceptos Básicos
Una excepción es un evento que interrumpe el flujo normal de la ejecución de un programa. Las excepciones pueden ser lanzadas por la propia máquina virtual de Java (JVM) o por el código del programa. Hay dos tipos principales de excepciones en Java:

1. **Checked Exceptions (Excepciones comprobadas):** Son excepciones que el compilador de Java obliga a manejar o declarar. Ejemplos incluyen IOException, SQLException, etc.

2. **Unchecked Exceptions (Excepciones no comprobadas):** Son excepciones que no están obligadas a ser manejadas o declaradas por el compilador. Incluyen RuntimeException y sus subclases, como NullPointerException, ArrayIndexOutOfBoundsException, etc.

## Manejo de Excepciones
Para manejar excepciones en Java, se utilizan bloques `try`, `catch`, `finally`, y la palabra clave `throw`.

## Bloque try-catch
Un bloque `try` se utiliza para envolver el código que puede lanzar una excepción. Si se lanza una excepción dentro del bloque `try`, se transfiere el control al bloque catch correspondiente. Aquí tienes un ejemplo:

```java
try {
    int result = 10 / 0;  // Esto lanzará una ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("No se puede dividir por cero");
}

```

## Bloque finally
El bloque `finally` contiene código que se ejecuta siempre, independientemente de si se lanza una excepción o no. Es útil para liberar recursos como archivos o conexiones de red. Aquí tienes un ejemplo:

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("No se puede dividir por cero");
} finally {
    System.out.println("Este bloque siempre se ejecuta");
}

```

## Lanzamiento de Excepciones
La palabra clave throw se utiliza para lanzar una excepción explícitamente. Aquí tienes un ejemplo:

```java
public void checkAge(int age) {
    if (age < 18) {
        throw new IllegalArgumentException("La edad debe ser 18 o mayor");
    }
}

```

## Declaración de Excepciones
Para las checked exceptions, un método debe declarar que puede lanzar una excepción utilizando la palabra clave throws. Aquí tienes un ejemplo:
```java
public void readFile(String fileName) throws IOException {
    FileReader file = new FileReader(fileName);
    BufferedReader fileInput = new BufferedReader(file);
    
    // Lectura del archivo
    fileInput.close();
}
```
## Jerarquía de Excepciones
Todas las excepciones en Java son subclases de la clase Throwable. Aquí tienes una vista simplificada de la jerarquía:

* Throwable
* Exception
  * IOException
  * SQLException
  * RuntimeException
     * NullPointerException
     * ArithmeticException
* Error
  * OutOfMemoryError
  * StackOverflowError

## Crear Excepciones Personalizadas
Puedes crear tus propias excepciones personalizadas extendiendo la clase `Exception` o `RuntimeException`. Aquí tienes un ejemplo:

```java
public class MiExcepcionPersonalizada extends Exception {
    public MiExcepcionPersonalizada(String mensaje) {
        super(mensaje);
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            lanzarExcepcion();
        } catch (MiExcepcionPersonalizada e) {
            System.out.println(e.getMessage());
        }
    }

    public static void lanzarExcepcion() throws MiExcepcionPersonalizada {
        throw new MiExcepcionPersonalizada("Esto es una excepción personalizada");
    }
}

```
## Beneficios del Manejo de Excepciones

  ***Separación de código de manejo de errores:** Permite mantener el código principal separado del código de manejo de errores.

  ***Mantenimiento:** Facilita el mantenimiento y la lectura del código.

  ***Recuperación de errores:** Permite al programa recuperarse de errores inesperados y continuar su ejecución.

  ***Transparencia:** Hace que el código sea más claro en cuanto a las posibles fallas que pueden ocurrir.

En resumen, las excepciones en Java son una herramienta poderosa para manejar errores y condiciones excepcionales de una manera controlada y predecible, mejorando la robustez y mantenibilidad del código.


![png-transparent-exception-handling-java-class-hierarchy-method-static-variable-exception-angle-text-rectangle](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/16409c92-47e5-4016-a5a1-ac72526c74da)
