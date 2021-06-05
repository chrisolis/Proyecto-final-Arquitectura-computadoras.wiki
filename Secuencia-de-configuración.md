Una vez se realizaron las conexiones a como aparecen en el apartado de Diagramas de conexión y se han descargado los códigos del apartado de Códigos, se deben de realizar los siguientes pasos con el fin de poder ejecutar el proyecto de manera correcta y poder pasar al apartado en el que se explica la guía de uso del mismo.

1. Primero debe cargarse el código proyecto.ino a la placa Arduino Uno. Para esto abrimos el código en el Arduino IDE. Seleccionamos la placa que en este momento en lugar de estar conectada a la Raspberry deberá estar conectada a la computadora en la que tengamos el IDE (que puede bien ser la misma Raspberry). Después de seleccionarla por medio del apartado de puerto en la sección de herramientas, simplemente se debe de presionar el botón llamado subir como se ve en la siguiente imagen.

![1](https://user-images.githubusercontent.com/49107258/120878786-548fd780-c584-11eb-84c6-340f6d5c7f08.png)

2. Una vez se haya cargado correctamente el código a la placa del Arduino se puede verificar el funcionamiento del mismo. Para esto se debe abrir el monitor de serie (configurado para que corra a la misma tasa de baudios que aparecen en el código, 115200) y se podrá observar la llegada de los datos provistos por los sensores a través de la comunicación serial.

![2](https://user-images.githubusercontent.com/49107258/120878790-56f23180-c584-11eb-9263-f2d24746c2e8.png)

3. Esa es toda la configuración previa requerida por parte del Arduino. Después de conectarlo nuevamente a la Raspberry, se debe realizar unos pasos en la misma con el fin de poder ejecutar el programa principal (hub.py). Para esto primero se debe contar con Python, Wia, la librería SSD1306 de Adafruit, Apache, etc. Con el fin de poder correr correctamente los códigos de la carpeta SmartHub del apartado de Códigos. Luego de tener estos instalados se debe copiar la carpeta completa a su ubicación de preferencia. Terminará viéndose similar a la siguiente imagen.

![3](https://user-images.githubusercontent.com/49107258/120878792-58bbf500-c584-11eb-805e-2969bdc705c1.png)

4.

![4](https://user-images.githubusercontent.com/49107258/120878794-5a85b880-c584-11eb-8e63-b0bd5ccee5af.png)

5.

![5](https://user-images.githubusercontent.com/49107258/120878795-5bb6e580-c584-11eb-93dc-429986f20f19.png)