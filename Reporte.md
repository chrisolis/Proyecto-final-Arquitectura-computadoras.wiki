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
De la línea 36 a la línea 

``` cpp
```

``` cpp
```