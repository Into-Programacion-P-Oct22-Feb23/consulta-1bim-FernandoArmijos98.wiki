Condicionales en Python
Las sentencias condicionales en Python son: if, elif y else.
Una sentencia condicional consiste básicamente en las siguientes partes principales:
una prueba que evalúa a verdadero o falso.
un bloque de código que se ejecuta si la prueba es verdadero.
un bloque opcional de código si la prueba es falsa.

_SENTENCIA IF_
La sentencia condicional más básica en Python es la sentencia if, la cual se expresa de la siguiente forma:
if condicion:
    # ejecutar un código
En la expresión previa:
La condición es una expresión booleana que se evalúa como verdadera (True) o falsa (False).
Se requiere el uso de dos puntos (:) al final de la condición.
Todas las líneas de código a ejecutar si se cumple la condición tienen que estar indentadas respecto la sentencia if.
La indentación es una característica que diferencia Python de otros lenguajes de programación, dónde el código a ejecutar de cumplirse la condición se encierra entre llaves. Esta característica tiene el propósito de mejorar la legibilidad de los programas.
Veamos el uso de la sentencia if con un ejemplo:

 x = 15
 if x > 10:
...     print('x es mayor que 10')
... 
x es mayor que 10
En el ejemplo empezamos asignando a la variable x el valor 15. A continuación evaluamos si cumple la condición de que la variable x es mayor a 10. Como se da el caso, la condición se evalúa como verdadera. Es por ello que el programa ejecuta la sentencia print().

_SENTENCIA  ELSE_
A la sentencia if se le puede añadir opcionalmente una sentencia else. Esta sentencia contiene el código a ejecutar en caso de que no se cumpla la condición de la sentencia if. Esta estructura se expresa del siguiente modo:
if condicion:
    # ejecutar un código
else:
    # ejecutar un código distinto
Veamos un ejemplo parecido al anterior al que se le ha añadido una sentencia else:
x = 5
if x > 10:
...     print('x es mayor que 10')
... else:
...     print('x es menor o igual que 10')
... 
x es menor o igual que 10
n este caso a la variable x se le asigna el valor 5. Como ahora no es verdad que x sea mayor que 10, la condición de la sentencia if se evalúa como falsa. Por tanto, el programa ejecuta la instrucción bajo la sentencia else.


_SENTENCIA ELIF_
A una sentencia if else se pueden añadir un número indefinido de condiciones adicionales a verificar. Estas condiciones se definen mediante la sentencia elif , la cual es un abreviación de else if. Ésta se define así:
if condicion:
    # ejecutar un código
elif otra_condicion:
    # ejecutar otro código
else:
    # ejecutar un código distinto
Siguiendo con el ejemplo de los números, podemos añadir una sentencia elif del siguiente modo:
 x = 7
 if x > 10:
...     print('x es mayor que 10')
... elif x < 10:
...     print('x es menor que 10')
... else:
...     print('x es 10')
... 

x es menor que 10
En este caso como x tiene asignado el valor 7, la condición de la sentencia elif se evalúa como verdadera. Por este motivo el programa ejecuta la instrucción print() asociada a esta sentencia.
Un punto importante de las sentencias if elif es que una cuando una condición es evaluada como verdadera se ignoran el resto de condiciones. Este hecho se ilustra en el siguiente ejemplo:
x = 15
if x > 5:
...     print('x es mayor que 5')
... elif x > 10:
...     print('x es mayor que 10')
... else:
...     print('x es menor que 5')
... 
x es mayor que 5
