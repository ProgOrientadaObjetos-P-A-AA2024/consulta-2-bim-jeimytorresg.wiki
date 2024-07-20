# Herencia
## ¿Qué es la herencia en Python?
En la herencia de la Programación Orientada a Objetos, una clase hija puede heredar atributos y métodos de una clase padre. La subclase puede extender o modificar la funcionalidad heredada para adaptarse a sus necesidades específicas.
![imagen](https://pythondiario.com/wp-content/uploads/2016/10/fig108_01_0.jpg.webp)

## Tipos de Herencia
### Herencia Simple:
Una subclase hereda de una sola superclase.
~~~
class Animal():
    def __init__(self, nombre):
        self.nombre = nombre

    def sonido(self):
        raise NotImplementedError("Este método debe ser sobrescrito por las subclases")

class Perro(Animal):
    def sonido(self):
        return "Woof"

class Gato(Animal):
    def sonido(self):
        return "Meow"
~~~
### Herencia Múltiple:
Cuando una subclase hereda atributos de diferentes clases padres.
~~~
class Animal:
    def __init__(self, nombre):
        self.nombre = nombre

class Mascota:
    def __init__(self, dueño):
        self.nombreDueño = dueño

class Perro(Animal, Mascota):
    def __init__(self, nombre, dueño):
        Animal.__init__(self, nombre)
        Mascota.__init__(self, dueño)

    def sonido(self):
        return "Guau"

perro = Perro("Fido", "Juan")
print(perro.nombre)  # Fido
print(perro.dueño)   # Juan
~~~
## El uso del `super()`
Llama a los métodos de la superclase de manera ordenada, y se usa con frecuencia en la herencia múltple.
~~~
class Animal:
    def __init__(self, nombre):
        self.nombre = nombre

    def sonido(self):
        raise NotImplementedError("Este método debe ser sobrescrito por las subclases")

class Mascota:
    def __init__(self, dueño):
        self.dueño = dueño

class Perro(Animal, Mascota):
    def __init__(self, nombre, dueño):
        super().__init__(nombre)
        Mascota.__init__(self, dueño)

    def sonido(self):
        return "Guau"

~~~
## Métodos `__str__` y `__repr__`
Se usan para crear una representación de un objeto como cadena.
~~~
class Animal:
    def __init__(self, nombre):
        self.nombre = nombre

    def __str__(self):
        return f"Animal: {self.nombre}"

    def __repr__(self):
        return f"Animal(nombre='{self.nombre}')"

class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"

perro = Perro("Fido")
print(perro)  # Animal: Fido
print(repr(perro))  # Animal(nombre='Fido')
~~~
## Método `raise NotImplementedError`
Es una excepción integrada en Python que se utiliza para indicar que una función o método no ha sido implementado. Se utiliza comúnmente en el contexto de la herencia para indicar que una clase abstracta o base debe ser extendida por clases concretas que implementen los métodos abstractos. Es una práctica recomendada que promueve la claridad, la modularidad y la flexibilidad en el diseño de software orientado a objetos con Python.
~~~
class Animal:
    def __init__(self, nombre):
        self.nombre = nombre

    def sonido(self):
        raise NotImplementedError("Este método debe ser sobrescrito por las subclases")
~~~
Fuentes: 
https://pythondiario.com/2016/10/herencia-y-polimorfismo-en-python.html
https://ellibrodepython.com/herencia-en-python