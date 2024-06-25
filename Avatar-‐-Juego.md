Para la materia de Javascript una de las tareas consistia en realizar un juego relacionado a Avatar: la leyenda Aang, para ello usamos html y js.
En esta sección de la wiki explicaremos algunas funciones utilizadas.


![840_560](https://github.com/CodeStrong2023/TheUnknowns_3er_Semestre/assets/135784498/81ccd274-d862-41b8-b235-66a6d6490b27)

## Variables Globales

```javascript
let ataqueJugador
let ataqueEnemigo
```

Estas son variables globales que se usan para almacenar el tipo de ataque elegido por el jugador y el enemigo.

## Función `iniciarJuego`
```javascript
function iniciarJuego(){
    let botonPersonajeJugador = document.getElementById('boton-personaje');
    botonPersonajeJugador.addEventListener('click', seleccionarPersonajeJugador);

    let botonPunio = document.getElementById('boton-punio')
    botonPunio.addEventListener('click', ataquePunio)
    let botonPatada = document.getElementById('boton-patada')
    botonPatada.addEventListener('click', ataquePatada)
    let botonBarrida = document.getElementById('boton-barrida')
    botonBarrida.addEventListener('click', ataqueBarrida)
}

```
Esta función se ejecuta cuando se carga la página. Asocia los botones del personaje y los de los ataques (`boton-punio`, `boton-patada`, `boton-barrida`) con sus respectivas funciones.

## Función `seleccionarPersonajeJugador`
```javascript
function seleccionarPersonajeJugador(){
    let inputZuko = document.getElementById('zuko')
    let inputKatara = document.getElementById('katara')
    let inputAang = document.getElementById('aang')
    let inputToph = document.getElementById('toph')
    let spanPersonajeJugador = document.getElementById('personaje-jugador')

    if(inputZuko.checked){
        spanPersonajeJugador.innerHTML = 'Zuko'
    }else if(inputKatara.checked){
        spanPersonajeJugador.innerHTML = 'Katara'
    }else if(inputAang.checked){
        spanPersonajeJugador.innerHTML = 'Aang'
    }else if(inputToph.checked){
        spanPersonajeJugador.innerHTML = 'Toph'
    }else{
        alert('Selecciona un personaje')
    }
    seleccionarPersonajeEnemigo()
}

```
Esta función selecciona el personaje del jugador basado en el botón de radio seleccionado. Luego, llama a la función `seleccionarPersonajeEnemigo`.

## Función `seleccionarPersonajeEnemigo`
```javascript
function seleccionarPersonajeEnemigo(){
    let personajeAleatorio = aleatorio(1, 4)
    let spanPersonajeEnemigo = document.getElementById('personaje-enemigo')

    if(personajeAleatorio == 1){
        spanPersonajeEnemigo.innerHTML = 'Zuko'
    } else if(personajeAleatorio == 2){
        spanPersonajeEnemigo.innerHTML = 'Katara'
    } else if(personajeAleatorio == 3){
        spanPersonajeEnemigo.innerHTML = 'Aang'
    } else {
        spanPersonajeEnemigo.innerHTML = 'Toph'
    }
}

```
Esta función selecciona un personaje enemigo aleatoriamente y muestra el nombre en el `span` correspondiente.

## Funciones de Ataque
```javascript
function ataquePunio(){
    ataqueJugador = 'Punio'
    ataqueAleatorioEnemigo()
}

function ataquePatada(){
    ataqueJugador = 'Patada'
    ataqueAleatorioEnemigo()
}

function ataqueBarrida(){
    ataqueJugador = 'Barrida'
    ataqueAleatorioEnemigo()
}

```
Estas funciones se ejecutan cuando el jugador selecciona un ataque. Asignan el tipo de ataque a la variable global `ataqueJugador` y llaman a la función `ataqueAleatorioEnemigo`.

## Función `ataqueAleatorioEnemigo`
```javascript
function ataqueAleatorioEnemigo(){
    let ataqueAleatorio = aleatorio(1, 3)
    
    if(ataqueAleatorio == 1){
        ataqueEnemigo = 'Punio'
    } else if(ataqueAleatorio == 2){
        ataqueEnemigo = 'Patada'
    } else {
        ataqueEnemigo = 'Barrida'
    }
    combate()
}

```
Esta función selecciona un ataque aleatorio para el enemigo y luego llama a la función `combate`.

## Función `combate`
```javascript
function combate(){
    if(ataqueEnemigo == ataqueJugador){
        crearMensaje("EMPATE")
    }else if(ataqueJugador == 'Punio' && ataqueEnemigo == 'Barrida'){
        crearMensaje("GANASTE")
    } else if(ataqueJugador == 'Patada' && ataqueEnemigo == 'Punio'){
        crearMensaje("GANASTE")
    } else if(ataqueJugador == 'Barrida' && ataqueEnemigo == 'Patada'){
        crearMensaje("GANASTE")
    }else {
        crearMensaje("PERDISTE")
    }
}

```
Esta función determina el resultado del combate comparando los ataques del jugador y del enemigo. Luego, llama a la función `crearMensaje` con el resultado.

## Función `crearMensaje`
```javascript
function crearMensaje(resultado){
    let sectionMensaje = document.getElementById('mensajes')
    let parrafo = document.createElement('p')
    parrafo.innerHTML = 'Tu personaje atacó con ' + ataqueJugador + ' , el personaje del enemigo atacó con ' + ataqueEnemigo + ' ' + resultado
    sectionMensaje.appendChild(parrafo)
}

```
Esta función crea un mensaje que muestra el resultado del combate y los ataques seleccionados. El mensaje se añade a la sección de mensajes en el HTML.

## Función `aleatorio`

```javascript
function aleatorio(min, max){
    return Math.floor(Math.random() * (max - min + 1) + min)
}

```
Esta función genera un número aleatorio entre `min` y `max`.

## Inicialización del Juego
```javascript
window.addEventListener('load', iniciarJuego)

```
Esto asegura que la función iniciarJuego se ejecute cuando la página termine de cargar, configurando así todos los event listeners necesarios.



