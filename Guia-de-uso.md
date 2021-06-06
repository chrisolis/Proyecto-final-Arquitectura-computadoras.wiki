Una vez se ejecutó el comando que se mostró en la secuencia de ejecución debe de aparecer la interfaz como se ve en la siguiente imagen.

![1](https://user-images.githubusercontent.com/49107258/120915526-c726b300-c669-11eb-95b4-eef0f73c45c1.png)

Al encontrase corriendo el programa de esta manera, el usuario solo puede presionar 2 botones. El de la cámara y el de la casa. Los valores de las etiquetas de los sensores se actualizan cada segundo por sí mismos. De la misma manera al pasar los 10 segundos se actualiza la pantalla OLED con los valores y se envían los datos a Wia. En la siguiente imagen se puede observar lo que sucede al presionar el botón de la cámara.

![2](https://user-images.githubusercontent.com/49107258/120915603-25ec2c80-c66a-11eb-866c-2779c4a68c3f.png)

Si se vuelve a presionar la vista de la cámara regresa a como se veía en la primera imagen. Al presionar el botón de la casa se abre el archivo de texto que contienen los valores recibidos junto con la hora y fecha en la que llegaron. Así se ve el resultado de accionar el botón.

![3](https://user-images.githubusercontent.com/49107258/120915699-d9edb780-c66a-11eb-9e61-b41f09f448e1.png)

Este archivo se abre en la aplicación predeterminada del sistema. Si se presiona nuevamente se abrirá el archivo en su estado actualizado en otra instancia sin cerrar la previa. El cerrar y abrir estos archivos no interrumpe la ejecución principal del programa.

Para cerrar el programa solo se debe presionar la x en la parte superior de la ventana de la interfaz, dejando atrás la terminal en la que se ejecutó el primer comando mencionado. Esto se vería así.

![4](https://user-images.githubusercontent.com/49107258/120915736-1faa8000-c66b-11eb-9b25-f346209c59e9.png)

Como se puede observar en la siguiente imagen a pesar de que se cierre el programa, el archivo de texto permanece en la misma carpeta donde se encuentran todos los archivos del programa.

![5](https://user-images.githubusercontent.com/49107258/120915787-58e2f000-c66b-11eb-9818-9d1f068b30aa.png)

Al revisar la pantalla OLED se debe ver así al pasar los 10 segundos.

![2 5](https://user-images.githubusercontent.com/49107258/120915801-6c8e5680-c66b-11eb-880b-55e20058fee6.jpg)

Para la sección de Wia en el caso de que los valores no carguen a tiempo en los widgets entonces se puede recargar la página. Una vez estos aparecen se deben ver de la siguiente manera. Las dos imágenes muestren con ayuda del grafico llamado Luz, los tiempos en los que se realizaron las llamadas hacia Wia comprobando que pasaron 10 segundos.

![6](https://user-images.githubusercontent.com/49107258/120915857-aeb79800-c66b-11eb-94ce-082b9d4bff64.png)

![7](https://user-images.githubusercontent.com/49107258/120915860-b2e3b580-c66b-11eb-9e3a-f71464984284.png)


