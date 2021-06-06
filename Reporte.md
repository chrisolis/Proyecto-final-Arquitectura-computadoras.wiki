# Código a ejecutar por parte del Arduino

Este reporte no entra en la descripción especifica de cada línea dado a los comentarios con los que ya vienen los códigos cargados. Este reporte sirve como un resumen general de las soluciones implementadas para cada uno de los incisos que se especificaron en el apartado de Canvas.

El código de Arduino bajo el nombre proyecto.ino se encarga del primer punto. Este establece que se deben medir 3 variables físicas diferentes. Las variables que decidimos medir fueron la distancia, luz y temperatura.

En general el código de Arduino recibe los valores de los sensores, agrega caracteres a dichos valores con el fin de diferenciarlos por parte de la Raspberry, manda dichos valores junto con los caracteres como mensajes enviados por la comunicación serial. Esto lo realiza cada segundo. Existe un contador que sube uno en valor al pasar cada segundo. Al llegar a un valor de 10 (indicando que pasaron 10 segundos) se envía un carácter que le indica a la Raspberry que pasaron los 10 segundo, con el fin de que esta mande los datos a Wia y realice otras acciones. 

Para esto empezamos el código por lo que es la importación de la librería con la cual controlamos el sensor de temperatura, declaramos los pines de control del sensor de distancia, las variables para el envío de mensajes, las variables para los cálculos relacionados con la distancia y la luz; Los caracteres con los que la Raspberry diferencia los valores que se mandan por la comunicación serial y una con la cual se lleva un conteo del tiempo para medir cuando pasen los 10 segundos. Todo esto de la línea 1 a la 28.

``` cpp
//HC-SR04
#define echoPin 4 // Pin D4 del Arduino conectado al pin Echo del HC-SR04
#define trigPin 3 // Pin D3 del Arduino conectado al pin Trig del HC-SR04
//DHT11 o en especifico el modulo KY-015 que es equivalente en su manejo
#include <dht11.h> //Se importa la libreria con la que se controla el sensor DHT11 de temperatura y humedad.
dht11 DHT11; //Se declara un objeto del tipo dht11 de la libreria DHT11LIB con el nombre DHT11 para poder utilizarlo mas adelante y llamar a los metodos de la libreria misma.
//Comunicacion serial
const byte numChars = 32; //Variable para definir el largo del string basado en un numero de caracteres.
char receivedChars[numChars];   //Arreglo para guardar informacion recibida.
//LDR o fotoresistencia
const long A = 1000;     //Resistencia en oscuridad en KΩ
const int B = 15;        //Resistencia a la luz (10 Lux) en KΩ
const int Rc = 10;       //Resistencia calibracion en KΩ
const int LDRPin = A0;   //Pin del LDR o fotoresistencia.
int V; //Variable a emplear en el calculo del valor del brillo.
float ilum; //Variable a emplear en el calcuulo del valor del brillo.
float porcent; //Variable para guardar el resultado de brillo regresado por la fotoresistencia.
int maxi = 100; //Variable con el valor de brillo maximo reportable.
String tempa = "C"; //Caracter a acompaniar al valor de la temperatura.
String dista = "D"; //Caracter a acompaniar al valor de la distancia.
String luxa = "L"; //Caracter a acompaniar al valor del brillo.
String esHora = "T"; //Caracter a indicar que han pasado 10 segundos.

boolean newData = false;
int contador = 0; //Variable para contar los 10 segundos que accionan T.
long duration; //Variable para guardar cuando se tardo en regresar el sonido.
int distance; //Variable para guardar la distancia calculada

```
De la línea 29 a la 35, se configuran los pines del sensor de temperatura, se configura la velocidad de la comunicación serial y se vincula el pin del sensor de temperatura con su objeto.

``` cpp
void setup() {
  DHT11.attach(2); //Se realiza la conexion al pin analogo 2 al que se encuentra conectada la linea de datos del sensor.  
  Serial.begin(115200); //Comunicacion a 115200.
  pinMode(trigPin, OUTPUT); //Configura el pin del trigger como Output
  pinMode(echoPin, INPUT); //Configura el pin del echo como Input
}
```
De la línea 36 a la línea 76 se declara el loop del programa. De la 37 a la 42 se lee el valor del sensor de temperatura, se convierte a string, se le añade el carácter que lo diferencia y se envía por la comunicación serial. El retraso que se observa es para garantizar libertad de errores al realizar la siguiente lectura.

``` cpp
void loop() {
  //Manda cada segundo los valores de temperatura, humedad, brillo y distancia.
  int chk = DHT11.read(); //Se lee la temperatura y la humedad. El metodo de la libreria actualiza dichos atributos del objeto DHT11.
  String tempo = String(DHT11.temperature, DEC); //Se convierte en String el atributo de temperatura con el fin de concatenarlo despues.
  String completo = tempa + tempo; //Se concatena un String conteniendo una 'C' al string conteniendo la temperatura.
  Serial.println(completo); //Se imprime el string completo concatenado que contiene el atributo temperature del objeto DHT11 en decimal.
  delay(10); //Se realiza un delay con el motivo de evitar lecturas erroneas dado a una ejecucion inmediata de la siguiente linea al apenas haber terminado de mandarse el mensaje por medio de la comunicacion serial.
```
De la línea 43 a la 56 se lee el valor devuelto por la fotorresistencia, con este se calcula el nivel de brillo. Al haberlo calculado los pasamos a un porcentaje en base a la lectura máxima registrada en nuestras pruebas. Si aun así se obtuviera un valor por encima del 100 registrado entonces se devuelve un resultado solo de 100, en el caso contrario se devuelve el porcentaje equivalente. Ambos casos de los porcentajes al enviarse se convierten en Strings junto con un carácter que diferencia el dato para ser enviados por la comunicación serial. El retraso presente sirve el mismo propósito que el del valor de la temperatura.

``` cpp
V = analogRead(LDRPin); //Lee el valor analogo de la fotoresistencia.
  ilum = ((long)V*A*10)/((long)B*Rc*(1024-V));//Calculo del brillo
  porcent = ((ilum/3036)*100); //Valor del brillo registrado por la fotoresistencia convertido a un porcentaje de 0 a 100.
  if(porcent >= 100){ //Si la lectura sobrepasara el limite de 100, solo se regresa 100.
    tempo = String(maxi); //Se convierte en String el entero maxi con el valor de intensidad maxima de brillo.
    completo = luxa + tempo; //Se concatena un String conteniendo una 'L' al string conteniendo el entero que representa la intensidad del brillo.
    Serial.println(completo); //Se imprime el string completo concatenado que contiene el porcentaje de luz.
  }
  else{
    tempo = String(porcent); //Se convierte en String el float porcent con el valor de intensidad de la luz.
    completo = luxa + tempo; //Se concatena un String conteniendo una 'L' al string conteniendo el entero que representa la intensidad de la luz.
    Serial.println(completo); //Se imprime el string completo concatenado que contiene el porcentaje de luz.
  }
  delay(10); //Nuevamente se utiliza un retraso con el fin de garantizar errores al realizar la lectura del siguiente sensor.
```
De la línea 57 a la 69 se realiza la lectura del último sensor. Se mantiene apagado el trigger del sensor de distancia con el fin de garantizar que este se encuentre libre. Después se enciende por una cantidad de tiempo en lo que el echo registra el valor de la distancia. Este se convierte a centímetros, luego a un String y al igual que los otros datos se repite el proceso de añadirle un carácter, enviarlo por la comunicación serial y utilizar un retraso.

``` cpp
//Deja el trigger apagado previo a la lectura de la distancia por 2 microsegundos para asegurar que el mismo este libre.
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  //Enciende el trigger por 10 microsegundos con el fin de generar una rafaga ultrasonica de 8 ciclos.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH); //Lee el valor en microsegundos que tardo en volver el sonido.
  distance = duration * 0.034 / 2; //Calcula la distancia en base a la velocidad del sonido.
  tempo = String(distance); //Se convierte en String el valor entero de la distancia.
  completo = dista + tempo; //Se concatena un String conteniendo una 'D' al string conteniendo el entero que representa la intensidad del brillo.
  Serial.println(completo); //Envia el valor de la distancia junto con el caracter previamente descrito por la comunicacion serial.
  delay(10); //Se realiza un retraso despues de el envio del mensaje por comunicacion serial.
```
Para terminar de la línea 70 a la 76, aumenta el valor del contador y se completa el tiempo faltante para constituir un segundo entre tomas de datos. Al revisar el contador si este tiene un valor de 10 se envía un carácter diferente a los previos por la comunicación serial como prueba de que pasaron los 10 segundos. Una vez esto pasa, se reinicia el contador con el fin de llevar el conteo nuevamente.

``` cpp
contador = contador + 1; //Va aumentando el valor del contador en uno por cada segundo que pase.   
  delay(970); //Delay compensando los tiempos de lectura con el fin de completar el segundo.
  if(contador == 10){ //Si llega a diez el contador indica que ya pasaron 10 segundos
    contador = 0; //Se devuelve el contador a su valor inicial.
    Serial.println(esHora); //Se envia una 'T' para indicarle a la Raspberry que ya pasaron 10 segundos.
  }
}
```

# Código a ejecutar por parte de la Raspberry Pi

Al encontrase múltiples archivos en el folder de la Raspberry como los componentes de la interfaz, el código de la interfaz, etc. Solo se describe aquí el código principal para correr todo el sistema. Este código lleva de nombre hub.py.

Hub.py al ejecutarse inicia la interfaz gráfica gracias a las imágenes en el folder junto con el código de GUI.py (generado a partir de la herramienta de diseño de Qt Designer). Al iniciarse este actualiza las etiquetas de la interfaz con los valores de los sensores recibidos por medio de la comunicación serial. También se actualiza un reloj mostrando la hora y al iniciar el sistema se genera el texto de la etiqueta relacionada con la fecha. Al igual que con 2 botones en la interfaz se puede abrir (con la aplicación predeterminada del sistema operativo) un archivo de texto que registra los valores de los sensores cada segundo y con el otro ampliar la señal de video recibida por medio de una cámara externa. Al pasar 10 segundos se envían a Wia y a una pantalla OLED los valores registrados por parte de la Raspberry Pi.

De esta manera este código lidia con los puntos restantes requeridos que consisten en que se desplieguen los datos en una pantalla, que se registren los valores a cada segundo recibidos y que se puedan ver en la interfaz, que se observen estos junto con la hora y fecha en la que se recibieron (esto se registra junto con los datos de los sensores en el archivo de texto) y que se envíen los datos a Wia.

Empezando el código se puede ver que de la línea 1 a la 25 consisten en la importación de las librerías necesarias.

``` python
  
import serial #Libreria para la comunicacion serial.
import subprocess #Libreria para la apertura del archivo de texto generado en la aplicacion default del sistema.
#Librerias 1 a 4 para poder manejar la pantalla OLED, obtenidas de consultar la pagina de Github 
#de Adafruit SSD1306 para comunicacion con pantallas OLED por I2C.
import board #1
import digitalio #2
from PIL import Image, ImageDraw, ImageFont #3
import adafruit_ssd1306 #4
from wia import Wia #Libreria 1 para realizar llamadas a Wia.
import random #Libreria 2 para realizar llamadas a Wia.
import requests #Libreria 3 para realizar llamadas a Wia.
import sys #Libreria 1 para la ejecucion de las ventanas de la interfaz.
import math #Libreria 1 para el uso de la camara.
import cv2 #Libreria 2 para el uso de la camara.
import datetime #Libreria para el uso de la fecha al igual que liberia 4 para realizar llamadas a Wia.
import time #Libreria para el uso de timers y tiempo del sistema.
#Librerias 2 a 7 para el uso de la interfaz por medio de PyQt y llamadas a objetos generados 
#por medio de QTDesigner que pertenecen al codigo de Python correspondiente a la interfaz. 
from PyQt5.QtWidgets import * #2
from PyQt5.QtCore import * #3
from PyQt5.QtCore import Qt, QTimer, pyqtSlot #4
from PyQt5 import QtCore, QtGui, QtWidgets #5
from PyQt5.QtGui import * #6
from GUI import* #7
```
De la línea 26 a la 53 se realizó la configuración inicial de la cámara, el control de la pantalla OLED por medio de I2C y la configuración de la comunicación serial por parte de la Raspberry.

``` python
#Configuracion del video de la camara

Capture = cv2.VideoCapture(0) #Asigna el video de la camara que aparece en el indice como 0 a la variable Capture (para uso futuro en los metodos de Camera) por medio de la libreria cv2.

#Configuracion inicial de la pantalla OLED.

oled_reset = digitalio.DigitalInOut(board.D4) #Asigna un pin para que funcione como reset de la pantalla.
WIDTH = 128 #Pixeles de altura de la pantalla
HEIGHT = 32 #Pixeles de ancho de la pantalla
BORDER = 5  #Pixeles a usar como borde en la pantalla en llamadas futuras.
i2c = board.I2C() #Crea la interfaz I2C
#Crea el objeto OLED de la clase adafruit ssd1306 al pasar los parametros como altura, ancho, 
#interfaz, direccion I2C a como aparece en el listado de la Raspberry y un pin de reseteo. 
#Todos pertenecientes a la pantalla.
oled = adafruit_ssd1306.SSD1306_I2C(WIDTH, HEIGHT, i2c, addr=0x3C, reset=oled_reset)

#Configuracion inicial para la comunicacion serial.

ser = serial.Serial('/dev/ttyACM0',baudrate=115200, timeout = 0.05) #Declaracion de la comunicacion
#serial al pasar parametros direccion en los dispositivos listados bajo comunicacion USB 
#(la del Arduino), tasa de baudios (velocidad de comunicacion) y timeout (permite el paso de bytes 
#despues de que se recibe cierto numero o regresa los recibidos en un determinado intervalo 
#de tiempo)
ser.flushInput() #Prepara el buffer del Serial al descartar todo su contenido previo.

#Variables a emplear para la preparacion de los datos recibidos por la comunicacion serial a
#imprimir en la pantalla, mandar a Wia y almacenar en un archivo de texto.

```

De la línea 54 a la línea 61 se declaran los mismos caracteres con los que se mandan los datos desde la Arduino con el fin de poder revisar los mensaje recibidos por la comunicación serial y saber que dato va con que etiqueta. También se declara la instancia de Wia junto con la clave que proporciona la pagina con el fin de poder vincular los datos publicados a un evento (con dichos eventos se diferencian los datos por parte de la página.

``` python
tempi = "C" #Variable que contiene el caracter que relaciona el dato recibido con el valor de la temperatura.
dis = "D" #Variable que contiene el caracter que relaciona el dato recibido con el valor de la distancia.
lux = "L" #Variable que contiene el caracter que relaciona el dato recibido con el valor de la luz.
tim = "T" #Variable que contiene el caracter que indica el paso de 10 segundos.
wia = Wia() #Se declara una instancia de Wia
wia.access_token = "d_sk_q6BqHXZezCccCZOOblxNCo8j" #Token con el cual Wia reconoce a que 
#dispositivo se relaciona los eventos y/o informacion publicada a la pagina.
```
De la línea 62 a la línea 260 se describe los elementos de la interfaz en cuanto a estilo, funcionamiento, etc.

``` python
```

``` python
```

``` python
```

``` python
```

``` python
```