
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



