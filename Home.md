Welcome to the pcb2gcode wiki!

This version of the original pcb2gcode project can be used to insolate with a laser a sensitive PCB.
We can also add custom start and stop command (added when the mill is turning on and off) 
I use M107 command to turn OFF the laser and M106 S255 to turn it ON because my laser is plugged in the fan output of my 3D printer.

Output has been tested with the firmware of my uDelta

A new feature to set an x and y offset has been made for "calibration" purpose.

I also work on a cmake version of this project to have a library instead of a complete program (even if the program which used the lib is built).