<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/23.%20Creality%203D%20CR-10S%20Pro%20-%20Firmware/48.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 23. Creality 3D CR-10S Pro - Firmware - Step By Step Guides

# 23. Creality 3D CR-10S Pro - Firmware

![23. Creality 3D CR-10S Pro - Firmware](../../../pictures/kRuHOGnMDZVIypON.jpg)

Difficulty

Moderate

Steps

7

Time Required

00:05:00 - 00:10:00

Sections

1

* [23. Creality 3D CR-10S Pro - Firmware](#s339)
  7 steps

Flags

0

* [Creality CR-10S Pro](../../../c/Creality_CR-10S_Pro/index.html)

## Introduction

This Guide relates to this Extruder for Creality CR-10S Pro Upgrade Kit:

[https://www.bondtech.se/sv/product/creal...](https://www.bondtech.se/sv/product/creality-cr-10s-pro-extruder-kit/ "https://www.bondtech.se/sv/product/creality-cr-10s-pro-extruder-kit/")

In order to properly the new BMG extruder some small adjustments to the firmware are necessary. The extruder is using a 3:1 gearing ratio, therefor the E-Step is adjusted to properly extrude the right amount of filament. Z-Max is lowered to avoid the X-Axis crashing into the printer. The new total height of the print area is 385 mm.

This guide shows how to flash a new firmware using Creality Slicer.

The firmware you can download below is based on Crealitys stock firmware to CR10s - Pro, V1.60.3. Here is a list of Bondtech specific changes.

DEFAULT\_AXIS\_STEPS\_PER\_UNIT { 80.00, 80.00, 400.00, **415.00** }.

Z\_MAX\_POS **385**

### Tools

* [![](../../../pictures/JSelYcuLmmJSGSEC.jpg)](../../../Item/Mini_USB/index.html)

  [Mini USB](../../../Item/Mini_USB/index.html)

  Cable

  [View](../../../Item/Mini_USB/index.html)

### Parts

No parts specified.

- ## [**Step 1** Download Firmware](#s339)

  * Download and unzip the new firmware:
  * **Do not use this firmware on Creality CR-10S Pro with the DDX Direct Drive eXtruder**
  * [Click here to download](../../../../downloads/bondtech_fw_CR-10sPro_V1.60.3.hex.zip "Bondtech firmware to use BMG as a bowden on CR-10S Pro")
- ## [**Step 2** Connect Printer](#s340)

  ![Power on you printer and connect it to your computer using the Micro USB port.](../../../pictures/YTK4HWELPRFMAGSS.jpg) ![Power on you printer and connect it to your computer using the Micro USB port.](../../../pictures/M3DxC5mgSBINfaV4.jpg)

  ![](../../../pictures/YTK4HWELPRFMAGSS.jpg)

  ![](../../../pictures/M3DxC5mgSBINfaV4.jpg)

  * Power on you printer and connect it to your computer using the Micro USB port.
- ## [**Step 3** Check Your COM Port](#s341)

  ![Go to device manager and check what COM port your printer is running on.](../../../pictures/D6ZOtG2AFWhQiFid.jpg)

  * Go to device manager and check what COM port your printer is running on.
  * If the COM port for your printer is missing you need to install new drivers. You can find them on the SD card Creality sent with the printer.
  * Path: Data\2. Software and Drive\Drive
- ## [**Step 4** Open Creality Slicer](#s342)

  ![Open Creality Slicer.](../../../pictures/3khq4KyKuTHXkUgW.jpg)

  * Open Creality Slicer.
  * This guide is using Creality Slicer 1.2.2, the version Creality3D is sending with the printer. Newer versions or other programs that handle hex files can be used in similar way.
- ## [**Step 5** Machine Settings](#s343)

  ![Go to Machine  &gt; Machine settings in the drop down menu.](../../../pictures/uOGBmfsbLGepUi2S.jpg)

  * Go to Machine > Machine settings in the drop down menu.
  * Set the Serial Port to the COM port your printer is using.
  * Set Baudrate to 115200.
  * Your Serial Port may be different from ours, check Step 3 to find out what port number your printer is using.
- ## [**Step 6** Install Custom Firmware](#s344)

  ![Go to Machine &gt; Install custom firmware in the drop down menu.](../../../pictures/dFLTrjBWjRnFNKTD.jpg)

  * Go to Machine > Install custom firmware in the drop down menu.
  * Locate the firmware on your computer and press open.
  * Ensure your printer is connected to the computer at all time during this process.
  * If you get an error massage saying you cannot find the printer, you can reinstall the drivers for your printer .
  * Go to Device Manager, right click on your printers COM-port and select uninstall.
  * Disconnect the printer and restart computer. Next time you connect the printer your operating system will try to reinstall the drivers.
  * If you cannot find the COM-port go back to "Step 3".
- ## [**Step 7** Finish!](#s345)

  ![Congratulation you have now updated your firmware.](../../../pictures/KPtIJdBxnmGbJEaQ.jpg)

  * Congratulation you have now updated your firmware.
  * If you missed adjusting the stepper current, you can follow our guide: [Creality 3D CR-10S Pro - Stepper Current Adjustment](../../22.%20Creality%203D%20CR-10S%20Pro%20-%20Stepper%20Current%20Adjustment/47/index.html)

Almost done!

Finish Line
