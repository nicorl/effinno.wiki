# Estructura

## setup
```
void setup() {
}
```
## loop
```
void loop() {
}
```

## Variables

1. byte
2. int
3. long
4. float
5. array

## Funciones

```
tipodedato Funcion(parametro) {
}
```

## Constantes
1. True / False
2. High / Low
3. Input / Output

## Control de flujo 
1. If - else
```javascript
if (condition1)
{
  // do Thing A
}
else if (condition2)
{
  // do Thing B
}
else
{
  // do Thing C
}
```
2. For
3. While
4. Do ... While

## E/S Digitales
1. pinMode(pin, mode)
Función que se utiliza en setup() para configurar los pines (INPUT u OUTPUT).
Los pines de Arduino funcionan por defecto como entradas.

2. digitalRead(pin)
Función para leer un valor (HIGH o LOW) desde un pin digital concreto.

3. digitalWrite(pin, value)
Imprime a un pin digital un valor (HIGH o LOW).

## E/S Analógicas
1. analogRead(pin)
Lee el valor con una resolución de 10 bits. El resultante es un valor entero de 0 a 1023.
Los pines analógicos no necesitan declararse previamente como INPUT u OUTPUT.

2. analogWrite(pin, value)
Escribe un valor pseudo-analógico utilizando modulación por ancho de pulso (PWM) en un pin de salida marcado como PWM. Un valor 0 genera 0V en el pin especificado, y 255 genera 5V.

## Funciones útiles
* delay(ms)
Pausa de tiempo (máximo 1000, mínimo 1). 

* millis()
Devuelve la cantidad de milisegundos que lleva la placa Arduino ejecutando el programa actual.

* max(x,y) y min(x,y)
Devuelve el valor máximo o mínimo entre x e y.

* random(x,y)
Devuelve un valor aleatorio entre x e y.

* Serial.begin(rate)
Abre un puerto serie y especifica la velocidad de transmisión. Velocidad típica 9600.

* Serial.print(data, data type)
Imprime datos vía puerto serie.

* Serial.println(data)
Imprime datos vía puerto serie seguido de un retorno de línea. Similar a Serial.print.

* Serial.read() 
Captura un byte desde el puerto serie. Si no hay carácter, devuelve -1.

* Serial.available()
Devuelve el número de carácteres disponibles para leer desde el puerto serie.


