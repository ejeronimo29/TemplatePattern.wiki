**Definición:**
Es un patrón de diseño que define una estructura algoritmica en un método de la clase padre, la cual será implementada por las clases hijos.
En otras palabras, define una serie de pasos, los cuales pueden ser redefinidos en las subclases.

**Propósito:**
Proporcionar un método que permite que las subclases redefinan partes del método sin rescribirlo.

**Cuando usar:**
- Cuando se necesita realizar un algoritmo que sea común para muchas clases.
- Cuando se necesita de un esqueleto para un método, permitiendo que las subclases redefinan partes especificas del método.

**Participantes:**

_AbstractClass (DataObject)_
- Implementa un método template definiendo el esqueleto de un algoritmo.
- Define las operaciones primitivas abstractas que seran implementadas en las subclases concretas (hijas).

_ConcreteClass (CustomerDataObject)_
- Implementa las operaciones primitivas de la clase abstacta.

**Ventajas:**
- Facilita la reutilización de código.

**Desventajas:**
- Hay mucha dependencia hacia la clase padre.

**Malas prácticas:**
- Cuando el método template se llena de métodos y maneja mucha lógica.
- Cuando se crean métodos en la clase template que no serán implementados en las clases hijas.

![](http://stacktips.com/wp-content/uploads/2015/01/Template-Method-Design-Pattern-Example.png)