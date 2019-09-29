# ESP32 Numitron OTA Watch

<center>

|              MAIN              |
| :----------------------------: |
| [[/images/CNC/photo_main.jpg]] |
|   [[/images/CNC/photo1.jpg]]   |

|             TOP              |             BOTTOM             |
| :--------------------------: | :----------------------------: |
| [[/images/CNC/numitron.png]] | [[/images/CNC/numitron_b.png]] |

|         Schematic          |           Board            |
| :------------------------: | :------------------------: |
| [[/eagle/CNC/CNC_sch.png]] | [[/eagle/CNC/CNC_brd.png]] |

</center>

# Files

[**Schematic, Board, Images and gcode**](eagle/CNC/CNC.zip)

[**CAM Data**](eagle/CNC/CNC_Numitron.zip)

# How to Mill

You have to Create a two sided PCB which makes things a lottle bit more triky but more fun ;). Do not forget to level before milling top and bottom. I created the gcode with [flatcam](http://flatcam.org/). For milling I build my one CNC machine (if you are interested in the project mail me :)) and used [bCNC](https://github.com/vlachoudis/bCNC) for sending gcode to [grbl](https://github.com/grbl/grbl/wiki) on my ArduinoUNO.

| Gcode File                   | Info | Order of production |
| ---------------------------- | ---- | :-----------------: |
| Alignment Drills_cnc         | Tx   |          1          |
| copper_top.gbr_iso_cnc       | Gnd  |  (pre leveling) 2   |
| drill_1_16.xln_cnc           | Gnd  |          3          |
| copper_bottom.gbr_iso_cnc    | Gnd  |  (pre leveling) 4   |
| copper_bottom.gbr_cutout_cnc | Rx   |          5          |

# Flashing

In order to flash the code onto the ESP32 I used a CP2102 UART.
Connect:

| Pin CP21202 | PCB |
| ----------- | --- |
| Rx          | Tx  |
| Tx          | Rx  |
| Gnd         | Gnd |

When you start flashing from **PlatformIO** press **RST** and **PRGM** Button and release one after the other (can not remember exactly which order it was, try it out). And then after flashing press the Prgm Button. Now the Programm should run. If you configuerd the **SSID** and **PSW** correct the Time on the Segments should show up.

# Note

The PCB you will find here will look a little bit different from my design. Since I found out that I could not use some pins on my ESP32 and had to connect it in a different way. That should not effect the design you will find here because I changed the pins and routet the needed wires new.

- The 0.1mm engraving bit is doing 3 passes along the tracks
- When the CNC is drilling holes it will stop after every hole diameter change so you can change the tool if you like (I only changed 1mm for ICs and 0.6 for throughcontacting)
- I used the 2mm milling bit for the cutout of the PCB
- **Please not that the AMS1117 is getting hot and sufficient cooling is needed!**
