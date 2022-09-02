|Requisitos Previos: |Programación Básica, HTML, CSS|
| --- | --- |

Nota: _este tutorial está basado en el curso JavaScript Algorithms and data Structures de FreeCodeCamp._



# ¿Qué es JavaScript y para qué sirve?

_JavaScript (JS) es un lenguaje de programación interpretado orientado a objetos._
_Mientas que HTML y CSS se usan para dar formato y estilo a una página web, JavaScript se utiliza para hacerlas interactivas._


# JavaScript básico - Primeros pasos

## Comentarios
Formato de los comentarios
```
// Comentario de una sola linea
/*  Comentario de
varias lineas */
```
## Variables
Tipos de variables
	- undefined
	- null
	- boolean
	- string
	- symbol
	- bigint
	- number
	- object
```
var miNombre; //Las sentencias se terminan con ;
```

Asignar valores a una variable
```
var miNombre;
miNombre= 'Shalem';
```

Se recomienda escribir las variables al estilo camelCase

## Variables no inicializadas
Si se intenta realizar una operación numérica (como una suma) con una variable no inicializada el resultado será NaN (Not a Number).

Por otro lado, si se intenta concatenar un string con una variable no inicializada el resultado será undefined
## var vs let
Declarar una variable con var permite declarar más de una vez la misma variable, y se sobreescribirá.

Por otro lado, al declararlas con let mostrará un error si intentamos declarar una variable con el mismo nombre.
```
//Error
let camper = "James"; 
let camper = "David";

//Correcto
let camper = "James"; 
let camper2 = "David";

//Correcto
var camper = "James"; 
var camper = "David";
```
## variable tipo const
const en muy similar a let con el añadido de que será una variable de solo lectura, es decir, una vez declarada y asignada, no se puede reasignar.
```
//Error
const FAV_PET = "Cats"; 
FAV_PET = "Dogs";
```
## Operadores
Multiplicación *
División /
Suma +
Resta -
Resto(remainder) % Nota: Similar a mod pero no funciona bien con negativos
## Suma 1
```
myVar++; 
Instead of
myVar = myVar + 1;
```
También funciona con la resta usando --
```
myVar--;
```
## Asignación Compuesta
Permite operar sobre una variable y almacenar el resultado en la misma variable
```
myVar += 15;
myVar -= 15;
myVar *= 15;
myVar /= 15;
```
## Comillas literales
Como sabemos las variables tipo string deben ir entre comillas, por lo que si queremos poner comillas literales dentro de un string se hace usando \ de la siguiente manera:
```
const myStr = "I am a \"double quoted\" string inside \"double quotes\".";
```
Nota: La barra invertida que se usa para cerrar debe ir dentro de las comillas
## Representación de Caracteres 'especiales'
\'comilla simple
\"comilla doble
\\barra invertida
\nlínea nueva
\rretorno de carro
\ttabulación
\blímite de palabra
\ffuente de formulario
## Concatenación de cadenas
```
const myStr = "This is the start. "+ "This is the end.";

//El += también funciona para concatenar

let myStr = "This is the first sentence. "; 
myStr += "This is the second sentence."

//Concatenar una variable
const myName = "Shalem Janna"; 
const myStr = "My name is" + myName + "and I am well!"

//Concatenar una variable con +=
const someAdjective = "easy using freecodecamp"; 
let myStr = "Learning to code is "; 
myStr+= someAdjective
```
## Longitud de una cadena (length)
Somestring.length devuelve un entero con la longitud del string
NOTA: Cuenta también los caracteres especiales incluyendo espacios en blanco.
```
let lastNameLength = 0;
const lastName = "Lovelace";
lastNameLength = lastName.length;
```
## Obtener el carácter en la posición i de la cadena
```
let firstLetterOfLastName = "";
const lastName = "Lovelace";
firstLetterOfLastName = lastName[0]; 
// firstLetterOfLastName devolverá el primer caracter de la cadena, en este caso, 'L'
```
## Inmutabilidad de las cadenas
En JS las cadenas son inmutables, esto quiere decir que no se puede alterar su valor una vez están definidas. Por ejemplo, NO se puede hacer lo siguente.
```
let myStr = "Bob";
myStr[0] = "J";
// si quisieramos que myStr tenga el valor de "JOB" tendremos que reasignarla de la siguente manera:
let myStr = "Bob"; 
myStr = "Job";
```
## Arreglos
Los arreglos se declaran de la siguiente manera:
```
const myArray = ["Un String Cualquiera", 10];
```
Al igual que con los string, se puede acceder a una posición especifica del arreglo.
```
const myArray = [50, 60, 70];
const myData=myArray[0];//Devuelve el número 50
```

A diferencia de los string, los arreglos SÍ son mutables
```
const myArray = [18, 64, 99]; 
myArray[0]=45; //Se cambió el 18 por el 45
```
## Arreglos multidimensionales
Los arreglos multidimensionales son básicamente arreglos dentro de otros arreglos.
```
const myArray = [["Perro","Gatos",["Lobos","Tigres"]],["Manzanas", 10]];
```

Acceder a una posición específica.
El primer par de corchetes se refiere a las entradas en el arreglo externo (el primer nivel) y cada par adicional de corchetes se refiere al siguiente nivel de entradas.
```
const myArray = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
  [[10, 11, 12], 13, 14],
];
const myData = myArray[2][1];//myData ahora tiene un valor de 8
```
.Manipulación de arreglos
.push(): permite añadir elementos al final de un arreglo
```
const myArray = [["John", 23], ["cat", 2]];
myArray.push(["dog", 3])
```

.pop(): elimina el último elemento de un arreglo y devuelve ese elemento.
```
const myArray = [["John", 23], ["cat", 2]]; 
const removedFromMyArray=myArray.pop()
```

.shift(): elimina el primer elemento de un arreglo y devuelve ese elemento.
```
const myArray = [["John", 23], ["dog", 3]]; 
const removedFromMyArray=myArray.shift()
```

.unshift(): añade un elemento al principio del arreglo.
```
const myArray = [["John", 23], ["dog", 3]];  
myArray.unshift(["Paul", 35]);
```
## Funciones
Permiten reutilizar código, ya que podemos llamarlas cada vez que las necesitemos.
```
//Declaración de la función
function reusableFunction(parametro){
  console.log("Hi World "+parametro);
}
//Llamada a la función
const parametro ="I am Shalem";
reusableFunction(parametro);
```

return para devolver el valor de una función
Nota: Una función sin return procesará el código interno y devolverá 'undefined'
```
function timesFive(arg){ 
  let resultado=arg*5; 
  return resultado 
}
timesFive(4);//Devuelve el valor de 20 (4*5)
```
## Ámbito global
El ámbito se refiere a la visibilidad de las variables. Las variables que se encuentran fuera de cualquier función se denominan globales o de ámbito global. Por lo que pueden ser observadas desde cualquier lugar del código. Incluso dentro de las funciones.

NOTA: Si se crea una variable sin especificar su tipo (let o const) esta se creará en el ámbito global, incluso si se declara dentro de una función.
```
const myGlobal=10; //Varible global ya que se declaró fuera de una función
function fun1() {
  oopsGlobal=5; //Variable global ya que se declaró sin let o const.
}
function fun2() {
  var output = "";
  if (typeof myGlobal != "undefined") {
    output += "myGlobal: " + myGlobal;
  }
  if (typeof oopsGlobal != "undefined") {
    output += " oopsGlobal: " + oopsGlobal;
  }
  console.log(output);
}
```
## Ámbito local
Cuando una variable tiene ámbito local quiere decir que solo es visible dentro de la función, y no tiene ningún valor por fuera de ella.
NOTA: Las variables locales tienen precedencia frente a las globales.
```
function myLocalScope() {
const myVar='is defined by me'
  console.log('inside myLocalScope', myVar);
}
myLocalScope();
// myVar no está definida afuera de myLocalScope
console.log('outside myLocalScope', myVar);
```
## Booleanos
Los booleanos solo pueden ser true or false.
NOTA: Debe ser en minúsculas.
## If statement 
```
  if (myCondition) {
    return "It was true";
  }
  return "It was false";

JavaScript puede hacer correción de tipos. Si comparas un entero con una cadena de que contenga un entero, entonces verá el string como un entero para hacer la compracaión.
1   ==  1  // true
1   ==  2  // false
1   == '1' // true
"3" ==  3  // true

Si se quiere evitar ese comportameinto se usa el comparador de igualdad estricta que es ===.
3 ===  3  // true
3 === '3' // false
```