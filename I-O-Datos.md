1. Datos de Entrada 
Los datos de entrada para la Neurona serán las imágenes normalizadas de la persona:

![](https://github.com/Klisman28/Detecci-n-Facial/blob/master/imagenes/LOHF8764.jpg?raw=true)

2. Dado que las imágenes de los rostros regularmente son tomadas en momentos
diferentes, esto trae como consecuencia que las diferentes imágenes de una misma
persona tengan variaciones en cuanto a la iluminación, la orientación, y el tamaño del
rostro. Por tal motivo, es necesario que la imagen sea preprocesada antes de que
pueda ser utilizada. Entre las tareas de preprocesamiento más comunes podemos
encontrar las siguientes: extraer la imagen del rostro de una imagen más grande que
contenga información irrelevante para el reconocimiento; normalización en cuanto al
tamaño, es decir, que todas las imágenes de los rostros tengan un tamaño similar, y
la aplicación de algún método de filtrado para mejorar la calidad de la imagen.
 
Las imágenes normalizadas son solo la imagen del rostro y llevándolo a un tamaño estándar
Se representara la imagen como una matriz de pixeles de color negro o escala de grises, donde el 0 sera representado como el color negro de cada pixel lo contrario del color blanco. Dependiendo de tamaño de la imagen sera la cantidad de pixeles en la matriz y mas entrenamiento. 
 ![](https://github.com/Klisman28/Detecci-n-Facial/blob/master/imagenes/sample-matrix.gif?raw=true)

3. Datos de Salida 

Después de que reconozca el rostro los datos de salida sera el nombre a quien le pertenece el rostro, y si no se reconoce el rostro o no identifica ningún rostro, el dato de salida sera "ninguno".

![](https://github.com/Klisman28/Detecci-n-Facial/blob/master/imagenes/boolean-true-false.png?raw=true)