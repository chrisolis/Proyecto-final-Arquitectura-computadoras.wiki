Este apartado describe por medio de ilustraciones, las conexiones que deben encontrarse implementadas con el fin de poder ejecutar los códigos y obtener una ejecución correcta.

Los componentes requeridos para las conexiones del Arduino son: Un KY-015 para medir la temperatura, un Arduino Uno, cables, una resistencia de 10kΩ, una fotorresistencia para medir la luz y un HC-SR04 para medir la distancia.

Dichos componentes deben ser interconectados de manera que queden así:

![arduino](https://user-images.githubusercontent.com/49107258/120766749-2658bc00-c4e0-11eb-891c-dd758781f990.png)

Los componentes requeridos para las conexiones de la Raspberry son: Una pantalla OLED de 128x32 para desplegar los datos provenientes de los sensores conectados al Arduino y una Raspberry Pi 4B para actuar como nuestro sistema de ejecución principal.

Dichos componentes deben ser interconectados de manera que queden así:

![raspberry](https://user-images.githubusercontent.com/49107258/120766772-2b1d7000-c4e0-11eb-83ac-7447bd74b21d.png)

Una vez se encuentren en este estado a ambos dispositivos solo les faltaran unos componentes para que quede como una replica del sistema que nosotros manejamos. Los componentes restantes son: Las fuentes de alimentación tanto de la Raspberry como del Arduino, una cámara web USB (en nuestro caso utilizamos la Logitech C920), un cable Ethernet y un cable tipo A/B.

La siguiente imagen resalta el resultado de la conexión de estos últimos componentes y nos otorga una vista al circuito completo.

![circuito armado](https://user-images.githubusercontent.com/49107258/120766785-2e186080-c4e0-11eb-9dde-93c847201aca.JPG)

Cabe mencionar que los protocolos de comunicación empleados fueron I2C y UART. El protocolo I2C se utilizó para la comunicación entre la Raspberry y la pantalla OLED. El protocolo UART (comunicación serial) se utilizó a través de la conexión USB entre el Arduino y la Raspberry. Se optó por una conexión USB con el fin de ahorrar el uso de un convertidor para los valores lógicos (voltaje) distintos que manejan la Raspberry y el Arduino.

Más detalles del I2C: El protocolo utiliza 2 hilos de comunicación. Uno de reloj y uno de datos (SCL y SDA). En base a las señales de reloj del SCL se sincroniza la comunicación entre el dispositivo maestro y los dispositivos esclavos. Se cuenta con 4 configuraciones de velocidad de transmisión. El maestro una señal de inicio y fin de comunicación con los esclavos. En medio de esto este envía la dirección del esclavo y un byte que indica si va a escribirle o leerlo. Fuera de los pines de VCC y tierra de la Raspberry se utilizaron los pines 3 y 5 que son los de SDA y SCL respectivamente.

Más detalles del UART (comunicación serial): En lugar de usar un convertidor lógico para conectar los UART de la Raspberry, usamos los de la 
USB. Del lado de la Raspberry establecimos la comunicación serial a través de líneas de código que emplearon las etiquetas de /dev y /tty con los cuales seleccionamos el primer puerto USB que se encuentro transmitiendo la comunicación serial. Para las líneas previas se requiere una librería especifica.