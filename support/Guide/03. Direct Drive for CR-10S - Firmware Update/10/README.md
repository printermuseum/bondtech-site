<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 03. Direct Drive for CR-10S - Firmware Update - Step By Step Guides

# 03. Direct Drive for CR-10S - Firmware Update

![03. Direct Drive for CR-10S - Firmware Update](../../../pictures/sZrymcjVOqnD53Tr.jpg)

Difficulty

Moderate

Steps

7

Time Required

00:05:00 - 00:10:00

Sections

1

* [03. Direct Drive for CR-10S - Firmware Update](#s97)
  7 steps

Flags

0

* [Creality3D CR-10S](../../../c/Creality3D_CR-10S/index.html)

## Introduction

This Guide relates to this Direct Drive System for Creality CR-10S Upgrade Kit:

[https://www.bondtech.se/en/product/bondt...](https://www.bondtech.se/en/product/bondtech-creality3d-directdrive/ "https://www.bondtech.se/en/product/bondtech-creality3d-directdrive/")

To properly use the Bondtech Direct Drive for CR-10s one needs to update the firmware with our version. There are several reasons why we recommend our version, and the main one is the use of E3D's V6 Hot-End. This Hot-End is using a different kind of thermistor from the original one and will not show the right temperature on your display otherwise.

Another reason why we highly recommend you to change to Marlin 1.1.9 is because it enables Thermal Runaway Protection.

* E-Step value set to 415.
* Acceleration set to 500.
* Load/Unload Filament tweaks.
* Printer name set to "Bondtech CR-10s".

### Tools

* [![](../../../pictures/JSelYcuLmmJSGSEC.jpg)](../../../Item/Mini_USB/index.html)

  [Mini USB](../../../Item/Mini_USB/index.html)

  Cable

  [View](../../../Item/Mini_USB/index.html)

### Parts

No parts specified.

- ## [**Step 1** Download Firmware](#s97)

  ![Download  and unzip the new firmware:](../../../pictures/qPAucy2L4sOKmIAV.jpg)

  * Download and unzip the new firmware:
  * [Click here to download](https://github.com/BondtechAB/Bondtech-CR10s/tree/master/Firmware)
  * We have several Firmware versions in that folder, be sure you choose the one that best fits your 3D printer and setup (with or without BL Touch).
  * Click on your option and in the next page hit the Download button.
- ## [**Step 2** Connect Printer](#s98)

  ![Power on you printer and connect it to your computer using the Micro USB port.](../../../pictures/UhFDYjUxPVXcbI1U.jpg)

  * Power on you printer and connect it to your computer using the Micro USB port.
- ## [**Step 3** Check Your COM Port](#s99)

  ![Go to device manager and check what COM port your printer is running on.](../../../pictures/D6ZOtG2AFWhQiFid.jpg)

  * Go to device manager and check what COM port your printer is running on.
- ## [**Step 4** Open Cura ( 15.04.3 or newer version)](#s100)

  ![Open Cura.](../../../pictures/ljGQiZtVUxNd5XfV.jpg)

  * Open Cura.
  * This guide is using Cura 15.04.3, the version Creality3D is sending with the printer. Newer versions or other slicers can be used in similar way.
  * [You can download Cura 15.04.3 here](https://drive.google.com/file/d/1u2GTtlLXOl4rpASFrH8sDqBMI69mwpPq).
- ## [**Step 5** Machine Settings](#s101)

  ![Go to Machine  &gt; Machine settings in the drop down menu.](../../../pictures/f62VekfcoYQ25YNY.jpg)

  * Go to Machine > Machine settings in the drop down menu.
  * Set the Serial Port to the COM port your printer is using.
  * Set Baudrate to 115200.
  * Your Serial Port may be different from ours, check Step 3 to find out what port number your printer is using.
- ## [**Step 6** Install Custom Firmware](#s102)

  ![Go to Machine &gt; Install custom firmware in the drop down menu.](../../../pictures/JKuUvmVS5kktvFLS.jpg) ![Locate the firmware on your computer and press open.](../../../pictures/Kail63S6e5HhrVcM.jpg)

  ![](../../../pictures/JKuUvmVS5kktvFLS.jpg)

  ![](../../../pictures/Kail63S6e5HhrVcM.jpg)

  * Go to Machine > Install custom firmware in the drop down menu.
  * Locate the firmware on your computer and press open.
  * Ensure your printer is connected to the computer at all time during installation.
- ## [**Step 7** Finish!](#s103)

  ![Congratulation you have now updated your firmware.](../../../pictures/WBGx5OtOxhlqHgJh.jpg)

  * Congratulation you have now updated your firmware.
  * Move to the BL Touch guide if your printer has one.
  * Otherwise you are done and ready.
  * **Perform a bed levelling before using this new extrusion system.**
  * **DON'T FORGET**: Reduce Retraction Distance to 1mm and Retraction Speed to 35mm/s before start using the DDS.

Almost done!

Finish Line
