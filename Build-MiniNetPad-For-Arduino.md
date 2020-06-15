Building the board.

  I use LOW TEMP solder paste to give a bit more space for the top end temperature. I use a modified toaster oven for reflow.
  
  I do reflow twice.
  
  First round. Apply paste for the higher pin density chips and problem items then place the chips and items, then reflow.

  After reflow fix any solder bridges.

Board after first reflow.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/MiniNetPad_Pics/03_first_reflow.jpg?raw=true "03_first_reflow")

  Second round. Apply paste for resistors, capacitors, leds, etc, then add parts and reflow again.

Items not done with reflow are hand soldered after all reflows. SWD Jack, PowerJack, 3V Select Switch, 16 and 20 pin jacks, RJ45 Jack, Buzzer, Buzzer Pot, Reset Switch, TFT Jack.

  Board is built.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/MiniNetPad_Pics/04_finished_board_build.jpg?raw=true "04_finished_board_build")

  It takes me about 4 hours to hand build a board. Take it slow and be carefull.


Config solder jumpers on bottom of board.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/MiniNetPad_Pics/07_board_bottom_pads.jpg?raw=true "boardBottomjumpers")

The board is now ready for firmware to be installed.

Connect Atmel-ICE to board. White USB cable supplies power to the board only. Atmel-ICE can not supply power to the board.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/MiniNetPad_Pics/12_arduino_boot_burn_setup.jpg?raw=true "12_arduino_boot_burn_setup")

Start Arduino IDE and setup board and Programmer choice. Then Burn Bootloader.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/MiniNetPad_Pics/13_arduino_firmware_burn_bootloader.jpg?raw=true "13_arduino_firmware_burn_bootloader")

Output from burn operation.

![alt text](https://github.com/Sd4Projects/MiniNetPad/blob/master/MiniNetPad_Pics/14_arduino_firmware_burn_output.jpg?raw=true "14_arduino_firmware_burn_output")

