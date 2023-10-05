# RETO_Nº_6_CADA_VEZ_MAS_COMPLICAO

### FUNCIONES 1

1. Dado la figura de la imagen, desarrolle:

<a href='https://postimg.cc/qhsS8LrS' target='_blank'><img src='https://i.postimg.cc/qhsS8LrS/png.png' border='0' alt='png'/></a>

* Una función matemática para calcular el volumen y el área superficial.
* Cree dos funciones en python para calcular los valores antes establecidos, al ingresar por teclado r1, r2 y h.
* Revise como utilizar el valor de pi usando import math y math.pi
Dado la figura de la imagen, desarrolle:

```pseudocode
import math
def calcular_volumen_cono(radio_cono:float, altura_cono:float) -> float:
    volumen_cono = (1/3) * math.pi * radio_cono ** 2 * altura_cono
    return volumen_cono
def calcular_volumen_esfera(radio_esfera:float) -> float:
    volumen_esfera = (4/3) * math.pi * radio_esfera ** 3
    return volumen_esfera
def calcular_area_superficial_cono(radio_cono:float, altura_cono:float) -> float:
    generatriz = math.sqrt(radio_cono ** 2 + altura_cono ** 2)
    return math.pi * radio_cono ** 2 + math.pi * radio_cono * generatriz
def calcular_area_superficial_esfera(radio_esfera:float) -> float:
    area_superficial_esfera = math.pi * 4 * radio_esfera ** 2
    return area_superficial_esfera
if __name__ == "__main__":

 radio_esfera = float(input("Ingresa el radio de la esfera: "))
 radio_cono = float(input("Ingresa el radio de la base del cono: "))
altura_cono = float(input("Ingresa la altura del cono: "))

volumen = calcular_volumen_cono(radio_cono, altura_cono) + calcular_volumen_esfera(radio_esfera)
area_superficial = calcular_area_superficial_cono(radio_cono, altura_cono) + calcular_area_superficial_esfera(radio_esfera)

print("El volumen de la figura es " + str(volumen)+ "y el area superficial de la figura es " + str(area_superficial))
```
[![punto1.png](https://i.postimg.cc/0yDhz5Hq/punto1.png)](https://postimg.cc/XrNshWb2)

* para este punto, definí el volumen y el área superficial de cada uno por aparte importe la función math y calcule el perímetro con math.pi.
* para calcular el área superficial del cono, primero halle la generatriz a partir del teorema de Pitágoras y luego y luego lo retorne para hallar el área superficial llamando la generatriz. 
* desde luego inserte la función main, luego el usuario inserta las longitudes del área de la esfera y el cono.
* por ultimo sume el volumen de cono con el volumen de la esfera ya definidos y sume el área superficial del cono y de la esfera ya definidos y imprimí el resultado.
* desde luego. calcule el resultado en calculadora y me da la misma respuesta.  

2. dado la figura de la imagen desarrolle:

<a href='https://postimg.cc/nsz4cnVC' target='_blank'><img src='https://i.postimg.cc/nsz4cnVC/png.png' border='0' alt='png'/></a>

* Una función matemática para calcular el área y el perimetro.
* Cree dos funciones en python para calcular los valores antes establecidos, al ingresar por teclado r, a y b.
* Revise como utilizar el valor de pi usando import math y math.pi

```pseudocode
import math
def calcular_area_rectangulo(a:float, b:float) -> float:
    area_rectangulo = a * b
    return area_rectangulo
def calcular_area_ciculos(r:float) -> float:
    area_circulos = (math.pi * r ** 2) * 2
    return area_circulos
def calcular_perimetro_rectangulo(a:float, b:float) -> float:
    perimetro_rectangulo = 2*b + 2*a
    return perimetro_rectangulo
def calcular_perimetro_circulos(r:float) -> float:
    perimetro_circulos = (math.pi * 2 * r) * 2
    return perimetro_circulos

if __name__ == "__main__":
       
 r = float(input("Ingresa el radio de los circulos: "))
 a = float(input("Ingresa la altura del rectangulo: "))
 b = float(input("Ingresa la base del rectangulo: "))

area = calcular_area_rectangulo(a, b) + calcular_area_ciculos(r)
perimetro = calcular_perimetro_rectangulo(a, b) + calcular_perimetro_circulos(r)

print("El area de la figura es " + str(area)+ "y el perimetro de la figura es " + str(perimetro))
```
[![punto2.png](https://i.postimg.cc/5t9nPJ1h/punto2.png)](https://postimg.cc/JsgNn9sx)

* para este definí el perímetro y el área de cada uno, el usuario ejecuto los valores de las longitudes, y luego sume los valores del perimetro y area de cada uno y imprimí los resultados.  