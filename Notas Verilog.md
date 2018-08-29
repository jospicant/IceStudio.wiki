

## Crear una puerta AND-XOR-OR de múltiples entradas

Una forma de crear una puerta AND, XOR, OR a partir de múltiples entradas, es usar, el operator de bit &,^, | delante de la señal de datos múltiples.

Si por ejemplo, queremos detectar cuando todos los bits de un bus están a 1 lógico, podríamos realizar una AND con todos los datos del bus de la siguiente forma:



```

wire [15:0] bus;

wire TodosAUno;



assign TodosAUno = &bus;

```

Igualmente podríamos usar una XOR para detectar si los datos del bus tienen un número impar de 1's usando:   



```

wire Impar;



assign Impar = ^bus;

```

Igualmente detectar si el bus no tiene todos los datos a cero, usando una OR de la forma:



```

wire NoCero;

wire Cero;



assign NoCero=|bus;

assign Cero=~NoCero;

```

## Multiplicar y dividir por potencias de 2

Desplazar un número a la izquierda, equivaldrá a multiplicar dicho número por 2,4,8,16... en función del número de deslizamientos a la izquierda se realicen del número.

Igualmente desplazar un número hacia la derecha será equivalente a dividir el número por potencias de 2.



```

assign num = A << 2;  // Desplazar A dos veces hacia la izquierda equivale a  

                      // multiplicar por 4 ( 2^2 )  

assign num = A >> 3;  // Desplazar A 3 veces hacia la derecha equivale a dividir  

                      // por 8 ( 2^3 ).

```



## Cómo hacer una extensión de signo.



Dados dos números de diferente longitud: 



```

reg[3:0] numA = 1101;  // -3    (Complemento a 2 de 3)

wire[7:0] numB;



assign numB={{4{numA[4]}},numB}; 

```

el número "numA" de 4 bits se adapta a "numB" de 8 bits completando los 4 bits que le faltan con el bit de signo de "numA (4º bit)".



En Icestudio podríamos probarlo de la siguiente forma:



![Extensión de Signo](./imagenes/NotasVerilog/ExtensionSigno.png)  



## Formas de crear un Multiplexor



### Forma 1.  o = (Si x ) ? a: b -->  Si x  o=a  si no o = b

Podemos crear un multiplexor 4:1 usando en la asignación el condicional ?  de la siguiente forma:



![Mux 4 a 1 Usando Condicional ? ](./imagenes/NotasVerilog/mux4to1Condicional.jpg)



Usando "Yosys" podemos ver que se  sintetizarán tres multiplexores en cadena formando un decodificador con prioridad ( a > b > c > d  "a" mayor prioridad)



![Sintesis Mux 4 a 1 Usando Condicional ? ](./imagenes/NotasVerilog/mux4to1Condicional.png)



### Forma 2. if-else



Podemos crear el multiplexor 4:1 igualmente mediante la extructura if-else usado en los lenguajes de programación.



![Sintesis Mux 4 a 1 Usando if-else ](./imagenes/NotasVerilog/mux4to1ifelse.jpg)



La síntesis de este circuito será igual que la de la "Forma1" donde tendremos un decodificador de prioridad.



![Sintesis Mux 4 a 1 Usando Condicional ? ](./imagenes/NotasVerilog/mux4to1Condicional.png)



### Forma 3.



Una tercera forma es usar "case"



![Mux 4 a 1 Usando CASE ](./imagenes/NotasVerilog/mux4to1case.jpg)



La síntesis realizada con "CASE" es un multipelxor trabajando en paralelo ( sin prioridades), usando "yosys" obtenemos una síntesis como la de la siguiente figura:



![Sintesis Mux 4 a 1 Usando CASE ](./imagenes/NotasVerilog/mux4to1case.png)


## Biestable RS para iniciar-parar eventos.

El biestable RS permite, parar o iniciar eventos de una forma fácil, podemos activando la señal de Set o Reset ( bien por una activación continua o por un pulso ("tic") ) poner a 1 o 0 la salida del biestable de forma continua, usando esto, para habilitar/deshabilitar partes del sistema.

El biestable RS vendrá definido como:

![Biestable RS](./imagenes/NotasVerilog/RS.png)

Aquí podemos ver que hay tres niveles de prioridad, la señal "reset" tendrá la prioridad máxima, la señal "S" (set) tendrá el segundo nivel de prioridad y la señal "R" tendrá la prioridad menor, por lo que, siempre que "reset=1" q=0 independientemente de las demás señales, siendo "reset=0" si S=1 q=1 independientemente del valor de R, siendo "reset=0 y S=0" si R=1 q=0.

Introduciendo pulsos ("tics") por S,R,reset podemos activar ( q=1) o desactivar el biestable ( q=0), esto suele ser útil para lanzar eventos de "Start" o de "Stop" de alguna parte de un sistema digital.

Vamos a mostrar a continuación un ejemplo del uso de biestable RS:

![Start-Stop con RS](./imagenes/NotasVerilog/Start_Stop_RS.png)

Mediante el uso de este circuito se puede parar o iniciar la cuenta de un contador de módulo 14, es un ejemplo sencillo pero que nos puede dar una visión del uso del biestable RS.

Podemos descargar el ejemplo en el siguiente enlace:

[Ejemplo RS](https://github.com/jospicant/IceStudio/tree/master/Ice40/Ejemplos/Biestable-Shift/SR_Flop_And_Counter.ice)



























