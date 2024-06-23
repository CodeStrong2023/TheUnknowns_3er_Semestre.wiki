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


















