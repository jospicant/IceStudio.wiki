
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















