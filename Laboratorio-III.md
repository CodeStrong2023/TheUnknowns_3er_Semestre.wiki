En esta sección veremos los contenidos aprendidos durante todo el semestre en python.

# Clase 1 – POO – Herencia múltiple
## Programación Orientada a Objetos (POO)
La programación orientada a objetos es un paradigma de programación que utiliza "objetos" y sus interacciones para diseñar aplicaciones y programas. Los objetos son instancias de clases, que pueden contener datos y métodos para manipular esos datos. Los cuatro principios fundamentales de la POO son:

**1.	Encapsulamiento:** Esconder los detalles internos de un objeto y exponer solo lo necesario a través de una interfaz pública.

**2.	Abstracción:** Proveer una representación simplificada de algo complejo, ocultando los detalles de implementación.

**3.	Herencia:** Permitir que una clase herede propiedades y métodos de otra clase.

**4.	Polimorfismo:** Permitir que una interfaz única sea utilizada para diferentes tipos de objetos.

## Herencia Múltiple
La herencia múltiple es una característica en algunos lenguajes de programación, incluido Python, que permite que una clase herede de más de una clase base. Esto puede ser útil para combinar funcionalidades de diferentes clases en una sola.
Ejemplo en Python

A continuación se muestra un ejemplo simple de herencia múltiple en Python:

``` python
# Definición de la primera clase base
class ClaseBase1:
    def __init__(self):
        self.variable1 = "Variable de ClaseBase1"
    
   def metodo1(self):
        return "Método de ClaseBase1"

# Definición de la segunda clase base
class ClaseBase2:
    def __init__(self):
        self.variable2 = "Variable de ClaseBase2"
    
    def metodo2(self):
        return "Método de ClaseBase2"

# Definición de la clase derivada que hereda de ClaseBase1 y ClaseBase2
class ClaseDerivada(ClaseBase1, ClaseBase2):
    def __init__(self):
        ClaseBase1.__init__(self)
        ClaseBase2.__init__(self)

    def mostrar_variables(self):
        return f"{self.variable1} y {self.variable2}"
    
    def mostrar_metodos(self):
        return f"{self.metodo1()} y {self.metodo2()}"

# Uso de la clase derivada
objeto = ClaseDerivada()
print(objeto.mostrar_variables())
print(objeto.mostrar_metodos())
 ```

## Explicación del Ejemplo

 **1.	ClaseBase1 y ClaseBase2:** Son dos clases base que contienen variables y métodos.

 **2.	ClaseDerivada:** Es una clase que hereda de ambas clases base. El método __init__ llama a los inicializadores de ambas clases base para asegurarse de que las variables de ambas clases sean inicializadas.

 **3.	mostrar_variables y mostrar_metodos:** Son métodos de la clase derivada que utilizan las variables y métodos heredados de las clases base.

 **4.	Uso de ClaseDerivada:** Se crea una instancia de ClaseDerivada y se llaman sus métodos para mostrar cómo se combinan las funcionalidades de ambas clases base.

##  Clases Padres y Clases Hijas

En la programación orientada a objetos, las clases pueden derivar de otras clases. La clase de la que se deriva se conoce como "clase padre" o "clase base", y la clase que deriva de otra clase se conoce como "clase hija" o "clase derivada". La herencia permite a las clases hijas reutilizar y extender la funcionalidad de las clases padres.

## Clase Padre (Base)
Una clase padre es una clase que proporciona atributos y métodos que pueden ser heredados por otras clases. En Python, cualquier clase puede servir como una clase padre.

## Clase Hija (Derivada)
Una clase hija es una clase que hereda atributos y métodos de una o más clases padres. Puede añadir nuevas funcionalidades o modificar las existentes.
Ejemplo en Python
A continuación, un ejemplo básico que ilustra la relación entre una clase padre y una clase hija:

``` python
# Definición de la clase padre
class Animal:
    def __init__(self, nombre):
        self.nombre = nombre

    def hablar(self):
        raise NotImplementedError("Este método debe ser implementado por las clases hijas")

    def moverse(self):
        return f"{self.nombre} se está moviendo"

# Definición de la clase hija
class Perro(Animal):
    def hablar(self):
        return f"{self.nombre} dice: ¡Guau!"

# Definición de otra clase hija
class Gato(Animal):
    def hablar(self):
        return f"{self.nombre} dice: ¡Miau!"

# Uso de las clases
perro = Perro("Rex")
gato = Gato("Michi")

print(perro.moverse())  # Rex se está moviendo
print(perro.hablar())   # Rex dice: ¡Guau!

print(gato.moverse())   # Michi se está moviendo
print(gato.hablar())    # Michi dice: ¡Miau!

```

## Explicación del Ejemplo
**1.	Clase Padre (Animal):**
     * Tiene un constructor __init__ que inicializa el atributo nombre.
     *  Define un método hablar que no está implementado (se usa raise NotImplementedError para forzar a las clases hijas a implementar este método).
     * Define un método moverse que puede ser utilizado por todas las clases hijas.

**2.	Clase Hija (Perro):**
     * Hereda de la clase Animal.
     * Implementa el método hablar, proporcionando un comportamiento específico para los objetos de tipo Perro.

**3.	Otra Clase Hija (Gato):**
     * También hereda de la clase Animal.
     * Implementa el método hablar, proporcionando un comportamiento específico para los objetos de tipo Gato.

**4.	Uso de las Clases:**
     * Se crean instancias de Perro y Gato.
     * Se llama a los métodos moverse y hablar en las instancias, demostrando cómo las clases hijas pueden utilizar y extender la funcionalidad de la clase padre.

## Beneficios de la Herencia

   * Reutilización de Código: Permite reutilizar código común en la clase padre, evitando la duplicación.
   * Extensibilidad: Las clases hijas pueden extender la funcionalidad de las clases padres.
   * Mantenibilidad: Facilita el mantenimiento del código, ya que las modificaciones en la clase padre se reflejan automáticamente en las clases hijas.

## Relación entre Herencia Múltiple y MRO
### Programación Orientada a Objetos y Herencia Múltiple
En la POO, la herencia múltiple es una característica que permite a una clase derivar de más de una clase base. Esto puede ser útil para combinar funcionalidades de diferentes clases en una sola. Sin embargo, la herencia múltiple también introduce complejidades, como la ambigüedad en la resolución de métodos cuando múltiples clases base tienen métodos con el mismo nombre.
### Método MRO (Method Resolution Order)
El MRO es el mecanismo que Python utiliza para determinar el orden en que se buscan los métodos y atributos en la jerarquía de clases cuando se usa la herencia múltiple. El MRO resuelve las posibles ambigüedades y asegura que cada método se llame en el orden correcto.

## Conceptos Clave del MRO
**1.Orden de Resolución de Métodos:** El MRO determina el orden en el que las clases son consultadas cuando se llama a un método o se accede a un atributo.

**2.Algoritmo C3:** Python usa el algoritmo C3 linearization para calcular el MRO. Este algoritmo asegura que las clases son resueltas en un orden que respeta la jerarquía de herencia y evita ambigüedades.

## Uso del MRO en Métodos de Sobrecarga
El MRO es crucial cuando se sobrecargan métodos en una jerarquía de herencia múltiple. Considera el siguiente ejemplo:

```python
class Base:
    def greeting(self):
        print("Hello from Base")

class Left(Base):
    def greeting(self):
        print("Hello from Left")
        super().greeting()

class Right(Base):
    def greeting(self):
        print("Hello from Right")
        super().greeting()

class Derived(Left, Right):
    def greeting(self):
        print("Hello from Derived")
        super().greeting()

d = Derived()
d.greeting()

```
 El resultado será:
```css
Hello from Derived
Hello from Left
Hello from Right
Hello from Base

```

### Beneficios del MRO
* Consistencia: El MRO asegura que los métodos sean llamados en un orden consistente, respetando la jerarquía de herencia.

* Evita Ambigüedades: El MRO resuelve las ambigüedades que pueden surgir en la herencia múltiple, asegurando que cada método se llame una sola vez.

* Uso de `super()`: Facilita el uso del método `super()`, permitiendo a las clases llamar a los métodos de sus clases base de manera ordenada y sin problemas.








 
