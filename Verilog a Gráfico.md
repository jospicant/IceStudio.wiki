## Gráficos con Yosys

En resumen, para poder visualizar un gráfico extraido con Yosys podemos seguir estos pasos:

Dado un fichero Icestudio (o directamente desde el fichero verilog *.v ):

<b>Ejem01.ice</b>

Realizo la exportación a Verilog obteniendo:

<b>Ejem01.v</b>

Para comprender un poco más la forma en la que exporta Icestudio un fichero *.ice a *.v se puede visitar el documento <b>IceStudio Exportación a Verilod</b> dentro del wiki.  
[IceStudio Exportación a Verilog](https://github.com/jospicant/IceStudio/wiki/IceStudio-Exportaci%C3%B3n-a-Verilog)

Ejecutando (desde línea de comandos por ejemplo "cmd" en windows ):
(Si usas windows, se puede ir  a la línea de comandos dentro de la carpeta deseada, explorando hasta la carpeta deseada  y pulsando "Control+shift+botón derecho" sobre la carpeta deseada y seleccionar "Abrir ventana de comandos desde aquí")

<b>yosys -p "show" Ejem01.v</b> o con alguna opción más  
<b>yosys -p "proc; opt; show" Ejem01.v</b>

me crea un fichero:

<b>show.dot</b>

Instalando <b>"Graphviz"</b> (visor gráfico con el cual puedo dibujar
el resultado del fichero *.dot )  
[Descargar Graphviz](https://graphviz.gitlab.io)

Ejecuto:

<b>dot -Tpng  show.dot  -o  Ejem01.png </b>

obteniendo el dibujo en un fichero *.png

Si uso:

<b>yosys -p "write_json Ejem01.json" Ejem01.v</b>

me creará un fichero:

<b>Ejem01.json</b>

Instalando <b>nodejs</b>  
[Descarga Nodejs](https://nodejs.org/es)

Instalando <b>"netlistsvg"</b> que contiene una librería de componentes
svg más adecuados pordré ver mejor el esquema creado.  
[Github Netlistsvg](https://github.com/nturley/netlistsvg)


Ejecutando:

<b>node TuPath...\bin\netlistsvg Ejem01.json -o Ejem01.svg</b>

obtendremos un fichero *.svg muy adecuado que puede ser visualizado con <b>Inskcape</b> u otro similar.  
[Inskcape](https://inkscape.org/es/)

Aquí os podéis descargar los ficheros obtenidos del "Ejem01":  
[Ejem01](https://github.com/jospicant/IceStudio/tree/master/IceStcik/Curso%20Verilog/Yosys/Ejem01)

En el manual de Yosys hay mucha más información al respecto para utilizar más opciones interesantes.

[Manual Yosys](https://github.com/jospicant/IceStudio/wiki/yosys_manual.pdf)



