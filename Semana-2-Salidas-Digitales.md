# Salidas Digitales

Vayamos a  Circuits.io, creamos un nuevo circuito, agregamos nuevamente el  `Arduino Uno R3 `  en   `+Components`, adicionamos esta vez una `Breadboard Small`.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh3.googleusercontent.com/nGLpDxdr3g1eTOPY6wrcEHQe3puCgF05HT2LcAIn-c6Y9_Y6vC9th8EqINO0k_vLSrz605ASCoI2spf5W1DCQw0Wx031w8zvTx7vqcTitnYQKiTnsPus3xvkPGZ5DyeKt1tOpVWQ">
</p>

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh4.googleusercontent.com/tTonXcrIQhPTGj44P8dQRZci0gI-l0L725VXwBeZf1LYkHeV0Z1PspCMBooMCQfLMRkMVMIDFZ_dtXfZPNcXoQ8h7SImwWvY3O76IAUWNmKFZHseUH-B4L4TBlb5GxEVmzCSm7zS4vrkMnFWyQ">
</p>

## Protoboard

El Breadboard o protoboard es una placa usada para implementar prototipos de circuitos electrónicos sin la necesidad de soldarlos. 

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh4.googleusercontent.com/aO0GhIto3YJMyYXDfWOCF_RvBBT2_PpwjQghM71YoD3WKY57vlJ6qq4GXoVsR9fzDBvzoDZoT9Xef8Naz9uLz0834d4bp6aiWTOLT9bA7hg_x7BGHGgqs3LpTGVAncCiX2oLqB_smmqgvmVXZA">
</p>

La principal característica para su utilización son las conexiones internas. Si bien tiene muchos agujeros, estos están conectados internamente de la siguiente forma.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh4.googleusercontent.com/ej5GPf-fTbj_kEp1rUOSXBkgxEDjh_AeeMFQbmfCQtJ1yUH252_YnwKXFD9u026h778qCjLAwggYvVYJSIpPGJXKXYdo0QM_YFAWaZXKjw3MOEfgCTtw9MFkD0FZtfQOb813hSIS">
</p>

Posee 4 líneas laterales que se usan principalmente para la alimentación, positivo y negativo; y las columnas de 5 puntos, divididas en dos filas.

Para unir un led y un resistor normalmente tendríamos que soldar o unir los terminales de estos componentes.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh4.googleusercontent.com/uO1HmkQpa3OAjhUj7l_rXakjM-hwUm1WsLVe7EI1OoeyVTZbSt1Zko6y9Zyzzxd6rXFdiaEzO00vg3XqXXoRXk2qqMRFAcjt5sm_Qb3hMnykvV-Rymxg3Fi0hI5WfAOSHvvbVjZC">
</p>

Con el protoboard simplemente tenemos que insertar ambas terminales, una de cada componente en dos agujeros que compartan conexión interna.


<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh3.googleusercontent.com/ZEzCl_OHpNxOePfGqgD9ogS9p4a9q1lRd_g4pcXVQSJ5v3ubxeo6SlptSjiOvIbqfx0sOv1pE93g5vz3MkRvf-HMdyrvOFfHyiVmZTQJT6tFyPXYP55h723XF5X-KZg2P8kYWJ1X">
</p>

Con estos conceptos ahora sí vayamos a crear el circuito.

## Conexiones en Portoboard

En `+Components` agregamos un `LED y un Resistor`


<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh6.googleusercontent.com/wJaTflz7QY-WDbU0mk1rDDiaHdPEhs0DEyZhZMaBJXloy5NtwRXzBJvpj_brOOjZ2_1hyd3PB1B3mEqYRo6f6z_sMa8hEVgwy3rGHU593zCQKq4DWfyrYWZzDyuHRhAysvfNCzdM">
</p>

Y los ubicamos en la protoboard de tal forma que el ánodo del LED está conectado a un polo de la resistencia.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh3.googleusercontent.com/T8UL0TsM6moPXMp5yUOpsFKL1T2h97d43Q1IMFyinmXBms2NaZcC1PIC4sCVwfZOGIe5QtGdpP88tsLnY1fNpHXX48teP3AvwaatuoiKi8srp3OWegSixSQkeOD3JwvOeo1bme40">
</p>
Nota el detalle que esta resistencia tiene el valor de 10 kohm haciendo click sobre ella podremos cambiarle el valor a 220 ohm.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh4.googleusercontent.com/FQiTKN0-Eg9g9XybTR4dxBt9YKRQA8EfYBbS-ahr9CgR4X2l68DxK_yh55_BLesswzwBMTdqHPxQM2q9slRj6ikLy-ADJKJPHfq9QeaRV4YekYyj8Rhpepiu5yTqGbL8ZTI05Jj3">
</p>

Alimentamos las bandas inferiores con los pines de alimentación de Arduino, recordemos que el color rojo nos representa al voltaje de 5V y el negro a la tierra o 0V
  

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh3.googleusercontent.com/zK--aOGyD0h2qRoj3pbqRV5g6RPoswAPO9s6fNlI-5ntClf_9SZPNh8xC4TVhXstExn__QlpSGzMNWYCFmrhlTOif9pBw45cEgCCZVdoTkYQQ_H7Jcjs0tRIcwdeOhm5G4IOrpuT">
</p>

Para completar el circuito conectamos el cátodo del LED a la banda inferior negativa y el resistor al pin 13, de los pines digitales de Arduino; utilizaremos el color verde para referencia a una salida digital.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh5.googleusercontent.com/K7jq-OBICBI2sR8RAWD9HxyxF8sl6e3L1Vaglvq06wykIFwYsBgn443WTw2QPdTXRyc_B-c5h6snLFmalyEiTnhw-AKu5fHRnuDxPW5CneZX1kAAxILMfi_h19BIYm6XoCVUANsk">
</p>

Con esto tenemos el circuito completamente cerrado.

## Ejecucion en pin digital 13

En `Code Editor` sin modificar el código de nuestro proyecto anterior ejecutamos la simulación con `Upload and Run`.

```cpp
void setup() {
	pinMode(13,OUTPUT);
}
void loop() {
	digitalWrite(13,HIGH);
	delay(300);
	digitalWrite(13,LOW);
	delay(300); 
}
```

Ahora tenemos que tanto el LED de Arduino como el que conectamos al protoboard en el pin 13 están parpadeando simultáneamente.
<p style="max-width: 740px; max-height: 380px" align="center">
	<img   src="https://github.com/NestorPlasencia/rm_images/blob/master/salidadigital13.gif">
</p>

## Ejecucion en pin digital diferente al 13

Recordemos que el pin 13 posee una conexión directa al led de Arduino.

No solo el pin 13 puede realizar esta función, tenemos 11 pines disponibles para esto, del 13 al 2, si te preguntas porque el 0 y 1 no están disponibles, pues te comento que estos pines son especiales, pues están reservados para la comunicación por ello llevan grabado un Tx de Transmisor y un Rx de Registrador, así que es recomendable no usarlos.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh6.googleusercontent.com/Wt-aE2WDGU6IlRlp6Absue_Jn2wv-aJjXF5-Mc95G3qdGQpnJoCo6WT7HuM6LfGE0868U8SeUifjja7N81azbhkFQkW7q68RrrYPmPUK6o4rupo6ucQxdMfDuXDxRXLZu9iSkp6v">
</p>
Asegúrate de detener la simulación, y cambiemos la conexión por un pin que tu escojas del 2 al 12, yo usare el 11.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img  width="900px" src="https://lh5.googleusercontent.com/y5v-NDtLsmqgsvoRqoUdncfR-FPPEU3pr0Wj_Q6S3jn6pVekljIfCTuWBw4-OFkGkCPN83e-uYcz7ODrm5rIT1NpirhEJMacdAekp3yMCoZGLq016jZiuH4hux3rWI4-zPWLSu6J">
</p>

El código creamos una variable de tipo entero llamada led a la cual le asignaremos el número que escogiste, esta variable tiene que ir mucho antes de la función `void setup(){}`

```cpp
int led = 11;
```

Ahora cambiemos en todo el código donde vaya el pin 13 por la variable led.

```cpp
int led = 11;
void setup() {
 pinMode(led,OUTPUT);
}
void loop() {
 digitalWrite(led,HIGH);
 delay(300);
 digitalWrite(led,LOW);
 delay(300); 
}
```

En `Code Editor` ejecutamos la simulación con `Upload and Run`.

<p style="max-width: 740px; max-height: 380px" align="center">
	<img   src="https://github.com/NestorPlasencia/rm_images/blob/master/salidadigital11.gif">
</p>

Apreciamos que ahora solo enciende el led del protoboard, ya que pasamos de usar el pin 13 por otro de los pines digitales.
