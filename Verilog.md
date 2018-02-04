# Verilog.

Vamos a intentar mostrar el lenguaje de descripción HDL Verilog para poder usarlo en IceStudio así como en cualquier otra plataforma de desarrollo de FPGAs.

### Declaración de un Módulo

A la hora de realizar un proyecto, este se puede descomponer en módulos/partes más sencillas donde la unión de todos los módulos pueden formar un gran proyecto.
Igualmente el desarrollo de un módulo nos permitirá la reutilización de hardware en otros proyectos que pueden contener partes similares o iguales.

Un módulo vendrá dado por todo aquello que se encuentra entre las palabras claves <b>module</b> y <b>endmodule</b>.

Un circuito combinacional lógico puede ser descrito desde un esquema de puertas,usando ecuaciones Booleanas o con una tabla de verdad. Verilog puede describir el circuito lógico usando las distintas formas comentadas.

Vamos a ir explicando Verilog con ejemplos. Vamos a crear un módulo donde se describa un esquema lógico como el mostrado en la siguiente figura:

![Esquema1](./imagenes/Digital_Design/01_EsquematicCircuit.jpg)

Para describir dicho circuito creamos el siguiente módulo Verilog:

```
//Después de las barras invertidas se pueden poner comentarios 
//que no afectan al código introducido 

module Ejemplo1(A,B,C,D,E);
 output D,E;
 input  A,B,C;
 wire   w1;

 and    G1(w1,A,B);
 not    G2(E,C);
 or     G3(D,w1,E);
endmodule
```

