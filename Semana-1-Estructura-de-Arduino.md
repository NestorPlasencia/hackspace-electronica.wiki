# Estructura de Arduino

Hola nuevamente, Hoy vamos a conocer las partes que conforman nuestra tarjeta Arduino. 

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/d8QRb5VdElva9MiQBA-RuvRl--lbqPilub4-mU8-6D6dP9_J7EeNw-NYNDuqorMnmZK4pU10b4RrtKfjvE-DkGjUhPM_1YfipJSJ1DEIUUnbuI7i9KUOMZrJtNDOap7blythjo_b">
</p>

Pero antes conozcamos algunos conceptos de los sistemas controlados por microcontroladores.

## Entradas y Sensores:

Las entradas son señales que brindan información a un centro de procesamiento. Como por ejemplo un mouse o un teclado son entradas o inputs de un ordenador. Arduino utiliza como entradas a los sensores.

Los sensores toman del mundo físico señales como 

* Temperatura 
* Luz 
* Distancia 
* Presencia, entre otras. 

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh5.googleusercontent.com/2fFzDh1YAM0Rr7LQ3mgG5XVAhzfPx9Y6lNsMvBgSmw2YYkcQD1EgAGaxVtsLEthe_xJ3pmYhR4rZDj1PqAxJqI_1YDbW34j_H7yg_Lol8awfxuYiTfhweGhif0ezPgSvqO4FZejG">
</p>

Y las convierten en señales de corriente o voltaje que pueden ser interpretadas y procesadas por Arduino y otros microcontroladores.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh4.googleusercontent.com/Kzhau8IqXMWKm53Kavw5I1qlA1_8aOmDSEIERukl1KyUfxtVvlaKELoI7e_xquS4tzXdB03kkN1TdOkMJ5Jgru1Ip3zhLn3WfLZPfGRn_o9e45NLHW6entbasTi39J9fBlxlhMsR">
</p>

Existen otros componentes que ingresan información al microcontrolador, pero que no son necesariamente sensores, por ejemplo 

* Un botón que ingresa un valor binario 
* Un potenciómetro que ingresa múltiples valores en un rango 
* O un teclado numérico que ingresa valores personalizados

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh4.googleusercontent.com/YoSM2P8r-XL5J9RTRBT7-x443n7y6sERp49v_Ag-ZQUi4c7SfMzSrhEw3GoGCMQpM6PIS_YrlHO_uCENyUh9VjQuEzOdIdmtJwab4cpvj2V4myH25koNLlqgOxKZft7Ymfo8Yr0u">
</p>

## Salidas y Actuadores:

Las salidas son señales que provienen de un centro de procesamiento. Como por ejemplo un monitor o un parlante son salidas o outputs de un ordenador. Arduino utiliza como salidas a los actuadores.

Los actuadores convierten las señales de corriente o voltaje en señales físicamente útiles como: 

* La Luz de un led 
* Los mensajes en un display  
* El giro y movimiento de un motor 
* y los sonidos en un parlante.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/FJnTKvD9yuminsLhXIEW1IlWoFM9fyGtGNbS4JnLvWauzbqQSQXo7HUZsnLNx9MHFBkSwSrxtOJJdmvs8nZpR5PUoFpDwxf4fMvdDHLquJV3mwllr_E63vbWJwpvsKEHHq0HeheS">
</p>

## Microcontrolador:

Son circuitos electrónicos que sirven para manipular, interpretar y transformar las señales de voltaje y corriente provenientes de los sensores o entradas, procesar esta información para tomar las decisiones y generar acciones en los actuadores o salidas.

Arduino puede tomar información del entorno a través de sus entradas, para esto posee toda una gama de sensores, y puede afectar aquello que le rodea controlando luces, motores y otros actuadores.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh3.googleusercontent.com/emIeQXSTRga53rePo-DBgf6q7xsNgMNrMk1C5h4vybVn2WZAbXgcuz0PLIjwIrB1ArMooxXZyCTTMfO1MuTCpZzUTrLNLZst_vMrdGpiaHgo2IkgnCkoFpezollxFrsjsANqWN-E">
</p>

El microcontrolador en la tarjeta Arduino es el Atmega328p. Cuando un proyecto ha sido prototipado, en la implementación se puede solo utilizar el microcontrolador sin necesidad de utilizar toda la tarjeta Arduino, permitiendo su reutilización.

## Señales electrónicas 

En electrónica se trabaja con variables que se toman en forma de voltaje o corriente, éstas se pueden denominar señales electrónicas.

Las señales pueden ser de dos tipos:
 
### Variables digitales

Las variables digitales también llamadas variables discretas. Se caracterizan por tener dos estados diferenciados, es por esto que se suele llamarlas variables binarias. Un ejemplo son las transmisiones de datos a través de un cable de red. 

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/xT4ApnfBD4CrlXpCi4/giphy.gif">
</p>

### Variables Analógicas

Son aquellas que pueden tomar un número infinito de valores comprendidos entre dos límites. La mayoría de los fenómenos de la vida real son señales de este tipo.(el sonido, la temperatura, la voz) Un ejemplo de una variable analógica es el información enviada a un altavoz.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/3o6EQiepq6UL3R8pxK/giphy.gif">
</p>

## Estructura de Arduino

Ahora que tenemos los conceptos de entrada y salida, y la diferencia entre señal analogica y digital, veamos como esta estructurada la tarjeta Arduino UNO

* El botón de reset, reinicia nuestra tarjeta para empezar a correr el programa nuevamente.
* El puerto USB, comunica la tarjeta con el computador para compilar el programa en el microcontrolador
* La fuente de alimentación, alimenta con energía a nuestra tarjeta cuando esté desconectada del computador. 
* Los pines Digitales funcionan tanto como salidas y entradas digitales,
* Un pin es un punto de conexión entre el microcontrolador y su entorno, los pines digitales reciben o envían voltajes de 5 o 0 voltios únicamente.
* El controlador, es el núcleo de la tarjeta, aquí se procesa toda la información.
* Las entradas analogicas, sirven unicamente como entradas de una variable analógica.
* Por último los pines de energía que tienen salidas de 5V y 3.3V, así como pines de tierras o GND.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/d8QRb5VdElva9MiQBA-RuvRl--lbqPilub4-mU8-6D6dP9_J7EeNw-NYNDuqorMnmZK4pU10b4RrtKfjvE-DkGjUhPM_1YfipJSJ1DEIUUnbuI7i9KUOMZrJtNDOap7blythjo_b">
</p>

Con esto hemos finalizado el presente artículo, los espero en el siguiente para aprender más de Arduino.


