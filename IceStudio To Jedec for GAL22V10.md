## IceStudio a Jedec (GAL22V10)

En este apartado vamos a intentar exponer como partiendo de un proyecto en IceStudio podríamos migrarlo de tal forma que lo podamos utilizar en una PLD del tipo GAL22V10 de lattice ( Se podría usar otro modelo de lattice ).
El objetivo principal es poder mostrar como se podrían implementar pequeños circuitos digitales en dispositivos como la GAL22V10 que hoy en día están en desuso pero que pueden aportar un gran valor a proyectos de pequeño tamaño (o gran tamaño si se quiere, usando muchos de ellos juntos).

Vamos a mostrar brevemente la estructura de una GAL22V10:  

![GAL22V10](./imagenes/IceToGAL22V10/GAL22V10D.jpg)

Nuestro dispositivo contiene 11 pines que sólo pueden ser usados como entrada, un pin 1 que puede ser configurado como entrada pero que en caso de usar lógica secuencial se debe respetar y ser el pin por el cual se introduce la señal de reloj que ataca los biestables D. Por otra parte, tiene otros 10 pines que pueden ser configurados como entrada/salida/salida biestable, todos estos pines de entrada/salida pueden usarse junto con los biestables y matriz AND de 132x44 para crear un circuito lógico combinacional/secuencial de tamaño pequeño pero que si se tuviese que implementar usando circuitos integrados tipo 74HC04...nos formarían un circuito de gran tamaño, incómodo de trabajar por ejemplo en una protoboard o sobre una pcb donde el tamaño sería considerable.

Para mostrar el caso de uso, vamos a realizar un pequeño ejemplo donde se usará la GAL22V10 para crear un contador que con cada ciclo de reloj se muestre sobre un display de 7 segmentos un valor de 0 a 7.

El ejemplo es el siguiente:

![Ejem00.ice](./imagenes/IceToGAL22V10/IceDisplay.jpg)

Si observamos el ejemplo, podemos ver que para "cuenta"(contador) usamos un registro de 3 bits por lo que nos va a consumir 3 de los biestables disponibles y por otra parte hemos usado un registro de 7 bits ("display") para el display de siete segmentos por lo que consumiremos los otros 7 biestables de salida que nos quedan disponibles por lo que ya habremos consumido las 10 posibles de salida disponibles. Esto hay que tenerlo en cuenta a la hora de diseñar nuestro sistema ya que el dispositivo usado en el ejemplo es un tanto limitado.

[Download Display7.ice](https://github.com/jospicant/IceStudio/blob/master/Ice40/Curso%20Verilog/Export_To_Verilog/IceToJedec/EjemploToJedec02/)

Si abrimos nuestro "Display7.ice" en Icestudio y lo exportamos a verilog podemos obtener un fichero "Display7.v" con el cual continuaremos trabajando sobre él.
Podemos ver una explicación de como  hacer el proceso de exportación a Verilog con un poco más de detalle en el siguiente enlace:

[Cómo exportar a Verilog (*.ice --> *.v )](https://github.com/jospicant/IceStudio/wiki/IceStudio-Exportaci%C3%B3n-a-Verilog)

Siguiendo las instrucciones de exportación anteriores y usando el siguiente documento donde se explica como usando el software "ispLever" de lattice;
ver que el proceso de exportación es un tanto laborioso y si el proyecto crece mucho (un bloque formado por muchos sub-bloques) puede ser una tanto laborioso hacer el seguimiento de toda la estructura creada.










