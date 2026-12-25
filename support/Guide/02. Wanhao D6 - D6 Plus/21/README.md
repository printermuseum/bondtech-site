<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/02.%20Wanhao%20D6%20-%20D6%20Plus/21.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 02. Wanhao D6 / D6 Plus - Step By Step Guides

# 02. Wanhao D6 / D6 Plus

![02. Wanhao D6 / D6 Plus](../../../pictures/3VY3H6nummwKgIRS.jpg)

Difficulty

Moderate

Steps

18

Time Required

00:10:00 - 00:15:00

Sections

1

* [02. Wanhao D6 / D6 Plus](#s107)
  18 steps

Flags

0

* [Bondtech > Wanhao](../../../c/Wanhao/index.html)

## Introduction

|  |  |
| --- | --- |
| This Guide relates to this Wanhao D6 Upgrade Kit: | [https://www.bondtech.se/en/product/wanha...](https://www.bondtech.se/en/product/wanhao-d6-kit/ "https://www.bondtech.se/en/product/wanhao-d6-kit/") |

This guide shows the installation process of our BMG upgrade kit for Wanhao D6.

The new extruder and motor have a different geometry compared to the original one so in order to avoid the print head crashing into the rear panel you should download and flash our custom made firmware. You can download the firmware [here:](https://github.com/BondtechAB/Wanhao/raw/master/Wanhao-D6/Marlin.ino.zip)

The following is changed from the default firmware.

* Set E-step to 415: #define DEFAULT\_AXIS\_STEPS\_PER\_UNIT{80,80,400,415}
* Set Max Y axis to 183mm: #define Y\_MAX\_POS 183
* Reverse direction of extruder motor: #define INVERT\_E0\_DIR true

For the Plus (or MK2) model you can download the firmware [here](../../../../downloads/firmware/wanhao/bondtech_fw_WD6v2.4_E0reverse.zip)

On some printers it is necessary to add an O-ring to the plastic parts that activates the end stop in y-axis as the extruder otherwise can hit the frame when doing a homing to y zero. You can find the Guide at the Parts section below.

***After installing the new firmware***

*perform a "**Restore to factory defaults"** from the LCD panel to make sure the new values are used.*

After the Factory Reset, **don’t forget to level your build plate.**

### Tools

* [![](../../../pictures/EMNCdiNX2VKHMtCH.jpg)](../../../Item/M2.0_Hex_Key/index.html)

  [2.0mm Hex Key](../../../Item/M2.0_Hex_Key/index.html)

  [View](../../../Item/M2.0_Hex_Key/index.html)
* [![](../../../pictures/SSkNDAkrxqjFosPp.jpg)](../../../Item/M2.5_Hex_Key/index.html)

  [2.5mm Hex Key](../../../Item/M2.5_Hex_Key/index.html)

  [View](../../../Item/M2.5_Hex_Key/index.html)

### Parts

* [End Stop Guide](../../../Item/End_stop_guide/index.html)

  https://www.bondtech.se/wp-content/uploads/2018/09/Bondtech-Wanhao-D6-Endstop-Y-axis.pdf

  [View](../../../Item/End_stop_guide/index.html)
* [Wanhao D6 Firmware](../../../Item/Wanhao_D6_Firmware/index.html)

  [View](../../../Item/Wanhao_D6_Firmware/index.html)

- ## [**Step 1** Turn Printer Off](#s107)

  [![

  ](../../igi/bondtech/nBNdElCWhgNZoF4R.medium)](https://support.bondtech.se/igo/video/bondtech/XQMZhjTAxSbDkGHm_MP4_1280.mp4)

  * Unload filamnent and turn of your printer!
- ## [**Step 2** Disconnect Flat Cable](#s108)

  [![

  ](../../igi/bondtech/2vFTDkDlwxOOGF5M.medium)](https://support.bondtech.se/igo/video/bondtech/6f3OWmD1cUnXNdb1_MP4_1280.mp4)

  * Discconnect the flat cable and remove the board cover.
- ## [**Step 3** Remove Board](#s109)

  [![

  ](../../igi/bondtech/BRX3QFAbLgtFj16t.medium)](https://support.bondtech.se/igo/video/bondtech/A3tpHQAZJvU32c1Z_MP4_1280.mp4)

  * Remove the 2 screws holding the breakout board using an 2,5mm Hex Key.
- ## [**Step 4** Move Board](#s110)

  [![

  ](../../igi/bondtech/HNQnJpwfdOHlCFM5.medium)](https://support.bondtech.se/igo/video/bondtech/XAL3Fp3jASAUTYjO_MP4_1280.mp4)

  * Put the board out of the way.
- ## [**Step 5** Remove Filament Guide](#s111)

  [![

  ](../../igi/bondtech/ZxQHYUsO22TMEiYN.medium)](https://support.bondtech.se/igo/video/bondtech/WsSvXdc1WqFSUOAt_MP4_1280.mp4)

  * Remove the top 2 screws holding the filament guide.
  * Save these for the new bracket.
- ## [**Step 6** Remove Stepper Motor](#s117)

  [![

  ](../../igi/bondtech/UvRbigpJaXXA6GUF.medium)](https://support.bondtech.se/igo/video/bondtech/hGtRItOyf5NcTRWL_MP4_1280.mp4)

  * Remove the two bottom screws that are holding the motor in place, using a 2.5 Hex key.
  * Hold the motor with one of you had to prevent it from falling.
- ## [**Step 7** Remove Mouting Bracket](#s118)

  [![

  ](../../igi/bondtech/eaHCFJJjbxlkc1aO.medium)](https://support.bondtech.se/igo/video/bondtech/nvYGCJu1hi2cuKUs_MP4_1280.mp4)

  * Remove the 2 screws that holding the mounting bracket.
- ## [**Step 8** Disassemble Original Extruder](#s119)

  [![

  ](../../igi/bondtech/ldQwcorSDw1mTFl2.medium)](https://support.bondtech.se/igo/video/bondtech/gD5nkG2diDMlsIQP_MP4_1280.mp4)

  * Disassemble the original extruder using a 2.0 mm Hex Key
- ## [**Step 9** Assemble New Stepper Motor](#s120)

  [![

  ](../../igi/bondtech/EGlbDiqVvaoWOlJZ.medium)](https://support.bondtech.se/igo/video/bondtech/2jYsGRVZuoPxJPeD_MP4_1280.mp4)

  * Assemble the new gear on your motor shaft.
  * Offset gear 1 mm from top of the shaft.
  * Notice the orientation of the gear!
- ## [**Step 10** Cable Order](#s121)

  ![THIS STEP IS NOT REQUIRED IF YOU ARE PLANNING TO UPDATE YOUR FIRMWARE WITH  OUR CUSTOM VERSION.](../../../pictures/lmfJQa5XvKxivtyl.jpg) ![Because we are using a geared extruder we need to change the position of the motor cable wires, otherwise the motor will rotate the wrong way.](../../../pictures/iyCZ4rUWud2NL54X.jpg) ![Use a sharp tool to press down the small locktab in the crimping contact to remove the 2 left most wires.](../../../pictures/ZvUX31dKSqBHLDCQ.jpg)

  ![](../../../pictures/lmfJQa5XvKxivtyl.jpg)

  ![](../../../pictures/iyCZ4rUWud2NL54X.jpg)

  ![](../../../pictures/ZvUX31dKSqBHLDCQ.jpg)

  * **THIS STEP IS NOT REQUIRED IF YOU ARE PLANNING TO UPDATE YOUR FIRMWARE WITH OUR [CUSTOM VERSION](../../../../en/knowledge-base/firmware-updates-for-wanhao/index.html).**
  * Because we are using a geared extruder we need to change the position of the motor cable wires, otherwise the motor will rotate the wrong way.
  * Use a sharp tool to press down the small locktab in the crimping contact to remove the 2 left most wires.
- ## [**Step 11** New Mouting Bracket](#s122)

  [![

  ](../../igi/bondtech/gpR4RDBeiBtZqWSN.medium)](https://support.bondtech.se/igo/video/bondtech/GgpxrkA12ry6BTq5_MP4_1280.mp4)

  * Use a 2.5mm Hex Key to mount the new bracket using the 2 original screws.
  * 2.5mm Hex Key
- ## [**Step 12** Mount Your BMG Extruder](#s123)

  [![

  ](../../igi/bondtech/UXe4kaLj6eZ4XTsd.medium)](https://support.bondtech.se/igo/video/bondtech/XPDc6fKEZELhNR2V_MP4_1280.mp4)

  * It is time to mount your new extruder. Guide the PTFE tube into the bracket.
- ## [**Step 13** Install Stepper Motor](#s124)

  [![

  ](../../igi/bondtech/b2MNEVoHkkf2YtGr.medium)](https://support.bondtech.se/igo/video/bondtech/K3Y3uuD4xH5A1S2Q_MP4_1280.mp4)

  * Mount your newly assembled stepper motor from the back.
- ## [**Step 14** Fastern Extruder](#s125)

  [![

  ](../../igi/bondtech/NcfGXQWtLjEkpRmr.medium)](https://support.bondtech.se/igo/video/bondtech/GcsSamMxWLJEGEJF_MP4_1280.mp4)

  * Fastern the extruder with 3x M3x35 using a 2,5mm Hex Key.
- ## [**Step 15** Install Board Holder](#s126)

  [![

  ](../../igi/bondtech/5JU65tVNuBTWKllv.medium)](https://support.bondtech.se/igo/video/bondtech/OxQ5qrIVULT1tpHv_MP4_1280.mp4)

  * Install the board holder to the new mouting bracket. Use 2 of your old screw and a 2.5mm hex key.
- ## [**Step 16** Connect Cables Part 1](#s127)

  [![

  ](../../igi/bondtech/1SQIXPsEPIpaAYJF.medium)](https://support.bondtech.se/igo/video/bondtech/llJAZKIlFrFk4UGI_MP4_1280.mp4)

  * Connect the stepper motor cable.
- ## [**Step 17** Mount Board.](#s128)

  [![

  ](../../igi/bondtech/R2kq52FZAqmK1Lri.medium)](https://support.bondtech.se/igo/video/bondtech/NHCL2lSVdsJvTJA2_MP4_1280.mp4)

  * Install the board to the extruder with the 2 original screws. Tighten them using a 2.5mm hex key.
  * Connect the flat cable and place the cover on top of the board.
- ## [**Step 18** Change E-step](#s129)

  ![Congratulation! You are done with the installation.](../../../pictures/C2dIFWXWHdQHurkM.jpg)

  * Congratulation! You are done with the installation.
  * To work with our extruder upgrade **you need to perform some updates on your firmware**.
  * [Click here](../../../../en/knowledge-base/firmware-updates-for-wanhao/index.html) **to** visit the page where you can **download our custom firmware**.
  * After installing the new firmware **perform a "Restore to factory defaults"** from the LCD panel to make sure the new values are used.
  * After the Factory Reset, don’t forget to **level your build plate**.

Almost done!

Finish Line
