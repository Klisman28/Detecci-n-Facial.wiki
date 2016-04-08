Imagen frontal
![](https://github.com/Klisman28/Detecci-n-Facial/blob/master/Picture/Imagen1.jpg?raw=true)

Imagen redimensionada con escala de gris.
![](https://raw.githubusercontent.com/Klisman28/Detecci-n-Facial/master/Picture/rostro1.bmp)

Y así sucesivamente hasta la imagen numero 5.

Código python que hace la conversión de la imagen a una matriz que va a contener los pixeles.
def Conversion():
    img = Image.open("rostro.bmp")
    arr = array(img)
    print arr


