# Complemento de un número

El complemento de un número en el mundo digital se usa para **simplificar las operaciones de resta y manipulaciones lógicas**. Tenemos dos tipos de complementos para cada sistema de **base-r**:  
- Complemento *"Base r"*: complemento "*r's*" (Para binario base 2 --> *"2's"* )
- Complemento de *"Base disminuido (r-1)"*: complemento *"(r-1)"* (Para binario base 2 -->*"1's"*)

### Complemento *"Base disminuido (r-1)'s "*

Dado un número **N** de **base r** que tiene **n dígitos**, el complemento **(r-1)** del número N se define como:  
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

El complemento 9's de 997 es 999-997= 2 se puede decir que es lo que falta  
al número  997 para llegar al número 999 (1000-1 => disminuido)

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
El complemento a 1 del número binario 100 (4 en decimal) es 011 ( 3 en decimal, que es lo que  
le falta a 4 para llegar 7 (8-1) (111 en binario contando que se manejan 3 digitos))
 
```

```language
El complemento a 7's de un número octal será -->  7 - cada uno de los números.
El complemento a 15's de un número hexadecimale será --> F - cada uno de los números.
```
### Complemento *"Base r "*

El **complemento r's** de un número **N** con **n dígitos** se define como:  
```
 r's = r^n - N = [(r^n - 1)- N]+ 1 = (r-1)'s +1  para N distinto de 0.
 por lo cual  podemos decir:
 
 El complemento r's = el complemento (r-1)'s + 1
```
```
 Ejemplo para el número decimal 997:
 
 9's = 999-997 = 2
 10's = 2 + 1 = 3  ( lo que le falta a 997 para llegar a 1000)
 
```
```
Ejemplo para un número  binario 1011 ( 11 en decimal y 4 digitos):

1's = 0100 ( 4 en decimal que es lo que le falta a 11 para llegar a 15 => 1111 en binario )
2's = 0100
      +  1
      ----
      0101 ( 5 en decimal que es lo que le falta a 11 para llegar a 16 => 10000 en binario )
```

*El complemento del complemento nos devolverá al número original*

### Resta usando Complementos

La resta de dos números en `base r` de `n dígitos` sin signo `M-N` puede realizarse como:

##### 1. Usando la suma del complemento r's
1.  M + el complemento r's =  M + (r^n -N) = M-N + r^n 
2.  Si `M >= N`  la suma producirá  M-N  y un acarreo r^n por lo que restando r^n obtendremos la resta M-N
3.  Si `M < N`  la suma no produce acarreo y sera igual a `r^n -(N-M)` que por definición es el  
 complemento r's de (N-M).  
 
 Por lo que para calcular la resta:  
 
 Del resultado de la suma calcularemos el complemento r y cambiaremos de signo.

```
 Ejemplo 72532-3250 (números decimales) (M > N):
 72532-3250= 72532+ complemento a 10 de 3250 ( 99999-3250+1 = 96750) - 10^5 = 169282 - 100000 = 69282
 
 Ejemplo 3250-72532 (M < N):
 M-N = - complemento a 10 de (M + Complemento a 10 de 72532)
 Complemento a 10 de 72532 = 99999-72532+1 = 27468
 M + Complemento a 10 de 72532 = 30718
 M-N = - Complemento a 10 de 30718 (99999-30718+1 = 69282 ) = -69282
```
```
Ejemplo para números binarios:

Para M = 100 (4) (Complemento a 1 => 011 (3), Complemento a 2 => 100 (4))  
     N = 010 (2) (Complemento a 1 => 101 (5) Complemento a 2 => 110 (6))   

M-N =>  M + complemento a 2 de N = 100 (4) + 110 (6) = 1010 (10)  
        a 1010 (10) le quitamos el acarreo 1000, que es lo mismo que quitar el 1 de la  
        izquierda => 010, obteniendo así el resultado de la resta
        M-N = 010 (2)
N-M =>  N + complemento a 2 de M = 010 (2) + 100 (4) = 110 (6)  
        N-M = - (complemento a 2 de 110) = - 010  ( -2)
```     
##### 2. Usando la suma del complemento disminuido (r-1)'s

1. M + el complemento (r-1)'s de N = M + (r^n -1)-N = (M-N)+r^n-1
2.  Si `M >= N`  la suma producirá  M-N  y un acarreo r^n-1 por lo que restando r^n y sumando 1 obtendremos la resta M-N
3.  Si `M < N`  la suma no produce acarreo y sera igual a `(r^n-1) -(N-M)` que por definición es el  
 complemento (r-1)'s de (N-M).  
 
 Por lo que para calcular la resta:  
 
 Del resultado de la suma calcularemos el complemento r-1 y cambiaremos de signo.
 
```
 Ejemplo:
 M = 100 (4 decimal)
 N = 010 (2 decimal)
 
 M-N =>  100 + Complemento a 1 de N = 100 + 101 = 1001
         a 1001 le quitamos el acarreo quedando => 001 y le sumamos 1 => 010
         obteniendo así el resultado de  M-N = 010 (2 decimal)
 N-M =>  010 + Complemento a 1 de M = 010 + 011 = 101
         N-M = -( Complemento a 1 de 101)= -010 (-2 en decimal)
```

## Módulo Ca1 en IceStudio

En la siguiente figura se muestra el módulo realizado para calcular el Ca1 de un número binario de 8 bits:  

![Ca1 binario 8 bits](./imagenes/Ca1 module.jpg)  

Mostramos aquí un ejemplo usando dicho módulo de Ca1:

![Ejemplo Ca1](./imagenes/Ca1 Example01.jpg) 

## Módulo Ca2 en IceStudio

Igualmente se crea un módulo para realizar el Ca2 ( Ca2 = Ca1+1 ) de un número binario de 8 bits:

![Ca2 Module](./imagenes/Ca2 Module.jpg)  

Mostramos un ejemplo de dicho módulo:  

![Ejemplo Ca2](./imagenes/Ca2 Example01.jpg)  

Podemos encontrar los diferentes módulos realizados para IceStudio en:  

[Modulos Maths](https://github.com/jospicant/IceStudio/tree/master/IceStcik/Math/Math%20Modules)
[Ejemplos Maths](https://github.com/jospicant/IceStudio/tree/master/IceStcik/Math/Math%20Examples)



