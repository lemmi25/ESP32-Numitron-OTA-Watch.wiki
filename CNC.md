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

# Note

The PCB you will find here will look a little bit different from my design. Since I found out that I could not use some pins on my ESP32 and had to connect it in a different way. That should not effect the design you will find here because I changed the pins and routet the needed wires new.

- The 0.1mm engraving bit is doing 3 passes along the tracks
- When the CNC is drilling holes it will stop after every hole diameter change so you can change the tool if you like (I only changed 1mm for ICs and 0.6 for throughcontacting)
- I used the 2mm milling bit for the cutout of the PCB
- **Please not that the AMS1117 is getting hot and sufficient cooling is needed!**
