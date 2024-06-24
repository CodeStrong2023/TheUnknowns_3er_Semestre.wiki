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

# # Clase 4 - Objetos Parte 1

## ## ¿Qué son los objetos en JavaScript?
En JavaScript, un objeto es una colección de propiedades, y una propiedad es una asociación entre un nombre (o clave) y un valor. Los objetos en JavaScript pueden contener cualquier combinación de tipos de datos, incluidos otros objetos y funciones.

## ## Cómo crear objetos
Puedes crear objetos utilizando la sintaxis literal de objetos {} o el constructor Object.

### ### Sintaxis literal de objetos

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
## ## Cómo acceder a las propiedades
Puedes acceder a las propiedades de un objeto utilizando la notación de punto (.) o la notación de corchetes ([]).

### ### Notación de punto

```javascript
console.log(persona.nombre); // "Juan"
console.log(persona.edad);   // 30

```
### ### Notación de corchetes

```javascript
console.log(persona["nombre"]); // "Juan"
console.log(persona["edad"]);   // 30

```
## ## Cómo agregar propiedades
Puedes agregar nuevas propiedades a un objeto en cualquier momento utilizando la notación de punto o la notación de corchetes.

```javascript
persona.nacionalidad = "Española";       // Notación de punto
persona["estadoCivil"] = "Soltero";      // Notación de corchetes

console.log(persona.nacionalidad);       // "Española"
console.log(persona["estadoCivil"]);     // "Soltero"

```
## ##  Cómo eliminar propiedades
Puedes eliminar propiedades de un objeto utilizando el operador ``delete``.

```javascript
delete persona.profesion;
console.log(persona.profesion); // undefined

```
## ## Imprimir objetos
Existen varias formas de imprimir objetos en JavaScript, incluidas ``Object.values()`` y ``JSON.stringify()``.

### ### Object.values()

``Object.values()`` devuelve un arreglo de los valores de las propiedades de un objeto.

```javascript
let valores = Object.values(persona);
console.log(valores); // ["Juan", 30, "Española", "Soltero"]

```

### ### JSON.stringify()

``JSON.stringify()`` convierte un objeto en una cadena JSON, que es una representación de texto del objeto.

```javascript
let cadenaJSON = JSON.stringify(persona);
console.log(cadenaJSON); // '{"nombre":"Juan","edad":30,"nacionalidad":"Española","estadoCivil":"Soltero"}'

```

### ### Ejemplo completo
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

## ## Resumen

* ****Crear objetos:**** Puedes crear objetos utilizando la sintaxis literal {} o el constructor Object.

* ****Acceder a propiedades:**** Utiliza la notación de punto (.) o la notación de corchetes ([]).

* ****Agregar propiedades:**** Puedes agregar nuevas propiedades en cualquier momento.

* ****Eliminar propiedades:**** Utiliza el operador delete.

* ****Imprimir objetos:****

  * ****Object.values():**** Devuelve un arreglo de los valores de las propiedades de un objeto.

  * ****JSON.stringify():**** Convierte un objeto en una cadena JSON.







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