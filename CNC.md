# CNC PCB

<center>

|              MAIN              |
| :----------------------------: |
| [[/images/CNC/photo_main.jpg]] |
|   [[/images/CNC/photo1.jpg]]   |

|             TOP              |             BOTTOM             |
| :--------------------------: | :----------------------------: |
| [[/images/CNC/numitron.png]] | [[/images/CNC/numitron_b.png]] |

|         Schematic          |
| :------------------------: |
| [[/eagle/CNC/CNC_sch.png]] |

</center>

## Files

[**Schematic, Board, Images and gcode**](eagle/CNC/CNC.zip)

[**CAM Data**](eagle/CNC/CNC_Numitron.zip)

## Parts

### General

| Part              | Name                |
| ----------------- | ------------------- |
| Soldering Iron    | TS100               |
| Solder            | 0.1mm               |
| Flashing          | CP2102 UART         |
| Software          | PlatformIO          |
| PCB CNC with grbl | Bought or self made |

### Milling

| Part          | Name  |
| ------------- | ----- |
| Drilling Bit  | 0.6mm |
| Drilling Bit  | 1mm   |
| Engraving Bit | 0.1mm |
| Milling Bit   | 2mm   |

### Consumable Material

| Part                       | Name                   |
| -------------------------- | ---------------------- |
| Wire for throughcontacting | 0.6mm                  |
| Heatsink                   | Raspberry Pi Processor |

## BOM

| Quantity | Parts                                                                                                                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1        | [Mouser Project](https://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=97180e14ba)                                                                                                                            |
| 4        | [Numitorns](http://www.tube-tester.com/sites/nixie/data/IV-9/iv-9.htm)                                                                                                                                                    |
| 1        | [ON/OFF Switch](https://www.alibaba.com/product-detail/NEW-ORIGINAL-handle-SS12D03G3-3p2t-90_60638563576.html)                                                                                                            |
| 3        | [S2B-PH-SM4-TB](https://www.voelkner.de/products/697323/JST-Einbau-Stiftleiste-Standard-PH-Polzahl-Gesamt-2-Rastermass-2mm-S2B-PH-SM4-TB-LF-SN.html?ref=43&gclid=EAIaIQobChMIic6mu5X25AIV1ud3Ch2b0w_iEAQYASABEgIvrfD_BwE) |
| 4        | [GS 16 IC-Sockel](https://www.reichelt.de/ic-sockel-16-polig-doppelter-federkontakt-gs-16-p8208.html?PROVID=2788&gclid=EAIaIQobChMIs5jA6Lv45AIVgcreCh34XAt-EAQYAiABEgJsSPD_BwE&&r=1)                                      |

## How to Mill

You have to Create a two sided PCB which makes things a lottle bit more triky but more fun ;). Do not forget to level before milling top and bottom. I created the gcode with [flatcam](http://flatcam.org/). For milling I build my one CNC machine (if you are interested in the project mail me :)) and used [bCNC](https://github.com/vlachoudis/bCNC) for sending gcode to [grbl](https://github.com/grbl/grbl/wiki) on my ArduinoUNO.

| Gcode File                   | Info | Order of production |
| ---------------------------- | ---- | :-----------------: |
| Alignment Drills_cnc         | Tx   |          1          |
| copper_top.gbr_iso_cnc       | Gnd  |  (pre leveling) 2   |
| drill_1_16.xln_cnc           | Gnd  |          3          |
| copper_bottom.gbr_iso_cnc    | Gnd  |  (pre leveling) 4   |
| copper_bottom.gbr_cutout_cnc | Rx   |          5          |

## Flashing

In order to flash the code onto the ESP32 I used a CP2102 UART.
Connect:

| Pin CP21202 | PCB |
| ----------- | --- |
| Rx          | Tx  |
| Tx          | Rx  |
| Gnd         | Gnd |

When you start flashing from **PlatformIO** press **RST** and **PRGM** Button and release one after the other (can not remember exactly which order it was, try it out). And then after flashing press the Prgm Button. Now the Programm should run. If you configuerd the **SSID** and **PSW** correct the Time on the Segments should show up.

## Note

The PCB you will find here will look a little bit different from my design. Since I found out that I could not use some pins on my ESP32 and had to connect it in a different way. That should not effect the design you will find here because I changed the pins and routet the needed wires new.

- The 0.1mm engraving bit is doing 3 passes along the tracks
- When the CNC is drilling holes it will stop after every hole diameter change so you can change the tool if you like (I only changed 1mm for ICs and 0.6 for throughcontacting)
- I used the 2mm milling bit for the cutout of the PCB
- **Please not that the AMS1117 is getting hot and sufficient cooling is needed!**
