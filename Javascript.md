En esta seccion de la wiki daremos una breve explicación de cada tema visto durante el cursado del tercer semestre en la carrera de Tecnicatura Universitaria en Programación - UTN sede San Rafael. 
El IDE utilizado para el lenguaje Javascript es VSC.

# Clase 1 - Ciclos

Los contenidos vistos en la primer clase fueron los siguientes: ciclos while, do...while, for, así como las palabras reservadas break y continue, y las etiquetas (labels) en JavaScript:

## Ciclo `while`
El ciclo while ejecuta un bloque de código mientras una condición especificada sea verdadera. La condición se evalúa antes de cada iteración.

```javascript 
let i = 0;
while (i < 5) {
    console.log(i);  // Imprime los números del 0 al 4
    i++;
}

```

## Ciclo `do...while`
El ciclo do...while es similar al ciclo while, pero la condición se evalúa después de ejecutar el bloque de código. Esto garantiza que el bloque de código se ejecute al menos una vez.

```javascript
let i = 0;
do {
    console.log(i);  // Imprime los números del 0 al 4
    i++;
} while (i < 5);

```

## Ciclo `for`
El ciclo for es un ciclo controlado por un contador. Es especialmente útil cuando sabes cuántas veces necesitas ejecutar un bloque de código. La sintaxis incluye una inicialización, una condición, y una expresión de incremento o decremento.
```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);  // Imprime los números del 0 al 4
}

```
## Palabra reservada break
La palabra clave break se utiliza para salir de un ciclo antes de que se complete normalmente. Puede ser usada en ciclos for, while y do...while, así como en sentencias switch.

```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        break;  // Sale del ciclo cuando i es igual a 5
    }
    console.log(i);  // Imprime los números del 0 al 4
}

```

## Palabra reservada continue
La palabra clave continue se utiliza para saltar a la siguiente iteración del ciclo, omitiendo el resto del código dentro del ciclo para la iteración actual.
```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        continue;  // Salta la iteración cuando i es igual a 5
    }
    console.log(i);  // Imprime los números del 0 al 9, excepto el 5
}

```
## Etiquetas (Labels)
Las etiquetas en JavaScript son identificadores que puedes utilizar para nombrar un bloque de código. Son especialmente útiles junto con las declaraciones break y continue para controlar los ciclos anidados.
```javascript
outerLoop: for (let i = 0; i < 3; i++) {
    for (let j = 0; j < 3; j++) {
        if (i === 1 && j === 1) {
            break outerLoop;  // Sale del ciclo `outerLoop` cuando i y j son iguales a 1
        }
        console.log(`i = ${i}, j = ${j}`);
    }
}
```
En este ejemplo, la etiqueta outerLoop permite que la declaración break salga del ciclo exterior, no solo del ciclo interior.

Resumen

* `while:` Ejecuta un bloque de código mientras una condición es verdadera.

* `do...while:` Ejecuta un bloque de código al menos una vez y luego repite mientras la condición sea verdadera.

* `for:` Ejecuta un bloque de código un número específico de veces.

* `break:` Termina el ciclo actual y sale de él.

* `continue:` Omite el resto del código en la iteración actual y pasa a la siguiente iteración.

* `Etiquetas (Labels)`: Permiten nombrar bloques de código y pueden ser usadas con break y continue para controlar ciclos anidados.


# Clase 2 - Arreglos

Los arreglos (arrays) en JavaScript son estructuras de datos que permiten almacenar múltiples valores en una sola variable. Los arreglos pueden contener cualquier tipo de datos, incluidos números, cadenas, objetos y otros arreglos. A continuación, se explica cómo trabajar con arreglos en JavaScript y cómo modificarlos.

## Creación de Arreglos
Puedes crear un arreglo en JavaScript utilizando la sintaxis literal de arreglos (`[]`) o el constructor `Array`.
```javascript
// Sintaxis literal
let arreglo1 = [1, 2, 3, 4, 5];

// Constructor Array
let arreglo2 = new Array(6, 7, 8, 9, 10);

```

## Acceso a Elementos
Puedes acceder a los elementos de un arreglo utilizando su índice (el índice empieza en 0).

```javascript
let frutas = ['Manzana', 'Banana', 'Cereza'];
console.log(frutas[0]); // Manzana
console.log(frutas[1]); // Banana
console.log(frutas[2]); // Cereza
```

## Modificación de Arreglos
### Agregar Elementos
`push`: Agrega uno o más elementos al final del arreglo.

```javascript
let numeros = [1, 2, 3];
numeros.push(4, 5);
console.log(numeros); // [1, 2, 3, 4, 5]
```

`unshift`: Agrega uno o más elementos al principio del arreglo.
```javascript
let letras = ['b', 'c'];
letras.unshift('a');
console.log(letras); // ['a', 'b', 'c']

```

###  Eliminar Elementos
`pop`: Elimina el último elemento del arreglo.

```javascript
let frutas = ['Manzana', 'Banana', 'Cereza'];
let ultimaFruta = frutas.pop();
console.log(ultimaFruta); // Cereza
console.log(frutas); // ['Manzana', 'Banana']

```

`shift`: Elimina el primer elemento del arreglo.

```javascript
let frutas = ['Manzana', 'Banana', 'Cereza'];
let primeraFruta = frutas.shift();
console.log(primeraFruta); // Manzana
console.log(frutas); // ['Banana', 'Cereza']

```
## Modificar Elementos
Acceso por índice: Puedes modificar directamente el valor de un elemento del arreglo accediendo a su índice.

```javascript
let numeros = [10, 20, 30];
numeros[1] = 25;
console.log(numeros); // [10, 25, 30]

```

`splice`: Puede agregar, eliminar o reemplazar elementos en un arreglo.

```javascript
let animales = ['Perro', 'Gato', 'Ratón'];

// Eliminar elementos
let eliminados = animales.splice(1, 1);
console.log(eliminados); // ['Gato']
console.log(animales); // ['Perro', 'Ratón']

// Agregar elementos
animales.splice(1, 0, 'Elefante');
console.log(animales); // ['Perro', 'Elefante', 'Ratón']

// Reemplazar elementos
animales.splice(1, 1, 'Tigre');
console.log(animales); // ['Perro', 'Tigre', 'Ratón']

```
## Otros Métodos Útiles
`concat`: Combina dos o más arreglos y devuelve un nuevo arreglo.
```javascript
let arreglo1 = [1, 2];
let arreglo2 = [3, 4];
let arreglo3 = arreglo1.concat(arreglo2);
console.log(arreglo3); // [1, 2, 3, 4]
```


`slice`: Devuelve una copia de una porción del arreglo.

```javascript
let frutas = ['Manzana', 'Banana', 'Cereza'];
let algunasFrutas = frutas.slice(1, 3);
console.log(algunasFrutas); // ['Banana', 'Cereza']

```

`forEach`: Ejecuta una función para cada elemento del arreglo.

```javascript
let numeros = [1, 2, 3, 4, 5];
numeros.forEach(numero => {
  console.log(numero);
});

```

Ejemplo Completo
Aquí hay un ejemplo que muestra varios de estos conceptos juntos:

```javascript
let listaCompras = ['Leche', 'Pan', 'Queso'];

// Agregar elementos
listaCompras.push('Huevos');
listaCompras.unshift('Frutas');

// Eliminar elementos
listaCompras.pop();
listaCompras.shift();

// Modificar elementos
listaCompras[1] = 'Pan Integral';

// Usar splice para eliminar y agregar elementos
listaCompras.splice(1, 1, 'Yogur', 'Jugo');

// Imprimir elementos usando forEach
listaCompras.forEach(item => {
  console.log(item);
});

```

# Clase 3 - Funciones

## Funciones en JavaScript
Las funciones son bloques de código reutilizables que realizan una tarea específica. Puedes definir funciones usando la palabra clave function o mediante funciones flecha (=>).

## Palabra return
La palabra clave return se utiliza para devolver un valor desde una función. Cuando una función encuentra un return, la ejecución de la función se detiene y se devuelve el valor especificado.

```javascript
function suma(a, b) {
    return a + b;
}

let resultado = suma(5, 3);
console.log(resultado); // 8

```
## Funciones de Tipo Expresión
Las funciones de tipo expresión son funciones asignadas a una variable. No tienen un nombre propio y se llaman mediante la variable a la que están asignadas.

```javascript
let suma = function(a, b) {
    return a + b;
};

console.log(suma(5, 3)); // 8

```
## Funciones Autoinvocadas (IIFE - Immediately Invoked Function Expressions)
Las IIFE son funciones que se ejecutan inmediatamente después de ser definidas. Esto se logra envolviendo la función en paréntesis y luego agregando () al final.

```javascript
(function() {
    console.log("Esto es una IIFE");
})(); // Esto es una IIFE

```

## Tipos de Datos en una Función
Las funciones en JavaScript pueden recibir y devolver cualquier tipo de dato: números, cadenas, booleanos, objetos, arreglos, funciones, etc.
```javascript
function procesarDatos(dato) {
    return `Tipo de dato: ${typeof dato}`;
}

console.log(procesarDatos(42)); // Tipo de dato: number
console.log(procesarDatos("Hola")); // Tipo de dato: string

```
## Funciones Flecha
Las funciones flecha son una forma concisa de escribir funciones introducidas en ES6. No tienen su propio this y son más breves.

```javascript
const suma = (a, b) => a + b;

console.log(suma(5, 3)); // 8

```
## Argumentos y Parámetros
* **Parámetros:** Son variables en la declaración de la función.
* **Argumentos:** Son los valores reales que se pasan a la función cuando se invoca.

```javascript
function saludar(nombre) { // nombre es un parámetro
    return `Hola, ${nombre}!`;
}

console.log(saludar("Juan")); // "Juan" es un argumento

```
## Concepto hoisting
El hoisting es un comportamiento de JavaScript en el que las declaraciones de variables y funciones se mueven al principio de su contexto antes de que se ejecute el código. Solo las declaraciones se elevan, no las inicializaciones.

```javascript
console.log(suma(5, 3)); // 8

function suma(a, b) {
    return a + b;
}

// Con funciones de tipo expresión, el hoisting no aplica de la misma manera:
console.log(suma); // undefined

var suma = function(a, b) {
    return a + b;
};

```
**Paso por Valor y Paso por Referencia**

* **Paso por Valor:** Los tipos primitivos (números, cadenas, booleanos, `null`, `undefined`, `symbol`) se pasan por valor. Esto significa que se pasa una copia del valor a la función.

```javascript
function modificarValor(x) {
    x = 10;
}

let a = 5;
modificarValor(a);
console.log(a); // 5

```

* **Paso por Referencia:** Los objetos (incluyendo arreglos y funciones) se pasan por referencia. Esto significa que se pasa una referencia al objeto original, no una copia.

```javascript
function modificarObjeto(obj) {
    obj.prop = "nuevo valor";
}

let miObjeto = { prop: "valor original" };
modificarObjeto(miObjeto);
console.log(miObjeto.prop); // "nuevo valor"

```
Ejemplo Completo
Acá hay un ejemplo que combina varios de estos conceptos:
```javascript
// Función de tipo declaración
function multiplicar(a, b) {
    return a * b;
}

// Función de tipo expresión
let dividir = function(a, b) {
    return a / b;
};

// Función autoinvocada (IIFE)
(function() {
    console.log("Esto es una IIFE");
})();

// Función flecha
const restar = (a, b) => a - b;

// Uso de return
function cuadrado(num) {
    return num * num;
}

// Paso por valor
let x = 10;
function cambiarValor(valor) {
    valor = 20;
}
cambiarValor(x);
console.log(x); // 10

// Paso por referencia
let objeto = { propiedad: 10 };
function cambiarPropiedad(obj) {
    obj.propiedad = 20;
}
cambiarPropiedad(objeto);
console.log(objeto.propiedad); // 20

// Hoisting
console.log(sumar(2, 3)); // 5

function sumar(a, b) {
    return a + b;
}

// Argumentos y parámetros
function concatenar(cadena1, cadena2) {
    return cadena1 + " " + cadena2;
}

console.log(concatenar("Hola", "Mundo")); // "Hola Mundo"

```

#Clase 4 - Objetos Parte 1

## ¿Qué son los objetos en JavaScript?
En JavaScript, un objeto es una colección de propiedades, y una propiedad es una asociación entre un nombre (o clave) y un valor. Los objetos en JavaScript pueden contener cualquier combinación de tipos de datos, incluidos otros objetos y funciones.

## Cómo crear objetos
Puedes crear objetos utilizando la sintaxis literal de objetos {} o el constructor Object.

### Sintaxis literal de objetos

```javascript
let persona = {
    nombre: "Juan",
    edad: 30,
    profesion: "Desarrollador"
};

```

Constructor ``Object``

```javascript
let persona = new Object();
persona.nombre = "Juan";
persona.edad = 30;
persona.profesion = "Desarrollador";

```
## Cómo acceder a las propiedades
Puedes acceder a las propiedades de un objeto utilizando la notación de punto (.) o la notación de corchetes ([]).

### Notación de punto

```javascript
console.log(persona.nombre); // "Juan"
console.log(persona.edad);   // 30

```
### Notación de corchetes

```javascript
console.log(persona["nombre"]); // "Juan"
console.log(persona["edad"]);   // 30

```
## Cómo agregar propiedades
Puedes agregar nuevas propiedades a un objeto en cualquier momento utilizando la notación de punto o la notación de corchetes.

```javascript
persona.nacionalidad = "Española";       // Notación de punto
persona["estadoCivil"] = "Soltero";      // Notación de corchetes

console.log(persona.nacionalidad);       // "Española"
console.log(persona["estadoCivil"]);     // "Soltero"

```
##  Cómo eliminar propiedades
Puedes eliminar propiedades de un objeto utilizando el operador ``delete``.

```javascript
delete persona.profesion;
console.log(persona.profesion); // undefined

```
## Imprimir objetos
Existen varias formas de imprimir objetos en JavaScript, incluidas ``Object.values()`` y ``JSON.stringify()``.

### Object.values()

``Object.values()`` devuelve un arreglo de los valores de las propiedades de un objeto.

```javascript
let valores = Object.values(persona);
console.log(valores); // ["Juan", 30, "Española", "Soltero"]

```

### JSON.stringify()

``JSON.stringify()`` convierte un objeto en una cadena JSON, que es una representación de texto del objeto.

```javascript
let cadenaJSON = JSON.stringify(persona);
console.log(cadenaJSON); // '{"nombre":"Juan","edad":30,"nacionalidad":"Española","estadoCivil":"Soltero"}'

```

### Ejemplo completo
Aquí tienes un ejemplo completo que muestra cómo crear un objeto, acceder a sus propiedades, agregar y eliminar propiedades, y cómo imprimir el objeto utilizando ``Object.values()`` y ``JSON.stringify()``.

```javascript
// Crear un objeto utilizando la sintaxis literal
let persona = {
    nombre: "Juan",
    edad: 30,
    profesion: "Desarrollador"
};

// Acceder a las propiedades
console.log(persona.nombre);     // "Juan"
console.log(persona["edad"]);    // 30

// Agregar propiedades
persona.nacionalidad = "Española";
persona["estadoCivil"] = "Soltero";

// Imprimir el objeto con Object.values()
let valores = Object.values(persona);
console.log(valores);            // ["Juan", 30, "Desarrollador", "Española", "Soltero"]

// Imprimir el objeto con JSON.stringify()
let cadenaJSON = JSON.stringify(persona);
console.log(cadenaJSON);         // '{"nombre":"Juan","edad":30,"profesion":"Desarrollador","nacionalidad":"Española","estadoCivil":"Soltero"}'

// Eliminar una propiedad
delete persona.profesion;
console.log(persona.profesion);  // undefined

// Imprimir el objeto nuevamente para ver los cambios
console.log(JSON.stringify(persona)); // '{"nombre":"Juan","edad":30,"nacionalidad":"Española","estadoCivil":"Soltero"}'

```

## Resumen

* ****Crear objetos:**** Puedes crear objetos utilizando la sintaxis literal {} o el constructor Object.

* ****Acceder a propiedades:**** Utiliza la notación de punto (.) o la notación de corchetes ([]).

* ****Agregar propiedades:**** Puedes agregar nuevas propiedades en cualquier momento.

* ****Eliminar propiedades:**** Utiliza el operador delete.

* ****Imprimir objetos:****

  * ****Object.values():**** Devuelve un arreglo de los valores de las propiedades de un objeto.

  * ****JSON.stringify():**** Convierte un objeto en una cadena JSON.


# Clase 5 Objetos Parte 2

## Métodos get y set
Los métodos get y set se utilizan en JavaScript para definir propiedades en un objeto que actúan como funciones pero se acceden como propiedades. Esto permite controlar el acceso a las propiedades del objeto.

Ejemplo de get y set:

```javascript
class Persona {
    constructor(nombre, edad) {
        this._nombre = nombre;  // Propiedad privada (convención con guión bajo)
        this._edad = edad;
    }

    get nombre() {
        return this._nombre;
    }

    set nombre(nuevoNombre) {
        this._nombre = nuevoNombre;
    }

    get edad() {
        return this._edad;
    }

    set edad(nuevaEdad) {
        if (nuevaEdad > 0) {
            this._edad = nuevaEdad;
        } else {
            console.log('Edad no válida');
        }
    }
}

let persona = new Persona('Juan', 30);
console.log(persona.nombre);  // 'Juan'
persona.nombre = 'Pedro';
console.log(persona.nombre);  // 'Pedro'
persona.edad = 25;
console.log(persona.edad);  // 25

```

## Constructores de Objetos
En JavaScript, los constructores de objetos son funciones que se utilizan para crear instancias de objetos. Los constructores se definen utilizando la palabra clave class (desde ECMAScript 6) o como funciones constructoras tradicionales.

### Ejemplo de constructor usando `class`:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }
}

let persona1 = new Persona('Juan', 30);
console.log(persona1.nombre);  // 'Juan'
console.log(persona1.edad);  // 30

```
Ejemplo de constructor tradicional:

```javascript
function Persona(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
}

let persona1 = new Persona('Juan', 30);
console.log(persona1.nombre);  // 'Juan'
console.log(persona1.edad);  // 30

```
## Agregar Métodos al Constructor del Objeto
Puedes agregar métodos a los objetos creados por un constructor directamente dentro del constructor o utilizando el prototipo del constructor.

Ejemplo agregando métodos dentro del constructor:

```javascript
function Persona(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;

    this.saludar = function() {
        console.log(`Hola, me llamo ${this.nombre}`);
    };
}

let persona1 = new Persona('Juan', 30);
persona1.saludar();  // 'Hola, me llamo Juan'

```
Ejemplo agregando métodos usando el prototipo:

```javascript
function Persona(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
}

Persona.prototype.saludar = function() {
    console.log(`Hola, me llamo ${this.nombre}`);
};

let persona1 = new Persona('Juan', 30);
persona1.saludar();  // 'Hola, me llamo Juan'

```
## El Uso de prototype
El prototype en JavaScript es un mecanismo mediante el cual los objetos en JavaScript heredan características unos de otros. Cada función constructora tiene una propiedad prototype que se utiliza para añadir métodos y propiedades que deben estar disponibles en todas las instancias del objeto creado por esa función constructora.

Ejemplo de `prototype`:

```javascript
function Persona(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
}

Persona.prototype.saludar = function() {
    console.log(`Hola, me llamo ${this.nombre}`);
};

let persona1 = new Persona('Juan', 30);
persona1.saludar();  // 'Hola, me llamo Juan'

```
## El Uso de call y apply
Los métodos `call` y `apply` son métodos de las funciones en JavaScript que permiten establecer el valor de `this` en el contexto de la función y ejecutar la función con un contexto `this` específico y argumentos.

## Uso de call:
El método call llama a una función con un valor `this` y argumentos proporcionados individualmente.

```javascript
function saludar(saludo, signo) {
    console.log(`${saludo}, me llamo ${this.nombre} ${this.apellido} ${signo}`);
}

let persona = {
    nombre: 'Juan',
    apellido: 'Pérez'
};

saludar.call(persona, 'Hola', '!');  // 'Hola, me llamo Juan Pérez!'

```
## Uso de apply:
El método `apply` llama a una función con un valor this y argumentos proporcionados como un array (o un objeto similar a un array).

```javascript
function saludar(saludo, signo) {
    console.log(`${saludo}, me llamo ${this.nombre} ${this.apellido} ${signo}`);
}

let persona = {
    nombre: 'Juan',
    apellido: 'Pérez'
};

saludar.apply(persona, ['Hola', '!']);  // 'Hola, me llamo Juan Pérez!'

```
### Resumen

* **Métodos get y set:** Permiten acceder y modificar propiedades de un objeto como si fueran variables públicas, pero con control sobre el acceso.
* **Constructores de objetos:** Funciones que crean instancias de objetos, definidos con class o funciones constructoras tradicionales.

* **Agregar métodos al constructor del objeto:** Métodos pueden ser agregados directamente en el constructor o mediante el prototype.

* **Uso de prototype:** Permite añadir métodos y propiedades que están disponibles en todas las instancias de un objeto.

* **Uso de call y apply:** Permiten invocar funciones con un valor this específico y argumentos individuales (call) o como un array (apply).

# Clase 6, 7, 8 y 9

## Herencia
La herencia en JavaScript se logra utilizando la palabra clave extends. Esto permite que una clase hija herede métodos y propiedades de una clase padre.

### Ejemplo de Herencia

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    saludar() {
        console.log(`Hola, me llamo ${this.nombre} y tengo ${this.edad} años`);
    }
}

class Estudiante extends Persona {
    constructor(nombre, edad, grado) {
        super(nombre, edad);  // Llama al constructor de la clase padre
        this.grado = grado;
    }

    estudiar() {
        console.log(`${this.nombre} está estudiando en el grado ${this.grado}`);
    }
}

let estudiante1 = new Estudiante('María', 20, 'Segundo Año');
estudiante1.saludar();  // 'Hola, me llamo María y tengo 20 años'
estudiante1.estudiar();  // 'María está estudiando en el grado Segundo Año'

```
En este ejemplo:

* `Estudiante` hereda de Persona usando extends.

* El método `super` se utiliza en el constructor de Estudiante para llamar al constructor de Persona.

## Métodos Estáticos
Los métodos estáticos se definen usando la palabra clave static. Estos métodos no se asocian con instancias específicas de la clase, sino con la propia clase.

Ejemplo de Métodos Estáticos

```javascript
class Matematica {
    static sumar(a, b) {
        return a + b;
    }
}

console.log(Matematica.sumar(2, 3));  // 5

```
## Propiedades y Métodos Privados
Desde ECMAScript 2022, puedes definir propiedades y métodos privados utilizando el prefijo #.

### Ejemplo de Propiedades y Métodos Privados

```javascript
class Persona {
    #nombre;

    constructor(nombre) {
        this.#nombre = nombre;
    }

    #getNombre() {
        return this.#nombre;
    }

    saludar() {
        console.log(`Hola, me llamo ${this.#getNombre()}`);
    }
}

let persona1 = new Persona('Juan');
persona1.saludar();  // 'Hola, me llamo Juan'

```
### En este ejemplo:

#nombre y #getNombre son privados y no se pueden acceder fuera de la clase `Persona`.

### Ejemplo Completo
Aquí un ejemplo completo que incorpora varios de estos conceptos:

```javascript
class Persona {
    #nombre;

    constructor(nombre, edad) {
        this.#nombre = nombre;
        this.edad = edad;
    }

    #getNombre() {
        return this.#nombre;
    }

    saludar() {
        console.log(`Hola, me llamo ${this.#getNombre()} y tengo ${this.edad} años`);
    }
}

class Estudiante extends Persona {
    constructor(nombre, edad, grado) {
        super(nombre, edad);
        this.grado = grado;
    }

    estudiar() {
        console.log(`${this.#getNombre()} está estudiando en el grado ${this.grado}`);
    }
}

let estudiante1 = new Estudiante('María', 20, 'Segundo Año');
estudiante1.saludar();  // 'Hola, me llamo María y tengo 20 años'
estudiante1.estudiar();  // 'María está estudiando en el grado Segundo Año'

```
### Resumen

* **Definición de Clases:** Utiliza `class` y `constructor`.

* **Herencia:** Utiliza `extends` y `super`.

* **Métodos Estáticos:** Utiliza la palabra clave `static`.

* **Propiedades y Métodos Privados**: Utiliza el prefijo `#`.

Esta sintaxis hace que el código sea más limpio y fácil de entender, y proporciona una manera más tradicional de manejar la herencia y las propiedades/métodos en JavaScript. 

```javascript

```


```javascript

```


```javascript

```



```javascript

```


```javascript

```


```javascript

```


```javascript

```