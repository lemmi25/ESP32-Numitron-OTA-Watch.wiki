# ESP32 Numitron OTA Watch

<center>

|         MAIN          |
| :-------------------: |
| [[/images/1.0/2.jpg]] |
| [[/images/1.0/3.jpg]] |

|             TOP              |             BOTTOM             |
| :--------------------------: | :----------------------------: |
| [[/images/1.0/numitron.png]] | [[/images/1.0/numitron_b.png]] |

|         Schematic          |           Board            |
| :------------------------: | :------------------------: |
| [[/eagle/1.0/1.0_sch.png]] | [[/eagle/1.0/1.0_brd.png]] |

</center>

# Files

[**Schematic, Board, Images and gcode**](eagle/1.0/1.0.zip)

[**CAM Data**](eagle/CNC/1.0_Numitron.zip)

[**STL for Case**](https://www.thingiverse.com/thing:3886605)

## Issue

First things first. Sorry but I found a mistake on my PCB design. Here is an image that is showing you to tracks that are connected. This should not be the case. Please use a boxcutter to sepereate the two. If you do not have a calm hand use a wire after seperating the two.

[[/images/1.0/numitron_clock_mistake1.jpg]]

## Heat Sink

Please attache 2 Watterott heat sinks at the back of the PCB (of AMS1117) and one (Raspberry Pi heatsink) on top of the AMS1117. 

## Further instructions

Please have a look at the CNC page. How to flash the firmeware on the ESP32 will be explained in there.
