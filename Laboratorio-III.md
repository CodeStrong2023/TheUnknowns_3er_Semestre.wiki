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

# CLASE 2 POO Parte 6 Abstract y Static - _parte a_
## Clases Abstractas

Una clase abstracta es una clase que no puede ser instanciada directamente. Su propósito es servir como una base para otras clases. Las clases abstractas pueden contener métodos abstractos, que son métodos declarados pero que no contienen implementación y deben ser implementados por las clases derivadas.
Para definir clases abstractas y métodos abstractos en Python, se utiliza el módulo abc (Abstract Base Classes).

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def hacer_sonido(self):
        pass

class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"

class Gato(Animal):
    def hacer_sonido(self):
        return "Miau"

# No puedes instanciar una clase abstracta
# animal = Animal()  # Esto dará un error

# Pero sí puedes instanciar sus clases derivadas
perro = Perro()
gato = Gato()

print(perro.hacer_sonido())  # Guau
print(gato.hacer_sonido())   # Miau

```
### Explicación del Ejemplo
1.	Definición de la Clase Abstracta:
     * `Animal` es una clase abstracta que hereda de` ABC` (Abstract Base Class).
     * `hacer_sonido` es un método abstracto, indicado por el decorador `@abstractmethod`, lo que significa que no tiene implementación en la clase Animal y debe ser implementado en las clases derivadas.
2.	Clases Derivadas:
     * Perro y Gato son clases que heredan de Animal y proporcionan una implementación concreta del método hacer_sonido.
3.	Instanciación y Uso: 
     * No se puede instanciar directamente la clase Animal porque es abstracta.
     * Se pueden instanciar las clases `Perro` y `Gato`, y llamar a sus métodos `hacer_sonido`.

## Métodos Estáticos

Los métodos estáticos son métodos que pertenecen a una clase pero no a una instancia específica de esa clase. No pueden acceder ni modificar el estado de la instancia (es decir, los atributos de la instancia). En Python, se definen usando el decorador `@staticmethod`.

```python
class Matematica:
    @staticmethod
    def sumar(a, b):
        return a + b

# Uso del método estático sin instanciar la clase
resultado = Matematica.sumar(5, 3)
print(resultado)  # 8

```
### Explicación del Ejemplo
**1.	Definición del Método Estático:** `sumar` es un método estático, indicado por el decorador `@staticmethod`. No requiere una instancia de la `clase Matematica` para ser llamado.

**2.	Uso del Método Estático:** Se llama al método estático sumar directamente a través de la clase `Matematica`, sin necesidad de crear una instancia de la clase.
    
## Comparación con Métodos de Clase
Es importante no confundir los métodos estáticos con los métodos de clase. Los métodos de clase tienen acceso a la clase misma, pero no a instancias específicas. Se definen usando el decorador `@classmethod` y reciben un parámetro cls que representa la clase.


## Comparación con Métodos de Clase
Es importante no confundir los métodos estáticos con los métodos de clase. Los métodos de clase tienen acceso a la clase misma, pero no a instancias específicas. Se definen usando el decorador @classmethod y reciben un parámetro cls que representa la clase.

```python
class Contador:
    cuenta = 0
    
    @classmethod
    def incrementar(cls):
        cls.cuenta += 1

# Uso del método de clase
Contador.incrementar()
print(Contador.cuenta)  # 1

```

Explicación del Ejemplo
**1.	Definición del Método de Clase:** incrementar es un método de clase, indicado por el decorador @classmethod. Tiene acceso al atributo de clase cuenta.

**2.	Uso del Método de Clase:** Se llama al método de clase incrementar directamente a través de la clase Contador, y modifica el atributo de clase cuenta.

## Resumen
**Clases Abstractas: No pueden ser instanciadas directamente y pueden contener métodos abstractos que deben ser implementados por las clases derivadas.**

**Métodos Estáticos: Pertenecen a la clase, no a una instancia específica, y no pueden acceder ni modificar el estado de la instancia.**

**Métodos de Clase: Tienen acceso a la clase misma y pueden modificar los atributos de la clase.**



# Clase 2 POO Parte 7 Diseño, Constante y contexto estático, _parte b_

##  Diseño de Software en Python
El diseño de software es el proceso de definir la arquitectura, componentes, interfaces y otros aspectos de un sistema o programa. En Python, el diseño puede ser orientado a objetos (OO), modular, o una combinación de varios enfoques.

## Principios de Diseño
Como se mencionó anteriormente, al comienzo de esta sección, repasamos conceptos:

**Modularidad:** Dividir el programa en módulos o componentes independientes que puedan ser desarrollados y probados por separado.

**Encapsulamiento:** Ocultar los detalles internos de los objetos y exponer solo lo necesario.

**Herencia:** Permitir que las clases deriven de otras clases para reutilizar código y establecer jerarquías.

**Polimorfismo:** ermitir que los objetos de diferentes clases se traten de la misma manera, basándose en una interfaz común.

### Ejemplo de Diseño Orientado a Objetos
```python
class Animal:
    def __init__(self, nombre):
        self.nombre = nombre
    
    def hacer_sonido(self):
        raise NotImplementedError("Este método debe ser implementado por la subclase")

class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"

class Gato(Animal):
    def hacer_sonido(self):
        return "Miau"

animales = [Perro("Rex"), Gato("Mishi")]

for animal in animales:
    print(f"{animal.nombre} dice {animal.hacer_sonido()}")

```
##  Constantes en Python
En Python, las constantes son variables cuyo valor no debe cambiarse una vez asignado. No hay una sintaxis especial para definir constantes, pero por convención, se nombran en mayúsculas.

### Ejemplo de Constantes

```python
PI = 3.14159
GRAVEDAD = 9.81

def calcular_circunferencia(radio):
    return 2 * PI * radio

print(calcular_circunferencia(5))  # 31.4159

```
## Contexto Estático y Dinámico
### Contexto Estático

El contexto estático se refiere a aspectos del programa que se determinan en tiempo de compilación o antes de la ejecución. En Python, esto incluye la estructura del código, las definiciones de clases y funciones, y las importaciones de módulos.

Definición de Clases y Funciones: La forma en que se organizan y estructuran las clases y funciones en el código.
**Importaciones:** Los módulos y librerías que se importan al inicio del script.
### Ejemplo
```python
import math

class Circulo:
    PI = 3.14159  # Constante definida en contexto estático
    
    def __init__(self, radio):
        self.radio = radio
    
    def calcular_area(self):
        return self.PI * self.radio ** 2

```
## Contexto Dinámico
El contexto dinámico se refiere a aspectos del programa que se determinan en tiempo de ejecución. Esto incluye la creación y manipulación de instancias de clases, la ejecución de funciones y métodos, y la asignación de variables.

* **Instancias de Clases:** Objetos creados durante la ejecución.
* **Llamadas a Métodos y Funciones:** Las operaciones realizadas en tiempo de ejecución.
* *Manejo de Excepciones: Control de errores en tiempo de ejecución.

### Ejemplo
```python
circulo1 = Circulo(5)  # Creación de una instancia en contexto dinámico
area = circulo1.calcular_area()  # Llamada a un método en contexto dinámico
print(f"El área del círculo es: {area}")

try:
    resultado = 10 / 0  # Generará una excepción en tiempo de ejecución
except ZeroDivisionError as e:
    print(f"Error: {e}")

```
### Resumen
* **Diseño:** Implica organizar el código usando principios como modularidad, encapsulamiento, herencia y polimorfismo.
* **Constantes:** Variables cuyo valor no debe cambiar, se nombran en mayúsculas por convención.
* **Contexto Estático:** Aspectos del programa definidos antes de la ejecución, como clases, funciones e importaciones.
* **Contexto Dinámico:** Aspectos del programa que se determinan durante la ejecución, como instancias de clases, llamadas a funciones y manejo de excepciones.
Estos conceptos son fundamentales para escribir código Python eficiente, organizado y fácil de mantener.

 
