# ESP32 Numitron OTA Watch

<center>

|         MAIN          |
| :-------------------: |
| [[/images/1.0/2.jpg]] |
| [[/images/1.0/3.jpg]] |

|             TOP              |             BOTTOM             |
| :--------------------------: | :----------------------------: |
| [[/images/1.0/numitron.png]] | [[/images/1.0/numitron_b.png]] |

|         Schematic          |
| :------------------------: |
| [[/eagle/1.0/1.0_sch.png]] |

</center>

## Files

[**Schematic, Board, Images and gcode**](eagle/1.0/1.0.zip)

[**CAM Data**](eagle/CNC/1.0_Numitron.zip)

[**STL for Case**](https://www.thingiverse.com/thing:3886605)

## Material

### General

| Part             | Name                      |
| ---------------- | ------------------------- |
| Soldering Iron   | TS100                     |
| Solder           | 0.1mm                     |
| Flashing         | CP2102 UART               |
| Software         | PlatformIO                |
| PCB Manufacturer | CHINESE/GERMAN (Whatever) |

### Consumable Material

| Part        | Name                                                                               |
| ----------- | ---------------------------------------------------------------------------------- |
| Heatsink    | Raspberry Pi Processor                                                             |
| 2x Heatsink | [Watterott](https://shop.watterott.com/SilentStepStick-Kuehlkoerper-145-x-15-x-13) |

## BOM

| Quantity | Parts                                                                                                                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1        | [Mouser Project](https://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=97180e14ba)                                                                                                                            |
| 4        | [Numitorns](http://www.tube-tester.com/sites/nixie/data/IV-9/iv-9.htm)                                                                                                                                                    |
| 1        | [ON/OFF Switch](https://www.alibaba.com/product-detail/NEW-ORIGINAL-handle-SS12D03G3-3p2t-90_60638563576.html)                                                                                                            |
| 3        | [S2B-PH-SM4-TB](https://www.voelkner.de/products/697323/JST-Einbau-Stiftleiste-Standard-PH-Polzahl-Gesamt-2-Rastermass-2mm-S2B-PH-SM4-TB-LF-SN.html?ref=43&gclid=EAIaIQobChMIic6mu5X25AIV1ud3Ch2b0w_iEAQYASABEgIvrfD_BwE) |
| 4        | [GS 16 IC-Sockel](https://www.reichelt.de/ic-sockel-16-polig-doppelter-federkontakt-gs-16-p8208.html?PROVID=2788&gclid=EAIaIQobChMIs5jA6Lv45AIVgcreCh34XAt-EAQYAiABEgJsSPD_BwE&&r=1)                                      |

## Issue

First things first. Sorry but I found a mistake on my PCB design. Here is an image that is showing you to tracks that are connected. This should not be the case. Please use a boxcutter to sepereate the two. If you do not have a calm hand use a wire after seperating the two.

[[/images/1.0/numitron_clock_mistake1.jpg]]

## Heat Sink

Please attache 2 Watterott heat sinks at the back of the PCB (of AMS1117) and one (Raspberry Pi heatsink) on top of the AMS1117.

## Further instructions

Please have a look at the CNC page. How to flash the firmeware on the ESP32 will be explained in there.
