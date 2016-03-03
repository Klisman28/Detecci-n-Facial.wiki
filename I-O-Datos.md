1. Datos de Entrada 
Los datos de entrada para la Neurona serán las imágenes normalizadas de la persona:

![](https://github.com/Klisman28/Detecci-n-Facial/blob/master/imagenes/LOHF8764.jpg?raw=true)

2. Como  la foto anterior tenemos varias imágenes con diferente angulo, luz, contraste, brillo, tamaño de rostro este es consecuente para las características de cada imagen y es necesario un pre procesamiento, en este pre procesamiento se normaliza cada imagen tamaño, luz, brillo, angulo y en si la calidad de la imagen con el fin de dejar lo mas similar y así mas fácil en lo deducible.

 
Las imágenes normalizadas son solo la imagen del rostro y llevándolo a un tamaño estándar
Se representara la imagen como una matriz de pixeles de color negro o escala de grises, donde el 0 sera representado como el color negro de cada pixel lo contrario del color blanco. Dependiendo de tamaño de la imagen sera la cantidad de pixeles en la matriz y mas entrenamiento. 
 ![](https://github.com/Klisman28/Detecci-n-Facial/blob/master/imagenes/sample-matrix.gif?raw=true)

3. Datos de Salida 

Después de que reconozca el rostro los datos de salida sera el nombre a quien le pertenece el rostro, y si no se reconoce el rostro o no identifica ningún rostro, el dato de salida sera "ninguno".

![](https://github.com/Klisman28/Detecci-n-Facial/blob/master/imagenes/boolean-true-false.png?raw=true)