# Complemento de un número

El complemento de un número en el mundo digital se usa para **simplificar las operaciones de resta y manipulaciones lógicas**. Tenemos dos tipos de complementos para cada sistema de **base-r**:  
- Complemento *"radix"*: complemento "*r's*" (Para binario base 2 --> *"2's"* )
- Complemento de *"radix disminuido"*: complemento *"(r-1)"* (Para binario base 2 -->*"1's"*)

### Complemento *"Radix disminuido"** 

Dado un número de **base N** que tiene **n dígitos**, el complemento **(r-1)'s** del número N se define como:  
```language
 **(r-1)'s = (r^n - 1)- N**
```
```language
para un número decimal N con base 10 --> r-1=9  
9's = (10^n-1)-N
10^n = 1+ n ceros  --> 10^5 = 100000

```



