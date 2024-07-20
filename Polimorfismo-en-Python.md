# Polimorfismo
## ¿Qué es el Polimorfismo en Python?
El polimorfismo es la capacidad de diferentes clases para ser tratadas como una instancia de la misma clase a través de una interfaz común. En Python, esto se logra mediante el uso de métodos sobrescritos en subclases.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhtDCKZQavkQ1cg1KKLATEPB3FE3_aW5ePusOI5FLaGPqplY402wkCA-nYrJVjB4_Nrbf2sJ7gtqQnFH_sjszRXMwBgIS52GKZeowspMcqMgrUa6Men615IwyWBWNpqX9Wb6_4gxmS42lQ/s320/poo-03.png)

## Duck Typing
El duck typing o tipado de pato es un concepto relacionado con la programación que aplica a ciertos lenguajes orientados a objetos, y que tiene origen en la siguiente frase:

Si camina como un pato y habla como un pato, entonces tiene que ser un pato.

Se trata de un símil en el que los patos son objetos y hablar/andar métodos. Es decir, que si un determinado objeto tiene los métodos que nos interesan, nos basta, siendo su tipo irrelevante.

A Python le dan igual los tipos de los objetos, lo único que le importan son los métodos.

Con este concepto claro, podemos comenzar a hablar de polimorfismo.

## Implementación del Polimorfismo en Python
Al ser un lenguaje con tipado dinámico y permitir duck typing, en Python no es necesario que los objetos compartan un interfaz, simplemente basta con que tengan los métodos que se quieren llamar.

### Interfaces Informales:
Las interfaces informales, también conocidas como "protocolos", se basan en la convención en lugar de la definición explícita. En este enfoque, se espera que una clase implemente ciertos métodos y propiedades, pero no hay una estructura formal que lo imponga. Este enfoque se basa en el duck typing.
~~~
class Circulo:
    def __init__(self, radio):
        self.radio = radio

    def area(self):
        return 3.14 * self.radio ** 2

class Cuadrado:
    def __init__(self, lado):
        self.lado = lado

    def area(self):
        return self.lado ** 2

def imprimir_area(figura):
    print(f"El área es: {figura.area()}")

formas = [Circulo(3), Cuadrado(4)]
for forma in formas:
    imprimir_area(forma)  # El área es: 28.26, El área es: 16
~~~
### Interfaces formales
Las interfaces formales en Python se definen usando clases base abstractas (ABCs) y el módulo abc. Estas interfaces garantizan que cualquier clase que quiera cumplir con la interfaz debe implementar ciertos métodos. Esto se logra usando métodos abstractos, que deben ser implementados por las subclases.
~~~
from abc import ABC, abstractmethod

class Figura(ABC):
    @abstractmethod
    def area(self):
        pass

    @abstractmethod
    def perimetro(self):
        pass

class Circulo(Figura):
    def __init__(self, radio):
        self.radio = radio

    def area(self):
        return 3.14 * self.radio ** 2

    def perimetro(self):
        return 2 * 3.14 * self.radio

class Cuadrado(Figura):
    def __init__(self, lado):
        self.lado = lado

    def area(self):
        return self.lado ** 2

    def perimetro(self):
        return 4 * self.lado
~~~
Fuentes:

https://ellibrodepython.com/polimorfismo-en-programacion
https://ellibrodepython.com/abstract-base-class
https://python-para-impacientes.blogspot.com/2015/06/programacion-orientada-objetos-y-iii.html