# Complemento de un número

El complemento de un número en el mundo digital se usa para **simplificar las operaciones de resta y manipulaciones lógicas**. Tenemos dos tipos de complementos para cada sistema de **base-r**:  
- Complemento *"radix"*: complemento "*r's*" (Para binario base 2 --> *"2's"* )
- Complemento de *"radix disminuido"*: complemento *"(r-1)"* (Para binario base 2 -->*"1's"*)

### Complemento *"Radix disminuido (r-1)'s "*

Dado un número de **base N** que tiene **n dígitos**, el complemento **(r-1)'s** del número N se define como:  
```language
 Por definición:
 (r-1)'s = (r^n - 1)- N
```
```language
Número decimal (base 10):

9's = (10^n-1)-N
r=10
r-1=9  
10^n = 1+ n ceros  --> 10^5 = 100000
(10^n - 1) es un número formado por n 9's --> (10^5 - 1) = 99999

Ejemplo: 

El complemento 9's de 546700 es 999999-546700 = 453299 se puede decir que es lo que falta  
al número  546700 para llegar a 1000000
```language
Número binario (base 2):

1's = (10^n-1)- N
r=2
r-1 = 1
2^n = 1+ n ceros  --> 2^3 = 1000
(2^n-1) es un número binario formado por n 1's --> 10^3 -1 = 0111
Por lo que el complemento a 1 de un número binario se obtiene de restar 1 a cada uno  
de los dígitos ( 1-0 = 1 y 1-1 = 0 ).
Se puede obtener simplemente cambiando los 1's por 0's y los 0's por 1's.
 
Ejemplo:
El complemento a 1 del número binario 1011000 es 0100111
 
```
```language
El complemento a 7's de un número octal será -->  7 - cada uno de los números.
El complemento a 15's de un número hexadecimale será --> F - cada uno de los números.
```
### Complemento *"Radix r's "*

El **complemento r's** de un número **N** con **n dígitos** se define como:  
```
 r's = r^n - N = [(r^n - 1)- N]+ 1 = (r-1)'s +1  para N distinto de 0.
 por lo cual  podemos decir:
 
 El complemento r's = el complemento (r-1)'s + 1
```
```
 Ejemplo para el número decimal 546700:
 
 9's = 999999 - 546700 = 453299
 10's = 453299 + 1 = 453300
 
```
```
Ejemplo para un número  binario  1101100:

1's = 0010011
2's = 0010011
      +     1
      -------
      0010100
```

*El complemento del complemento nos devolverá al número original*

### Resta usando Complementos

La resta de dos números en `base r` de `n dígitos` sin signo `M-N` puede realizarse como:  

1.  M + el complemento r's =  M + (r^n -N) = M-N + r^n 
2.  Si `M >= N`  la suma producirá  M-N  y un acarreo r^n por lo que restando r^n obtendremos la resta M-N
3.  Si `M < N`  la suma no produce acarreo y sera igual a `r^n -(N-M)` que por definición es el  
 complemento r's de (N-M). Por lo que para calcular la resta, del resultado de la suma calcularemos  
 el complemento r y cambiaremos de signo.

```
 Ejemplo 72532-3250 (números decimales) (M > N):
 72532-3250= 72532+ complemento a 10 de 3250 ( 99999-3250+1 = 96750) - 10^5 = 169282 - 100000 = 69282
 
 Ejemplo 3250-72532 (M < N):
 M-N = - complemento a 10 de (M + Complemento a 10 de 72532)
 Complemento a 10 de 72532 = 99999-72532+1 = 27468
 M + Complemento a 10 de 72532 = 30718
 M-N = - Complemento a 10 de 30718 (99999-30718+1 = 69282 ) = -69282
```

