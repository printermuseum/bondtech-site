<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/00.%20Bondtech%20Prusa%20i3%20-%20Firmware%20Update/44.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 00. Bondtech Prusa i3 - Firmware Update - Step By Step Guides

# 00. Bondtech Prusa i3 - Firmware Update

![00. Bondtech Prusa i3 - Firmware Update](../../../pictures/Kn1CCUeeReSMyoMH.jpg)

Difficulty

Very easy

Steps

6

Time Required

00:04:00 - 00:08:00

Sections

1

* [00. Bondtech Prusa i3 - Firmware Update](#s297)
  6 steps

Flags

0

* [MK2.5S and MK3S](../../../c/MK2.5S_and_MK3S/index.html)

## Introduction

This Guide relates to these Prusa i3 Upgrade Kit:

[https://www.bondtech.se/en/product-categ...](https://www.bondtech.se/en/product-category/upgrade-kits/prusa/ "https://www.bondtech.se/en/product-category/upgrade-kits/prusa/")

You can read about all the changed made to the firmware here:

[https://www.bondtech.se/en/2019/09/12/fi...](https://www.bondtech.se/en/2019/09/12/firmware-updates-for-prusa/ "https://www.bondtech.se/en/2019/09/12/firmware-updates-for-prusa/")

The firmware is compatible with the following machines:

|  |
| --- |
| Prusa i3 **MK2.5** |
| Prusa i3 **MK2.5S** |
| Prusa i3 **MK3** |
| Prusa i3 **MK3S** |

- ## [**Step 1** Turn The Printer Back On](#s297)

  ![Reconnect the Power Cable](../../../pictures/C5GDcIMFdHZmgjKX.jpg) ![Turn  the printer ON.](../../../pictures/PhfR5AGheaYZRW4a.jpg) ![Turn  the printer ON.](../../../pictures/1Xamd1ZjgxIbwf3D.jpg)

  ![](../../../pictures/C5GDcIMFdHZmgjKX.jpg)

  ![](../../../pictures/PhfR5AGheaYZRW4a.jpg)

  ![](../../../pictures/1Xamd1ZjgxIbwf3D.jpg)

  * Reconnect the Power Cable
  * Turn the printer ON.
- ## [**Step 2** Connect The Printer To Your Computer](#s298)

  ![Locate the printer USB port](../../../pictures/PIUNeKW4QyTAxOaq.jpg) ![And connect it to your computer using a USB cable.](../../../pictures/DrMPlxNCaVJSstrV.jpg)

  ![](../../../pictures/PIUNeKW4QyTAxOaq.jpg)

  ![](../../../pictures/DrMPlxNCaVJSstrV.jpg)

  * Locate the printer USB port
  * And connect it to your computer using a USB cable.
- ## [**Step 3** Download Firmware (Bondtech Update)](#s299)

  ![Download the Firmware from the following link:](../../../pictures/EUEFsSIhooQ1XlLB.jpg)

  * Download the Firmware from the following link:
  * [Bondtech firmware](https://www.bondtech.se/en/2019/09/12/firmware-updates-for-prusa/)
- ## [**Step 4** Open Firmware With Prusa Slicer](#s300)

  ![Open Prusa Slicer](../../../pictures/sfhJrAQUvrIliiEH.jpg) ![Use the &quot;Configuration&quot; -&gt; &quot;Flash printer firmware&quot; option](../../../pictures/Uowxwhq6MZBOCJdh.jpg) ![Locate the file you previously downloaded and uncompressed.](../../../pictures/62DQbV22S6cJuyVf.jpg)

  ![](../../../pictures/sfhJrAQUvrIliiEH.jpg)

  ![](../../../pictures/Uowxwhq6MZBOCJdh.jpg)

  ![](../../../pictures/62DQbV22S6cJuyVf.jpg)

  * Open Prusa Slicer
  * Use the "Configuration" -> "Flash printer firmware" option
  * Locate the file you previously downloaded and uncompressed.
  * Select the Serial Port connecting to your printer and press Flash!
- ## [**Step 5** Firmware Update & Factory Reset](#s301)

  ![The Firmware Flasher will perform the update process.](../../../pictures/rqkR3N5f2B1wDbAS.jpg) ![Do not disconnect your printer while performing the firmware flash.](../../../pictures/NoEYVVkNvnncKbRD.jpg)

  ![](../../../pictures/rqkR3N5f2B1wDbAS.jpg)

  ![](../../../pictures/NoEYVVkNvnncKbRD.jpg)

  * The Firmware Flasher will perform the update process.
  * Do not disconnect your printer while performing the firmware flash.
  * Wait for the process to complete until the "Flash succeeded!" message shows in your screen.
  * Hit the close button and restart your printer.
  * **Almost done. Only one critical step left. Check below.**
- ## [**Step 6**](#s666)

  * **Perform a Factory Reset on your printer and choose ALL DATA to erase old values saved to the EEPROM.**
  * If you fail to do so, you will experience under-extrusion.
  * Follow Prusa's guide on how to do this here: [Prusa Factory Reset](https://help.prusa3d.com/article/SYvbQ66IXF-factory-reset)

Almost done!

The installation is almost done.

2 things are missing before you are ready to print:

1. Perform a Factory Reset;
2. We recommend to use a proper end script with at least 10mm filament retraction before the heater is turned off to avoid heat creep and filament jamming the hotend in between prints.

Conclusion

The installation is almost done.

2 things are missing before you are ready to print:

1. Perform a Factory Reset;
2. We recommend to use a proper end script with at least 10mm filament retraction before the heater is turned off to avoid heat creep and filament jamming the hotend in between prints.
