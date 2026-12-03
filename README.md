# G1EXT_P3Adpt
**Sega Genesis EXT Port Joypad Adapter (Player 3)**

[EagleSoft Ltd. webpage](https://www.eaglesoftltd.com/retro/genesis/hardware-projects/gextp_adpt)

![Sega Genesis EXT Port Joypad Adapter](Media/EXT_JpadAdpt.jpg)
![AutoDesk Fusion layout](Media/G1Ext_p3Adpt_Layout.png)
<img src="Media/OSHPark_Front.png" alt="PCB Top" width="25%">
<img src="Media/OSHPark_Back.png" alt="PCB Bottom" width="25%">

## Introduction

The **Sega Genesis EXT Port Joypad Adapter** is an electronics kit designed by GenesisDoes of [EagleSoft Ltd](https://www.eaglesoftltd.com/). It is a Sega Genesis joypad adapter for the EXT Port as found on the back of certain Sega Genesis console models/revisions, and serves as a **Player 3** joypad port in software. Software such as the [Sega Music Joystick Demo](https://backup.segakore.fr/genesiscollective/ShowPage0000000002AA4F3C30.htm) can poll this port as player 3 and can be used to test the functionality of this adapter. Homebrew developers and ROM hackers can also add Player 3 support into their game, or upto 12-player support using x3 Sega Team Players.

[Video playlist](https://youtube.com/playlist?list=PLbVJaK7ps0SQ&si=11yt_gGeClObqJ5p)

This kit uses 2 speciality DE-9 male connectors without the screw terminal wings, making the adapter fit snuggly into the narrow hole meant for the EXT Port. It also includes mechanical screws and standoffs to elevate the adapter up to the height of the EXT Port. 


**The project includes:**
- [AutoDesk Fusion](https://www.autodesk.com/products/fusion-360/overview) electronics schematic
- [Modified component library](Fusion/Connector_D-Sub-MOD.flbr) for connector components
- [ZIP file](Fusion/G1EXT_P3Adpt_OSHPark.zip) of the PCB ready for manufacture at [OSHPark.com](https://oshpark.com/) .


Within software using the adapter, joypad accessories can be polled regularly through the port like with normal joypad ports; however it has its own I/O port memory addresses.

**Memory addressses:**
- **Parallel Mode (joypads)**
  - Data - ($A10006).w
  - Control - ($A1000C).w
- **Serial Mode**
  - TxData - ($A1001A).w
  - RxData - ($A1001C).w
  - Serial Control - ($A1001E).w


**EXT Port availability (Sega Genesis console models and revisions):**
- **Sega Genesis Model 1 revisions**
  - Older revisions have the port installed
  - Newer revisions have a footprint but no port installed
    - Can solder in a DE-9 connector and pull-up resistors
  - Final revisions have no footprint (requires hardware mod to restore)
- **JVC Wondermega (Victor RG-M1)** and **Sega HWM-5010**
- **Sega Teradrive PC**
- Most other console models/revisions can be hardware modded
  - To install an EXT Port
  - Depending on ASIC chipset used

For full details about the availability of the EXT Port, which console models and revisions can be hardware modded to restore it, what games use the EXT Port and on how, please see this [ConsoleMods.org article](https://consolemods.org/wiki/Genesis:List_of_Games_Using_the_EXT_Port). 

## Building the kit
- [AutoDesk Fusion project files](G1EXT_P3Adpt\Fusion)
- [BOM parts list](Fusion/BOM.txt)
- [Instructions manual](Manual_Doc/Documentation.pdf)

## Purchasing a kit package
The kit can be purchased through:
- Directly via EagleSoft Ltd's [eBay page](about:blank)
- Retro gaming resellers 
  - [Seller 1](about:blank)
  - [Seller 2](about:blank)