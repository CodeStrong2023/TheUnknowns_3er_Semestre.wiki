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

* `**continue:**` Omite el resto del código en la iteración actual y pasa a la siguiente iteración.

* `**Etiquetas (Labels)**`: Permiten nombrar bloques de código y pueden ser usadas con break y continue para controlar ciclos anidados.







