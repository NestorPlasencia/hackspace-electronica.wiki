# Programación en Arduino

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh5.googleusercontent.com/4okR1v-YDcc701jpnv94AKzy730syr_OdS47HnS9XgzK-CGFdUU_nWBokWTnKF4-_9NpbOEvPpd6-l9Y_Z0ho9lHSb-LrRVLyLUnIRXBcOY0AMUaom52FljCZsSyl8fOB-CzP7bU">
</p>

Hola nuevamente amigos, hoy aprenderemos sobre la programación en Arduino.

La programación en Arduino,  es muy similar a la de muchos otros lenguajes de programación esencialmente al lenguaje C, del cual hereda muchas funcionalidades.

Para programar, siempre se sigue la estructura de un algoritmo, pero ...

## ¿ Que es un algoritmo ?

Un algoritmo es un conjunto de instrucciones detalladas paso a paso para resolver un problema o completar una tarea. Los algoritmos pueden ser cosas muy cotidianas como, una receta para cocinar, el método usado en resolver una suma, o el proceso de doblar una camisa, para todas estas actividades implícitamente realizamos pasos que hemos aprendido con el pasar de los años. 
En Arduino, escribiremos algoritmos que le indicarán al microcontrolador cómo realizar una tarea. 
Por ejemplo para hacer parpadear un led.

Esta tarea posee los pasos siguientes.

* Encender el led
* Esperar 
* Apagar el led
* Esperar

Para que este conjunto de pasos se ejecutan continuamente, anidamos los pasos en un bucle o ciclo, un bucle realiza la repetición de un conjunto de instrucciones infinitamente, hasta cumplir una condición o definiendo previamente un número de veces. 

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/3otWpAn18CkpDWrFtK/giphy.gif">
</p>

En la programación de microcontroladores es normal que el programa principal se repita infinitamente hasta que se resetee el programa o se desconecte el microcontrolador.

## Variables

Una variable es la manera de codificar, representar y almacenar un valor o un valor dentro de un programa y así facilitar su manipulación. Las variables son almacenadas en la memoria del microcontrolador. Para que Arduino consiga realizar las tareas que le asignamos necesita el procesamiento e interpretación de estos datos.  

```c_cpp
int a = 5;
```

Hagamos una abstracción.

Consideremos a las variables como los cajones de un armario, cada uno tiene una etiqueta describiendo el contenido, acompañado de un tipo que indicará el número de cajones necesarios para almacenar un contenido y dentro se encuentra el valor de la variable como el contenido del cajón.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh4.googleusercontent.com/rpgZvN9WWM1tdhsJQbRox19s3GXsIAazR4PmpUvPUy9rnSZBWHOKY1REjcIrGHzuhVY3CAa9bJjF3pTHRZH4CvEu0XMklxDdREuQPD48pFfzJk312afSMQ80yEmO3YUJbQdhnDI0">
</p>

## Tipos de dato en Arduino

Arduino considera los tipos de datos siguientes:

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/wqmiu2Qj6-1nmnHGMtO87Zp2CjAHToD2pgSeP7cjVnVR9_Ojtdy2-XV4ERdhHEqLBfaeNIHyC2VHHF0Fu8J8Xv-Vd_EpAxLNcjtab9sfFO8nv5X0BWCTY4nmaetwuROaiVY_9ZOW">
</p>

Entre los más importantes y usados tenemos:

* El tipo boolean que indica verdadero o falso.
* El tipo int para almacenar números enteros.
* El tipo float para números con decimales, no enteros 
* El tipo string que es una secuencia y agrupación de datos de tipo char. Se utiliza para almacenar cadenas de texto.
* y los array que es una colección de datos de un mismo tipo. 


## Array

Un array es una colección de variables de un mismo tipo, que comparten la misma etiqueta o nombre.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh5.googleusercontent.com/bF8Z53dRfZ5p0pFS_U40hPDiJj57UXWYOz9gM0zKb2RPuV-MDIMk2Dk3k8kyvsTM453KYHfiExCML3nE8kPgUD17EaS4rK2m9xksgpd0L_i63w0bJjAs8rYc78qWhiEIEJnLSAqu">
</p>

### Declaración
 
La sintaxis para declarar un array es simple solo agregamos corchetes al nombre de la variable, tener en cuenta que este array no posee un tamaño determinado. 


### Variable

```c_cpp
int Pin;
```
<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh3.googleusercontent.com/6pYIaQhHzRmFk1JANrNH2RFUE95f_97h3XAr9aNMDYoh-Vs7dAAD7jGQ4pTqcGOItTK7j4CDBK_8_3oyo6yvMZLCFjdt3dg8Me3EighgnMI4Fl5IBzcdqRFb_pdvQ6bu9oNl-jKd">
</p>

### Array

```c_cpp
int Pins[];
```
<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/GKkyspsltSUOxtsvbQvLS6cfVQZyKMlMfvpo7X8KqfgsOTtWgz1Klx2NfKR2DI4zJ7Lc2jwxiflkwG9Ol52c-8BYUDEa_YuuvKDOVwq2JKl3g8iahGDxeEjdBI4Kludnq-JTo23a">
</p>

Si queremos que este array tenga un número determinado de elementos colocamos tal numero dentro de los corchetes.

```c_cpp
int Pins[3];
```
<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/E2HcDh3B8m-yEePpwUjTcY0D_03J9BlZQGn9iKRjIPjIcEGC7H78B37aZDM44s-dbWEVnju3-j-1t_XqKsgKMBmMDmjnuqfIb6Q-9RkjrEifU5k3GtNufjXmv3rrVCnJbGlaJvCa">
</p>


Para agregar elementos en la declaración del array, los colocamos entre llaves separados por comas.

```c_cpp
int Pins[3] = {1,2,3};
```
<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh3.googleusercontent.com/_OhhYtATGBAK6e8HpkN-j2H3itQ0Jsk9xUY0KbxKnYmSR0UH2kD7VQXlZpsBJ38EC7OGqtmSNMWD4J1-lpPp_-PKogPheKuWEdF7j-jhp7kSMNSJeJziu0W_SNdlcBb-eS4-cSjx">
</p>


Para acceder a cada uno de los elementos del array. sólo hay que colocar el índice de este entre los corchetes, recordar que el primer índice del array es 0.

```c_cpp
Pins[índice];
```
<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh4.googleusercontent.com/3v3XlBFovdP_l5T3wZNBxaoBY_0RpBznOFsDBN23fdfL9Sqn6ANp0pvz2h9bbzt_Z_u5iRnGgFAo-qCVT--QoI082IOjGCXLSDZjbnrnDzLR7tFmN_feOy0wRQb2NMxLyU-EehHy">
</p>


## Funciones

Una función es un bloque de código que tiene un conjunto de instrucciones que realizan una tarea específica. Estas instrucciones son ejecutadas cuando la función es invocada dentro de un programa principal. 

Poseen la siguiente estructura

```c_cpp
type name (parámetros)
{
	Instrucción 1;
	Instrucción 2;
}
```

El tipo de dato es el valor que devolverá la función a un programa principal, por ejemplo 'int' se utilizará cuando la función devuelve un dato numérico de tipo entero.

Si la función no devuelve ningún valor entonces se colocará delante la palabra “void”, que significa “vacío”. 

Después se escribe el nombre de la función o etiqueta con el que se identifica y con el cual será invocada dentro del programa principal.

Entre paréntesis se escribirán, si es necesario, los parámetros que se deben pasar a la función. Un parámetro es información que se brinda a la función para que pueda ser procesada.

Los parámetros son declarados con el tipo de dato al que pertenecen y son separados con comas.

Todas las instrucciones pertenecientes a la función son declaradas dentro de dos corchetes que delimitan su alcance.

Si la función retorna un valor al programa principal, se utiliza la palabra clave return.
 
```c_cpp
int suma (int a, int b)
{
	return a+b;
}
```

Sintaxis básica de un programa en Arduino
La estructura básica de un programa en Arduino es bastante simple y se compone de un mínimo de dos partes. La de configuraciones y el programa principal.

La primera función es void setup() es la parte encargada de las configuraciones. Es la primera función a ejecutar al correr el programa en el microcontrolador, se ejecuta sólo una vez, y se utiliza para configurar o inicializar los pines en un modo de trabajo específico, de entrada o salida, además de la configuración de la comunicación y otras.

```c_cpp
void setup ()
{
	Configuración 1;
	Instrucción 1;
}
```

La segunda es void loop(), como mencionamos antes la repetición constante de un grupo de instrucciones es fundamental en la programación en microcontroladores. void loop()  contiene las instrucciones que se ejecutaran continuamente como, lectura de entradas, señales de salida, etc. Esta función es el núcleo de todos los programas de Arduino y la que realiza la mayor parte de las tareas.

```c_cpp
void loop ()
{
	Instrucción 2;
	Instrucción 3;
}
```

## Sintaxis

Algunos elementos de sintaxis a tener en cuenta:

### Llaves

Las llaves sirven para definir el inicio y el final de un bloque de instrucciones. Se utilizan para los bloques de programación setup(), loop(), funciones de usuario, etc.

```c_cpp
type function()
{
	instrucciones;
}
```

### Punto y coma

El punto y coma “;” se utiliza para separar instrucciones y así poder ser interpretadas y compiladas. Muchas veces olvidamos de colocarlos y esto nos dará error al momento de compilar el programa.

```c_cpp
int x = 13;
```

### Línea de comentarios

Una línea de comentario empieza con // y terminan con la siguiente línea de código, las línea de comentarios son ignoradas por el programa y no ocupan espacio en la memoria.

```c_cpp
// Esto es un comentario
```

Una línea de comentario se utiliza a menudo después de una instrucción, para proporcionar más información acerca de lo que hace ésta o para recordarla más adelante.

Con esto hemos finalizado el presente artículo, los espero en el siguiente para aprender más de  Arduino.
