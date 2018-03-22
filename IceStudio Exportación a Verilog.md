## Exportación de IceStudio *.ice a Verilog *.v



En este apartado vamos a intentar ver como IceStudio realiza la exportación de un fichero *.ice a código Verilog *.v, para ello, vamos a empezar por un pequeño ejemplo en IceStudio donde solo tenemos un bloque de código que equivaldría a un módulo de verilog.



El ejemplo es el siguiente:



![Ejem00.ice](./imagenes/Export_To_Verilog/Ejem00.png)



[Download Ejem00.ice](https://github.com/jospicant/IceStudio/tree/master/IceStcik/Curso%20Verilog/Export_To_Verilog/Ejem00)



Si abrimos el fichero exportado a Verilog, tenemos:



![01_A.jpg Ejem00.v](./imagenes/Export_To_Verilog/01_A.jpg)

![01_B.jpg Ejem00.v](./imagenes/Export_To_Verilog/01_B.jpg)

En el fichero Verilog extorpado podemos ver que automáticamente se ha crea un modulo superior (main) que engloba nuestro módulo realizado como bloque de código en IceStudio.
Para crear el módulo "main" se crean tantas entradas/salidas como necesite así como un registro de 5 bits ( vinit )que en principio lo veo innecesario.
Las entradas/salidas que genera las empareja con las entradas/salidas de nuestro bloque IceStudio creado.
Si quisieramos, podríamos borrar todo el modulo "main", renombrar nuestro módulo de IceStudio ("main_vd5ba31") con otro nombre como por ejemplo "ejem00", de esta forma podríamos dejarnos una exportación más limpia/clara aunque el objetivo debe ser usar la herramienta de exportación, comprender como exporta y usar dicha exportación para los fines que se deseen sin tener que tocar nada.

Podemos ver la exportación viendo todo como un módulo "main" que incluye otros "submodulos" que nombrará como "main_xxxx", un esquema gráfico sería:

![02.jpg Bloque main](./imagenes/Export_To_Verilog/02.jpg)

Aquí podemos apreciar mejor de una forma gráfica las señales de entrada/salida del bloque "main" creadas y el bloque instanciado ( nuestro bloque creado en IceStudio). Sigue sin tener sentido la creación del registro de 5 bits "vinit".

Podemos mostrarlo también con el siguiente dibujo:

![03.jpg Bloque main](./imagenes/Export_To_Verilog/03.jpg)

Donde también podemos observar un poco más las los nombres de las señales/cables que crea para el módulo principal "main" que contiene nuestro "módulo"realizado en IceStudio.

Una vez visto con un ejemplo sencillo con un único módulo realizado en IceStudio vamos a ver como exporta con un ejemplo de IceStudio que contenga varios módulos ( bloques de código .










