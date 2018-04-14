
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



