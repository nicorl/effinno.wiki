Una pantalla LCD son dispositivos diseñados para mostrar información en forma gráfica. LCD significa Liquid Crystal Display (Display de cristal líquido). La mayoría de las pantallas LCD vienen unidas a una placa de circuito y poseen pines de entrada/salida de datos. Como se podrán imaginar, Arduino es capaz de utilizar las pantallas LCD para desplegar datos.

![Pines LCD1](https://github.com/nicorl/effinno/blob/master/imagenes/Wiki/LCD/pines-lcd.png)

![Pines LCD2](https://github.com/nicorl/effinno/blob/master/imagenes/Wiki/LCD/pines-lcd-2.png)


Estas pantallas constan de 16 pines. De izquierda a derecha, sus usos son los siguientes:

Pin 1 – VSS o GND

Pin 2 – VDD o alimentación (+5V)

Pin 3 – Voltaje de contraste. Se conecta a un potenciómetro.

Pin 4 – Selección de registro. Aquí se selecciona el dispositivo para su uso.

Pin 5 – Lectura/Escritura. Dependiendo del estado (HIGH o LOW), se podrá escribir o leer datos     en el LCD

Pin 6 – Enable. Es el pin que habilita o deshabilita el LCD.

Pin 7 hasta Pin 14 – Son los pines de datos por donde se envía o recibe información.

Pin 15 – El ánodo del LED de iluminación de fondo (+5v).

Pin 16 – El cátodo del LED de iluminación de fondo (GND).

**Potenciómetro de 10 K de 3 patas** 

La de la derecha se conecta a 5V en la placa Arduino. La pata de la izquierda se conecta en el GND de Arduino. La pata del centro se conecta al tercer pin en el LCD (Voltaje de contraste).

#### Procedimiento

Se conecta el pin 1 el LCD al GND de Arduino.

El pin 2 del LCD va a 5V en Arduino.

El pin 4 va al pin 12 de Arduino.

El pin 5 se conecta a GND.

El pin 6 del LCD va al pin 11 en Arduino.

Los pines 7, 8, 9 y 10 del LCD no se conectan.

Los pines 11, 12, 13 y 14 del LCD se conectan en el 5, 4, 3 y 2 del Arduino, respectivamente.

El pin 15 se conecta en 5V y el pin 16 se conecta en GND.

Una vez hecho esto, nos dirigimos a Arduino IDE. Vamos al menú Archivo/Ejemplos/LiquidCrystal/HelloWorld.

