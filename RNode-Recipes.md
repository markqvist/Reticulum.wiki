This page has some recipes for building complete RNodes based on common LoRa Hardware

## Tips 
### Finding cases for your LoRa board

You can find cases to print for LoRa devices on sites like [Printables](https://www.printables.com), [Thingiverse](https://www.thingiverse.com), [Yeggi](https://www.yeggi.com) 

### Finding antennas

DigiKey is an electronics distributor that has a section for RF antennas that you can use with LoRa. You can filter antennas by frequency and most products listed will provide you with a datasheet that shows the SWR range. 

## Builds

### [Unsigned.io Handheld RNode](https://unsigned.io/guides/2023_01_14_Making_A_Handheld_RNode.html)
![image](https://github.com/user-attachments/assets/6e9b150c-f696-4747-99b4-388d2ef4c344)

https://unsigned.io/guides/2023_01_14_Making_A_Handheld_RNode.html

### LilyGo LoRa32 V2.1 RNode - Simple case
![P1010751-f000252](https://github.com/user-attachments/assets/6e3555d0-44cb-4519-bf1c-5d5659a02c0b)


This build uses the LilyGO LoRa V2.1 to make a complete battery powered RNode using a simple 3D printed case that fits together with no screws required.

![P1010791](https://github.com/user-attachments/assets/614b8462-5228-482d-a06e-17f7961cb913)

https://www.printables.com/model/419876-case-for-lilygo-lora-ttgo-t3-v16-case

The case, made by antirez on Printables is a simple snap fit enclosure that is printed in two pieces. 

For best quality and strength of your print, PLA+ or PETG is recommended. PLA+ is the easiest to work with on most consumer printers and provides moderate temperature resistance and strength. 

The case fits several types of 3.7 LiPo batteries. The one I used is a 1100 mAh 3.7v battery from brand MakerFocus. The batteries dimensions are 50 mm * 30 mm * 7 mm 

**When connecting batteries to any LoRa device, always check that the polarity on the Micro JST connector matches that on the board**. If they are mismatched, [you can reverse the polarity on the socket of the MicroJST connector to match that of your board by simply swapping the wires](https://www.youtube.com/watch?v=za-azgbZor8)
