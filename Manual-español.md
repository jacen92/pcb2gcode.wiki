### NAME
pcb2gcode - command-line tool for engraving PCBs using CNCs

### SYNOPSIS
**pcb2gcode** \[options\]

### DESCRIPTION
Este manual de documentos de páginas brevemente el comando pcb2gcode.

pcb2gcode es un programa que toma los archivos producidos normalmente por PCB (placa de circuito impreso) el diseño de herramientas, en particular, Gerber (RS-274X) y Excellon (una variante RS-274C) archivos como analizada por gerbv, y produce archivos que se pueden utilizar para controlar una CNC (control numérico por ordenador) fresadora. Estos archivos están en formato de código G (RS-274D / NGC) que se pueden leer, por ejemplo, por el sistema de EMC2 linuxcnc.

Cuando se ejecutan estos archivos, una herramienta de grabado se utiliza para eliminar la superficie de una placa de circuito de cobre, creando así zonas aisladas. En otro paso, los agujeros se perforan en el tablero en las posiciones adecuadas, y se pueden cortar en otro paso. (Para cada paso, se crea un archivo de salida separada.)

### OPCIONES

Este programa siguen la sintaxis de línea de comandos GNU, con opciones largas comenzando con dos guiones ('--'). Un resumen de las opciones se incluye a continuación.

En lugar de pasar todas las opciones en la línea de comandos, casi todas las opciones se pueden almacenar en un archivo llamado **millproject**. Allí, las opciones se dan uno por línea como pares opción=valor (sin los dos guiones), y pueden ser separados por líneas en blanco y comentaron (todo después de un carácter '#' se trata como un comentario). Las opciones que no tienen un argumento (como métrica) se introducen como opción=true u opción=1.

A no ser configurado de otra manera, los valores numéricos están en unidades de pulgadas y pulgadas/minuto. Cuando la opción --metric se da, están en mm y mm/minuto.

**--front** _filename.gbr_ <br>
Grabe la parte frontal de acuerdo con el archivo dado (típicamente usado en tablas de dos caras).

**--back** _filename.gbr_ <br>
Grabe la parte de atrás de acuerdo con el archivo dado.

**--outline** _filename.gbr_ <br>
Cortar la junta a la forma expuesta en el archivo dado. Normalmente, sólo hay un polígono en este archivo Gerber. Alternativamente, este archivo puede contener una cadena de línea cerrada (ver **--fill-outline**).

**--drill** _filename.cnc_ <br>
Convertir el archivo dado (que contiene tamaños de perforación y posiciones) a G-code.

**--preamble-text** _filename_ <br>
archivo gcode de comienzo, insertada al principio como un comentario. Todo el paréntesis redondo se convertirá en paréntesis en ángulo (debido a las limitaciones de comentarios gcode). Usted puede usar esto para incluir el encabezado de la licencia en la parte superior de los archivos de salida gcode.

**--preamble** _filename.ngc_ <br>
archivo preámbulo gcode, inserta en el comienzo

**--postamble** _filename.ngc_ <br>
archivo postámbulo gcode, insertada antes M9 y M2

**--g64** _unit_ <br>
máxima desviación de la trayectoria de la herramienta, esta opción anula cálculo interno

Por cada opción "**--x**" que tiene un nombre de archivo, hay una opción **--x-output** que especifica dónde se guarda el código G resultante, el impago de x.gbr. En lugar de dar el nombre de cada archivo de salida, la opción **--basename** se puede utilizar; el nombre base se utilizará como un prefijo a los nombres de archivo de salida por defecto. También puede especificar el directorio de salida con **--output-dir**; si no se especifica, los archivos de salida se creará en el directorio actual.

Los parámetros que definen el grabado son:

**--zwork** _unit_ <br>
coordenada Z a la que graba

**--zsafe** _unit_ <br>
Coordenada Z para lo movimiento libre entre los pasos de grabado

**--mill-feed** _unit/minute_ <br>
velocidad de grabado (la velocidad horizontal)

**--mill-speed** _rpm_ <br>
velocidad mintras graba (revoluciones por minuto)

**--offset** _unit_ <br>
distancia en la que el movimiento de la herramienta será principio de los contornos en el archivo Gerber para ser grabado. Si esta distancia no puede ser satisfecha porque las áreas de cobre están demasiado cerca, una advertencia se imprimirá y la línea se dibuja entre las áreas. Este comportamiento puede ser utilizado para obtener las áreas de estilo de Voronoi (maximo cobre); Basta con establecer el desplazamiento en un valor grande (como 2.5mm).

**--extra-passes** _number_ <br>
el número de pasadas aislamiento adicionales. Para cada camino suplementario, el grabado es repetido con la anchura de compensación aumentó a media su valor original, creando el más amplio aislamiento áreas.

Los parámetros que definen la perforación son:

**--zdrill** _unit_ <br>
El valor de z abajo al cual será taladrado

**--zchange** _unit_ <br>
Coordenada de z para movimientos con la cabeza de taladro

**--drill-feed** _unit/minute_ <br>
velocidad de incidencia para perforar (velocidad vertical)

**--drill-speed** _rpm_ <br>
velocidad de huso durante perforación (revoluciones por minuto)

**--milldrill** <br>
Con la opción **- milldrill**, la cabeza molida será usada taladrar los agujeros en el PCB. Se esconde al tamaño de la cabeza molida será taladrado con regularidad (posiblemente creando un agujero más grande que intencionado), otros agujeros son creados por moviendo la cabeza en círculos que usan la comida y parámetros infeed usados en el recorte. 

**--drill-front** <br>
use las coordenadas del lado superior para perforar en vez de las coordenadas del lado inferior.

**--onedrill** <br>
use sólo un tamaño de perforación.

**--nog81** <br>
sustituya G81 por G0+G1. Esta opción hace el gcode compatible con el final bajo cnc reguladores (como grbl), pero también lo hace más grande y menos limpio

El recorte de contorno toma otro juego de opciones:

**--cutter-diameter** _unit_ <br>
ascienda a media del cual el camino de instrumento es el principio de la forma en el archivo de contorno

**--zcut** _unit_ <br>
Coordenada de z que indica donde el contorno que corta finales

**--cut-feed** _unit/minute_ <br>
feed rate at which outline cutting takes place (horizontal speed)

**--cut-speed** _rpm_ <br>
spindle speed during outline cutting (rounds per minute)

**--cut-infeed** _unit_ <br>
maximum Z distance that is cut away in a single pass (positive value; if less then zcut's value, there will be more than one pass)

**--fill-outline** <a name="fill-outline"></a><br>
If **--fill-outline** is given, it is assumed that the outline file contains not a polygon but a closed chain of lines. The board will be cut along the centres of these lines.

**--outline-width** _unit_ <br>
thickness of the lines that form the outline (if **--fill-outline** is given)

**--cut-front** <br>
cut from the front side. Default is from the back side

**--bridges** _unit_ <br>
add bridges with the given width to the outline cut. **--bridgesnum** bridges will be created for each outline closed line. This option requires **--optimise**

**--zbridges** _unit_ <br>
bridges heigth (Z-coordinates while engraving bridges, default to zsafe)

**--bridgesnum** _number_ <br>
sets the numer of bridges to be created (**--bridgesnum** bridges for each closed line)

The autoleveller feature allows you to mill your project on a surface that isn't at exactly the same height in every point. To use the autoleveller feature you need a probe tool connected to your machine. The autoleveller process is composed by two parts:

 * Initial probing, where the machine "probes" a grid of points and save their heights
 * Actual milling, identical to the standard process, but with an additional Z-correction (based on a bilinear interpolation of the probed points)

Unfortunately each control software (LinuxCNC, Mach3, ...) uses different gcodes for the probing, the parameters and the macros, therefore the output gcode won't be software-independent, and you have to choose the used software with the proper argument.

**--al-front** <br>
enable the autoleveller for the front side

**--al-back** <br>
enable the autoleveller for the back side

**--software** _software_ <br>
the height probing commands are different from software to software. Use this option to select the used software; currently supported softwares are _LinuxCNC_, _Mach3_, _Mach4_ and _custom_. With _custom_ you can specify _al-probecode_, _al-probevar_ and _al-setzzero_, in order to generate gcode for an unsupported software. For compatibility reasons, the custom gcode is much bigger (3-4 times) than the gcode for a supported software.

**--al-x** _unit_ <br>
the width of the probing on the X axis. Higher values increase the levelling precision but also increases the probing time (but not the milling time)

**--al-y** _unit_ <br>
the width of the probing on the Y axis. Higher values increase the levelling precision but also increases the probing time (but not the milling time)

**--al-probefeed** _unit/second_ <br>
probe speed on the Z axis. Higher values decrease the probing time but also increase the wear of the probing tool

**--al-probe-on** _command(s)_ <br>
insert these commands at the start of the probing sequence. You can use this argument to add a M64/M65 command (LinuxCNC) to automatically enable the probe tool. Use a at sign (@) to insert a newline

**--al-probe-off** _command(s)_ <br>
insert these commands at the end of the probing sequence, replacing the standard M0 command. You can use this argument to add a M64/M65 command (LinuxCNC) to automatically disable the probe tool. Use a dollar sign ($) to insert a newline

**--al-probecode** _code_ <br>
custom Z probe code. For example, LinuxCNC uses _G38.2_ while Mach3, Mach4 and TurboCNC use _G31_. If unspecified, _G31_ will be used. This option is relevant only when **--software**=_custom_

**--al-probevar** _number_ <br>
custom Z probe code result variable. For example, LinuxCNC uses _5063_ while Mach3, Mach4 and TurboCNC use _2002_. If unspecified, _2002_ will be used. This option is relevant only when **--software**=_custom_

**--al-setzzero** _code_ <br>
custom gcode for setting the actual height as the zero of the Z axis. For example, LinuxCNC uses _G10 L20 P0 Z0_ while Mach3, Mach4 and TurboCNC use _G92 Z0_. If unspecified, _G92 Z0_ will be used. This option is relevant only when **--software**=_custom_

These options govern the general behavior of **pcb2gcode**:

**--optimise** <br>
optimise output gcode, reducing its output size up to 95%, while accepting a very little loss of precision

**--dpi** _dpi_ <br>
resolution used internally (defaults to 1000). If the software freezes during the layer exporting, try to increasethe dpi value. Sane values for dpi are 1000/2000 for through-hole PCBs and 2000/4000 dpi for SMD PCBs.

**--mirror-absolute** <br>
mirror operations on the back side along the Y axis instead of the board center, which is the default

**--svg** <br>
output SVG file (EXPERIMENTAL)

**--metric** <br>
use metric units for parameters. Does not affect output code

**--metricoutput** <br>
use metric units for output code

**--zero-start** <br>
set the starting point of the project at (0,0). With this option, the projet will be between (0,0) and (max_x_value, max_y_value) (positive values)

The only options that can't be used in the _millproject_ file are the common ones and noconfigfile: 

**--noconfigfile** <br>
Disable the parsing of the millproject file. Use this option if you want to manually pass all the arguments as command line parameters

**-?, --help** <br>
Show summary of options.

**-v, --version** <br>
Show version of program.

### SEE ALSO
**gerbv**(1),
**pcb**(1).

For further information about **pcb2gcode**, see the project wiki http://sourceforge.net/apps/mediawiki/pcb2gcode/.

### AUTHOR
pcb2gcode was written by Patrick Birnzain, loosely based on an earlier program of the same name by Jeff Prothero (Cynbe ru Taren), which in term was based even more loosely on Matthew Sager's gerber_to_gcode.

This manual page was written by chrysn &lt;chrysn@fsfe.org&gt; and Nicola Corna &lt;nicola@corna.info&gt; for the Debian project (and may be used by others).