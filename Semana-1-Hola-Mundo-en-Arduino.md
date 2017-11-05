# Hola Mundo en Arduino

Ahora vamos a ver el hola mundo de la programacion en arduino.

Si no tienes una tarjeta no te preocupes, vamos a utilizar un simulador web llamado, [Circuits.io](https://www.tinkercad.com/circuits) de la plataforma thinkercad.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://www.tinkercad.com/img/electronics/overview.gif">
</p>

Lo primero que tienes que hacer es crearte una cuenta.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  height="300px" src="https://lh3.googleusercontent.com/bl69Ayc5pfywc23j-nP_Rp4zGRjDlFoTQc8catI30wlSIl4IdCFvh20a3xv2hafPeLX-hh0j0ZldECkSRq9-VLWQx7J7UCCV7r4bi0nxLP6gMrp5cg4pTcbHU5v04ij5GsJGGVAk">
</p>

En la parte lateral se encuentra la pestaña de `Circuits` damos click en ella y vamos a `Create New Circuit`

<p style="max-width: 740px; max-height: 380px" align="center">
  <img   height="300px" src="https://lh6.googleusercontent.com/LKxw61Wn5hRx_4o5x14zinndUStgM4Lnhh3hVoklOYtVNWo1cf9pyy-9nCJUQwzn4VNZJWVKWtJirSMUBKrILsl_VnYeJa7AR6-jK8dkk8N2y6NT5_zkev5Irlb6xDJ5z4uzrL-0">
</p>

Ahora vamos a Insertar componentes en la parte superior se encuentra el boton `+Components`

Como vemos en la parte inferior, este simulador posee una gran variedad de componentes electrónicos, como Leds, baterías, resistencias, etc,

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh3.googleusercontent.com/LGR0Q4pKUd9XXAwZekj515RlRfIIofq0iiKFy58jGFbp_dhtcy_odAZ1e1M0j4X1hO79ArW6_9DuG0Fwe_QWqxEvW8aAqM1SUieAON4FmzLTRHzdO9HGRCIdvnKhkrMx3kZOnoA3VJQfTUDclA">
</p>
 
Por ahora solo incluiremos un `Arduino UNO R3`. Da click al componente y arrastralo a la pantalla central.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh3.googleusercontent.com/KfKcb9rihJDwPrYAx6ZykFdZn0TIG9QGV1hGEQVVmNbsqHCYcDmX4vezrLh1UaGOQG6lk318Z_RgdHnSliHu2HwQ9ftSkQoD5B0ZnA2eKVIqRcB6POPC_yzHD1lRB3vpX8cK8-rI">
</p>

Abrimos el editor de código con el boton de la parte superior `Code Editor`, aquí veremos dos formas de programar por bloques y con código.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh3.googleusercontent.com/eFvnNzlmRGbrNr4DLEbeJE7f02aPmrwBNvPDwN7_7IpRbMxp5glcJMrHwRd_fc793gciBOVeFh0DKxDgNtWd77aVOll9tBmQLCcigjMAIqjKPnZFpdAHB-leRiK0mCYxsNInNy2Q">
</p>

Damos click en el botón `block` para eliminar esa sección y eliminamos el código inicial para incluir el nuestro propio código.

El hola mundo de Arduino consiste en hacer parpadear un led indefinidamente. 


## Configuración 

Iniciamos con la función `void setup(){}`, para las configuraciones iniciales necesarias

Incluimos aquí la función `pinMode()`, que configura un pin tanto si es una salida o entrada, esta 
función posee dos parámetros : 

* Primero el número de pin de arduino que utilizaremos
* Y segundo la función que cumplirá. Entrada o Salida

En el ejemplo utilizaremos el pin 13  como salida, y la palabra reservada OUTPUT para salida.

```cpp
void setup() {
	pinMode(13,OUTPUT);
}
```

La razón por la que se escoge el pin 13, es que este pin está conectado a un LED dentro de la misma tarjeta. Este led fue diseñado para hacer este test de una forma más rápida y sencilla.

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://lh6.googleusercontent.com/3BWObvuKH8lb00kU0kyAQKEY-gvHym5By-W5S_iB52-nRXeQWXTaM8Bu5ACEBv5jOpXASYtG6lQ4Tzo2YmX82kfAGkvoo25WJ0QC_W-4J3EdZmt0LgJpAXIGBQjIkZLCshFn90aq">
</p>

En la función `void loop(){}` programaremos la secuencia de parpadeo.

## Enceder el led:

Utilizamos la función `digitalWrite()`, esta función posee dos parámetros: 

* El primero es el pin de Arduino que utilizaremos.
* Y segundo el estado, que puede ser encendido o apagado.

Utilizamos la palabra reservada HIGH que define el estado encendido.

```cpp
digitalWrite(13,HIGH);
```

## Espera:

Ahora deberemos esperar un tiempo de espera, para ello utilizaremos la función `delay()`, que tiene como único parámetro el tiempo en milisegundos de retardo que deseamos; en este caso 300 milisegundos.

```cpp
delay(300);
```

## Apagar el LED

Utilizamos nuevamente la función digitalWrite(), pero en esta ocasión utilizamos la palabra reservada LOW que define al estado apagado.

```cpp
digitalWrite(13,LOW);
```

y Esperamos nuevamente un tiempo de retardo.

```cpp
delay(300);
```

Lo que deseamos es que esta sucesión de declaraciones se repita indefinidamente, por ello incluimos estas 4 declaraciones están incluidas en la función `void loop(){}`, que como ya mencionamos anteriormente produce un bucle infinito.

```cpp
void loop() {
	digitalWrite(13,HIGH);
	delay(300);
	digitalWrite(13,LOW);
	delay(300); 
}
```

El resumen del algoritmo lo veremos mejor en la siguiente animación

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  width="900px" src="https://github.com/NestorPlasencia/rm_images/blob/master/holamundoarduino.gif">
</p>

Copiamos y pegamos el código del hola mundo y procedemos a iniciar la simulación con el boton `Upload and Run`, 

<p style="max-width: 740px; max-height: 380px" align="center">
  <img  src="https://media.giphy.com/media/3ohBV4yL6LofZsHtgA/giphy.gif">
</p>

Como observamos el LED realiza un parpadeo con una frecuencia de 600 milisegundos.

Para compartir en la parte superior derecha encontramos el botón `SHARE`, en `Invite People` generara un link que deberás compartir para cumplir con el primer reto.
