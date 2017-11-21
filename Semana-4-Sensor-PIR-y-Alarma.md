
## SENSOR DE PRESENCIA 

Con bastante frecuencia necesitamos algún sistema de detectar la presencia de personas o animales en movimiento en un área dada. Es la base de cualquier sistema de detección de intrusos pero también se usan mucho en las escaleras comunitarias o aseos públicos para encender la luz en cuanto detecta el movimiento.

Todos los seres vivos desprenden calor y lo mismo ocurre con los automóviles y cualquier otra maquinaria, y ese calor se emite en forma de radiación infrarroja que podemos detectar con los dispositivos adecuados, como los sensores PIR.

<p align="center">
<img  src="https://lh4.googleusercontent.com/0zfMgtZ7svcKJ7dvwd0AAG159J87pYOGiklo82bcnh0qLMT8fl-FPRGc9fDL8r2UU3uxDEhue1sSOx5T4tXhdh9iAIx9zptLGPGEg6D926I2aI_G2iZOGPPsNBy6qFY2uX9a7pRH">
</p>

Estos sensores PIR pueden disparar directamente una alarma con una señal directamente, es decir que en su salida tendremos 5V si detecta la presencia, por ello lo utilizaremos como entrada digital.

En [Circuits.io](https://www.tinkercad.com/circuits) solo dejemos el arduino y el protoboard.

<p align="center">
<img  src="https://lh6.googleusercontent.com/pjPjwl0QBxQeWFLMGJ_vpIovsdjSAgBt26OwyfwXg86vh5ARHOCXR0lgTngO2bV7W3gpdy7WpY06550inOOpY9C_rLEmo-brV8K4y15QkcgRX4vYp1uwwJnQXAhJjAtgh7O8Xdq4">
</p>

En `+Components`, adicionamos un `PIR Sensor`

<p align="center">
<img src="https://lh3.googleusercontent.com/F89krSLokAMUpP_QdJGSnVYS4Pca042GekbMUI7OYHAqZ7U2pCIIYH7izcg-5ieLu3Eirc6oDCFNkDJoe4XkbATMu9IsH2KMoBvhMCJTPN9Sg_EsXDyWkfFDEk41mB_ThpND4yQK">
</p>

Lo ubicamos en la protoboard, unimos sus terminales power y ground a positivo y negativo respectivamente y el pin de señal a la entrada digital 2.

<p align="center">
<img src="https://lh4.googleusercontent.com/nT_mcksIFXZ3GtX3NvWFRT5ql2tTc8yTTRydpJ7TMiBBvG24-Lc_3ck6uZYPCTiYrCtBfFtSD5YojQSpd7qO7833-3Z_RAe_FNwL01XixvgjQBWWr8btVt2-BKnSMtVdB82xZljW">
</p>

Vamos a testear si realmente está detectando presencia, para eso usaremos un condicional, que encenderá el led 13  si detecta un voltaje de 5V en la entrada digital 2.

El código que vamos a usar es de una lectura analogica.

```cpp
int pir = 2; 
int led = 13; 
void setup(){
	pinMode(led,OUTPUT);
	pinMode(pir,INPUT);
}
void loop(){
	if(digitalRead(pir) == HIGH){
		digitalWrite(led,HIGH);
	}else {
		digitalWrite(led,LOW);
	}
}
```

En `Code Editor` ejecutamos la simulación con `Upload and Run` y movemos el indicador del sensor.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img src="https://github.com/NestorPlasencia/rm_images/blob/master/pir.gif">
</p>

Una forma de alertar que hay un intruso es mediante una alarma vamos a agregar un parlante piezoeléctrico.

En `+Components`, adicionamos un `Piezo`

<p align="center">
<img src="https://lh4.googleusercontent.com/A1i8PlE0XH0Lm0Jvk3rO360Dgb6JzHFW7byGzaRI2PMsWDbLX2lHb0lC_tCh5oa87WGxPVTWVcASbQHKSjRg4xUQbZ5YWwrjTN2oJQl86ba0Q6wOwFMI_dSCUINHCwa6tf9fhgg1">
</p>

Enlazamos uno de sus pines a negativo y el otro al pin digital 8.

<p align="center">
<img src="https://lh5.googleusercontent.com/Rvcbl79bedsaNqUT1LM8LqjEdu8If-bIAdpOVIw947CBC2Bf6i6J5Q4c_zAirnQOKtW2k0vhPigxjephQPSLs5oSFy3pLTXOt253nCrHxC9KTgvZcKfGeP3NaYtEFtxyRcxwmZ_4">
</p>

Arduino posee funciones específicas para usar los parlantes piezo eléctricos.

Para crear sonidos usamos la función tone cuya sintaxis es la siguiente:

`tone(pinsalida,frecuencia);`

Esta función lo que hace es intercambiar valores HIGH/LOW a la frecuencia deseada en el pin seleccionado hasta que la volvemos a llamar con otra frecuencia o le ordenamos que pare con esta función.

`noTone(pinsalida);`

Vamos a crear un función llamada alarma que emite un sonido para alertarnos de la presencia en el rango del sensor.
 
```cpp
void alarma(int pin, int freq) {
   tone(pin, freq);
   delay(100);
   noTone(pin);
}
```

En las configuraciones agregamos el parlante como una salida digital.

```cpp
int pir = 2; 
int led = 13;
int parlante = 8; 
void setup(){
	pinMode(led,OUTPUT);
	pinMode(parlante,OUTPUT);
	pinMode(pir,INPUT);
}
```

Y en void loop usaremos una estructura while, para que mientras detecte presencia haga sonar la alarma.

```cpp
void loop(){
	while(digitalRead(pir) == HIGH){
		alarma(parlante,300);
	}
}
```

En `Code Editor` ejecutamos la simulación con `Upload and Run` y movemos el indicador del sensor.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img src="https://github.com/NestorPlasencia/rm_images/blob/master/piralarma.gif">
</p>






