If you wish to run CircuitPython.

  Check circuitpython_notes directory for info on installing circuitpython.
  
  I have only test circuit python blink program using the mu-editor, a lot more testing is needed.

**Setup Steps**

This build was done with bootloader-metro_m0-v3.3.0-adafruit.10.bin

To setup for CircuitPython config solder pads on bottom of MiniNetPad for Flash chip in CircuitPython mode.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/circuitpython_notes/Flash_Config_Options.jpg?raw=true "Flash_Config_Options")

Setup to burn bootloader for python support, using AtmelStudio and Atmel-ICE unit.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/circuitpython_notes/circuitpython_bin1.png?raw=true "circuitpython_bin1")

Program button result.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/circuitpython_notes/circuitpython_bin2.png?raw=true "circuitpython_bin2")

Once boot firmware program done, reboot MiniNetPad and METROBOOT disk ICON should appear.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/circuitpython_notes/circuitpython_binonly_disk.png?raw=true "circuitpython_binonly_disk")

Now to install CircuitPython, drop and drop version of CircuitPuthon you want onto METROBOOT. I used adafruit-circuitpython-metro_m0_express-en_US-4.1.2.uf2 for this build.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/circuitpython_notes/circuitpython_burnuf2.png?raw=true "circuitpython_burnuf2")

After reboot you should see a new disk icon CIRCUITPY.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/circuitpython_notes/circuitpython_uf2_disk.png?raw=true "circuitpython_uf2_disk")

CircuitPython should work on MiniNetPad now.
