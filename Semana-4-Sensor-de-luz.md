Como ya recordarás en la primera semana hablamos de que las entradas por naturaleza son los sensores, pero por facilidad de uso hemos estado usando un botón o un potenciómetro. Ahora vamos a conocer el uso de algunos sensores. 

## FOTORESISTOR (LDR : Light Dependent Resistor)

<p align="center">
	<img  src="https://lh4.googleusercontent.com/paplu-emTFyiuED2OzHWBed5PGi7X2JFWy5e2xanKt0VfF0mRpefqPzYNCoapnfV3mTi7X--GkyzxI0gw4iVT-AdDdYEtsiAercQ3Jb7n2Qh01BAWcfbEQGUqbLujJ7R8qFZ2YEN">
</p>

El LDR (Light Dependent Resistor) o fotorresistencia es una resistencia que varía su resistencia en función de la luz que incide sobre su superficie. Cuanto mayor sea la intensidad de la luz que incide en la superficie del LDR menor será su resistencia y cuanto menos luz incide mayor será su resistencia.

<p align="center">
	<img  src="https://lh5.googleusercontent.com/4slpUAoX9c9OALU7UIRYVt5PNP26R0tsxknEjl1SIMwwvyIMF5Td5mfWCDGEpHuMyQte9jdR6kqHY111iYqbBTPRV229oY58OIdrpW4zc2RGFpL67oNym3V2ajvVLDDhCy5l9Vle">
</p>

Los valores típicos de resistencia  varían entre 1 MΩ, o más, en la oscuridad y 100 Ω con luz brillante.

Las entradas analógicas de Arduino sirven para medir voltajes entre 0 y 5V, pero no pueden medir la resistencia del LDR. Para poder medir la cantidad de luz usando un LDR necesitamos convertir su resistencia a un voltaje que medir con Arduino.

El circuito más sencillo para ello es el divisor de voltaje.

<p align="center">
	<img  src="https://lh6.googleusercontent.com/oCQNj6ohzEpQYD1FPK0J9IPz_5VPL_2I-7ySowDrmJUKimKuSr4wZ-jK6GXnwoDmj9Y0pcI8BVVBDlqOs_c12oFA3OY-TfrmgOAnMrwJ_lEV4dl5Iul8yzPB1sDMZndQfRBOUeFY">
</p>

Este circuito consiste en dos resistencias conectadas en serie, a las que se aplica un voltaje en sus extremos, Vin. Al conducirse corriente a través de estas dos resistencias, se produce un voltaje en el punto donde se unen, Vout, cuyo valor puede determinarse con la fórmula:

<p align="center">
	<img  src="https://lh4.googleusercontent.com/BAKOBh4ru8F8UWim9lKg89vm41BqODOA80Qc6ThtTZerkydYl4yt3JyV-Ml9Aso8JZa8DxvaBD3dta-Tig1yyd9PdYeDndHJoXiltjOWlxPOyfsaPbo5gaGkEmgWk9MNaKAfdjE1">
</p>

En nuestro caso con el sensor LDR, construiremos un divisor de tensión donde R1 es nuestro propio LDR, y R2 es una resistencia que seleccionamos nosotros, de preferencia de alto ohmiaje.

<p align="center">
	<img  src="https://lh5.googleusercontent.com/VS9_yOBqjQt2DPWf0EWqIRSCObTaXqmusfX7RYkyXBhRump8HsSdzl26aiszDpHZWm2_0ylBay4e4L5uBAzj3FkOKrRPk5smV6GKSX0CQPdjCHWY_UXfwkBwngxt6d215ufGTxFy">
</p>

A este circuito le aplicamos los 5V de nuestro Arduino en Vin, generando un voltaje en Vout que podemos leer con sus entradas analógicas. Al variar la resistencia del LDR, también lo hace el voltaje Vout que recoge nuestro Arduino, y de esta forma podemos detectar la cantidad de luz que hay en el ambiente.

En  [Circuits.io](https://www.tinkercad.com/circuits) solo dejemos el arduino y el protoboard.

<p align="center">
	<img  src="https://lh6.googleusercontent.com/g0qGJXUB_ZLwXfNmOngO9q95ZgPLVEerYuzn9KNucvpIB5m9QCDqiz-UrnIE4cyDqiEuzBsgR0HE2Q0d4OYBszUsE18bzDJX9AR07EjKV96N6w6h6odiPBb9Zf8koFpH6toeskZM">
</p>

En   `+Components`, adicionamos un `Photoresistor (LDR)` además de un `Resistor` 


<p align="center">
	<img  src="https://lh5.googleusercontent.com/JL73uXxg66GZRgLf2kAFiD0Y6FGeh_uKVR3IfR7nYZj4-SkyzsstxxRTod2pT9xGQMHr_jxFQf6EH6fsyJwMR2N3MCq9cAcysSd44sO-LdA3Kb9DXJpEv2iOdMZQsvcSHf_Azmhv">
</p>

Los ubicamos en protoboard en serie, unimos el pin sobrante del fotoresistor a positivo y el pin sobrante del resistor a negativo. La unión entre los componentes la unimos a la entrada analogica A0.

<p align="center">
	<img  src="https://lh5.googleusercontent.com/UHByBpTuZskskN1vwx-CLTi65hUuAu-IM_tX3wKtvs5VzCDLNqJ6G1HWqkVx7bgqazdTLrgunDMcQ360V-AgqLOpIvNU022L_W2meX4GxGN34O_sCetMxo9FBSgktFeoBVT_WeE3">
</p>

A la resistencia le cambiamos el valor a 4.7 kOhm

<p align="center">
	<img  src="https://lh6.googleusercontent.com/EbXz8IrUNDgNOUTfULCqvaurbhi3ISkELndNeomnSrWo3N7T23NHAz4jw4ij4aPoz403iFqD8rA20FFehj6r5fIgDuMqvstJE5zG7PptA96STWKSE3KXIzkZe-Dew0dcxRme5tgu">
</p>

El código que vamos a usar es de una lectura analogica.

```cpp
int ldr = 0; 
int valor= 0; 
void setup(){

}
void loop(){
	valor = analogRead(ldr);	
}
```

Hasta este punto ya tenemos el valor de la lectura analogica, pero no tenemos una forma de visualizarlo. Por ello vamos a utilizar la consola serial para visualizar la información, para lograr esto agregamos en void setup la configuración del puerto serial. `Serial.begin(9600);` (el número 9600 es la velocidad de transmisión su unidad son los baudios) y para visualizar el valor obtenido agregamos `Serial.println(valor);`

```cpp
int ldr = 0; 
int valor= 0; 
void setup(){
	Serial.begin(9600);
}
void loop(){
	valor = analogRead(ldr);
	Serial.println(valor);	
}
```

En `Code Editor` en la parte derecha encontrarás un botón `Serial Monitor` activalo, esto nos mostrara los valores obtenido en la entrada analogica.

En `Code Editor` ejecutamos la simulación con `Upload and Run` y movemos el indicador del sensor para ver los valores en el monitor serial.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img src="https://github.com/NestorPlasencia/rm_images/blob/master/serialmonitor.gif">
</p>

Como vemos obtenemos un valor de 26 cuando está oscuro y un valor de 923 cuando está totalmente iluminado.

Ahora en  `+Components`, adicionamos un `LED` y un `Resistor` de 220.

<p align="center">
	<img  src="https://lh3.googleusercontent.com/r6o1CiXoJzHCDSSGgMgSwfULRpjcRH-euB0RMMuoIA8lxo0Wfr_q0cJGJf-_uaLfBT8AvSHoXsMVygskAJ0OOtQfcEAWd4qYuGvGXU9BTz2STtz_wsZaVECD-M2UO7AGZvQ01PuX">
</p>

Los conectamos como una salida digital.

<p align="center">
	<img  src="https://lh3.googleusercontent.com/fS0Zc4slQN5lVb3lXsLDXep0Wam1kJAHsbCjxad8QmnOHMBn7j_bKn3LGU6zflDlXBHRqssRdwvM5b_h2Pi7bvv3FnLKpa2ffyX4uLUGPmnh5f61nAoKaYl4-kzzg1KNZqaKjWh8">
</p>

El código agregamos las configuraciones necesarias para el led.

```cpp
int ldr = 0; 
int valor = 0;
int led = 9;
void setup(){
	Serial.begin(9600);
	pinMode(led,OUTPUT);
}
```

Agregamos una sentencia condicional de que si el ambiente esta oscuro (valor inferior a 800) encienda el led.


```cpp
void loop(){
	valor = analogRead(ldr);
	Serial.println(valor);	
	if(valor < 800){
		digitalWrite(led,HIGH)
	}else{
		digitalWrite(led,LOW);
	}
}
```

En `Code Editor` ejecutamos la simulación con `Upload and Run` y movemos el indicador del sensor.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img src="https://github.com/NestorPlasencia/rm_images/blob/master/ledoscuridad.gif">
</p>











