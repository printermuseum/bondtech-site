<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/05.%20Creality%203D%20CR-10S%20Pro%20-%20Stepper%20Current%20Adjustment/77.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 05. Creality 3D CR-10S Pro - Stepper Current Adjustment - Step By Step Guides

# 05. Creality 3D CR-10S Pro - Stepper Current Adjustment

![05. Creality 3D CR-10S Pro - Stepper Current Adjustment](../../../pictures/5fVTfWZVdOCYdAKJ.jpg)

Difficulty

Moderate

Steps

8

Time Required

00:05:00 - 00:10:00

Sections

1

* [05. Creality 3D CR-10S Pro - Stepper Current Adjustment](#s1003)
  8 steps

Flags

0

* [DDX for Creality](../../../c/DDX_for_Creality/index.html)

## Introduction

This Guide relates to Creality3D CR-10S Pro Upgrade Kits:

[https://www.bondtech.se/en/product-categ...](https://www.bondtech.se/en/product-category/upgrade-kits/creality3d/ "https://www.bondtech.se/en/product-category/upgrade-kits/creality3d/")

This guide shows how to adjust the stepper driver current on the Creality3D CR-10S Pro.

The CR-10S Pro does not have a digiport adjustment to adjust the current for the stepper motors, instead it uses potentiometers that is manually adjusted to control the current for the stepper motors.

The Guide is compatible with the following machine:

|  |
| --- |
| **Creality3D CR-10S Pro** |

For printers that are using a controller that uses digiports (Ultimaker, Prusa I3 MK3/S etc.) the current for the motors can normally be set by M907 followed by the axis to set and the value in milliamps. To set the stepperdriver for the extruder to 700 mA then the following line can be used.

M907 E700

### Tools

* [![](../../../pictures/qirLXlZTjqOdUWgE.jpg)](../../../Item/Multimeter/index.html)

  [Multimeter](../../../Item/Multimeter/index.html)

  [View](../../../Item/Multimeter/index.html)
* [![](../../../pictures/ojt3tmcUPUrvq6eF.jpg)](../../../Item/Philips_Screwdriver/index.html)

  [Phillips Screwdriver](../../../Item/Philips_Screwdriver/index.html)

  [View](../../../Item/Philips_Screwdriver/index.html)

### Parts

No parts specified.

- ## [**Step 1** Turn Of Printer](#s1003)

  ![Turn of you printer.](../../../pictures/4pRxBYJXgEMLrKMk.jpg) ![Remove the power cable.](../../../pictures/gRAHTGmvgDQiGuZ4.jpg)

  ![](../../../pictures/4pRxBYJXgEMLrKMk.jpg)

  ![](../../../pictures/gRAHTGmvgDQiGuZ4.jpg)

  * Turn of you printer.
  * Remove the power cable.
- ## [**Step 2** Disconnect Flat Cable](#s1004)

  ![Push levers outwards](../../../pictures/Gfal6KdPwHnrjWtu.jpg) ![Remove cable](../../../pictures/QRBZYuAFFvNPqwBW.jpg)

  ![](../../../pictures/Gfal6KdPwHnrjWtu.jpg)

  ![](../../../pictures/QRBZYuAFFvNPqwBW.jpg)

  * Push levers outwards
  * Remove cable
  * This step is important to protect the stepper driver.
- ## [**Step 3** Remove Bottom Cover](#s1005)

  ![Grab the print bed and carefully tilt the printer so the bottom side faces you.](../../../pictures/fj5APhIwru5fuSgU.jpg) ![Remove the 12 screws that holds the bottom plate with a Phillips screwdriver.](../../../pictures/IB1lSVuNFFKfDW4k.jpg) ![And 2 screws on each side of the printer.](../../../pictures/tYu1MkZFIZuEJOBi.jpg)

  ![](../../../pictures/fj5APhIwru5fuSgU.jpg)

  ![](../../../pictures/IB1lSVuNFFKfDW4k.jpg)

  ![](../../../pictures/tYu1MkZFIZuEJOBi.jpg)

  * Grab the print bed and carefully tilt the printer so the bottom side faces you.
  * Remove the 12 screws that holds the bottom plate with a Phillips screwdriver.
  * And 2 screws on each side of the printer.
- ## [**Step 4** Identify Stepper Driver And Potentiometer](#s1006)

  ![Remove the cover](../../../pictures/eqGgkoTIkLqy4BUJ.jpg) ![Identify the stepperdriver for the extruder, (Marked with E1 on the board).](../../../pictures/BrfAhuqtELNaDvJi.jpg) ![Locate the potentiometer.](../../../pictures/ZMTf5OhnfsjBVimb.jpg)

  ![](../../../pictures/eqGgkoTIkLqy4BUJ.jpg)

  ![](../../../pictures/BrfAhuqtELNaDvJi.jpg)

  ![](../../../pictures/ZMTf5OhnfsjBVimb.jpg)

  * Remove the cover
  * Identify the stepperdriver for the extruder, (Marked with E1 on the board).
  * Locate the potentiometer.
- ## [**Step 5** Connect Printer](#s1007)

  ![Before adjusting the current you have to power up the printer again.](../../../pictures/ErvVJwwwIB1jVHDQ.jpg)

  * Before adjusting the current you have to power up the printer again.
  * Plug in the cable and turn the printer on.
  * Be careful when the printer is on. Do not touch anything inside yet.
- ## [**Step 6** Adjust Vref Setting](#s1008)

  ![Use a Multimeter on the DC voltage setting.](../../../pictures/P6ogEvGuISKF11Ra.jpg) ![Be very careful not to touch anything else than the potentiometer with the probe tip, otherwise it might damage the controller.](../../../pictures/L3vrYj6AS4TQTecE.jpg) ![Place the negative lead (black) on the negative voltage supply to the board.](../../../pictures/Bh4ek1LUEHSLxHBO.jpg)

  ![](../../../pictures/P6ogEvGuISKF11Ra.jpg)

  ![](../../../pictures/L3vrYj6AS4TQTecE.jpg)

  ![](../../../pictures/Bh4ek1LUEHSLxHBO.jpg)

  * Use a Multimeter on the DC voltage setting.
  * **Be very careful not to touch anything else than the potentiometer with the probe tip, otherwise it might damage the controller.**
  * Place the negative lead (black) on the negative voltage supply to the board.
  * Place the positive lead probe on the small potentiometer on the stepperdriver.
  * Adjust the Vref by turning the potentiometer, counter clockwize lowers the value, clockwize increases the value.
  * Use non-conductive ceramic screw drivers or ESD-wrist strap to protect the components.
  * Adjust the value to 0.40 volt.
- ## [**Step 7** Re-assemble The Controller](#s1009)

  ![Turn the printer of again and put the cover back in its place.](../../../pictures/JhLK6Yl6ud4pAXYh.jpg) ![Use a Phillips screwdriver to fasten the 12 screws on the bottom of the printer.](../../../pictures/PsDlskNv61Icpd4s.jpg) ![And the 2 screws on each side of the printer.](../../../pictures/RxqINZKyLH2tRxZG.jpg)

  ![](../../../pictures/JhLK6Yl6ud4pAXYh.jpg)

  ![](../../../pictures/PsDlskNv61Icpd4s.jpg)

  ![](../../../pictures/RxqINZKyLH2tRxZG.jpg)

  * Turn the printer of again and put the cover back in its place.
  * Use a Phillips screwdriver to fasten the 12 screws on the bottom of the printer.
  * And the 2 screws on each side of the printer.
- ## [**Step 8** Connect Flat Cable](#s1010)

  ![Connect the flat cable by pressing the connector back in position.](../../../pictures/KfGxRMxRRO26EGf5.jpg)

  * Connect the flat cable by pressing the connector back in position.
  * You are now done with the Stepper Current Adjustment. Please continue to update your firmware. Follow this link: [Creality 3D CR-10S Pro - Firmware](../../23.%20Creality%203D%20CR-10S%20Pro%20-%20Firmware/48/index.html)

Almost done!

Finish Line
