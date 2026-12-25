<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/06.%20Stepper%20Current%20Adjustment%20On%20CR-10S/78.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 06. Stepper Current Adjustment On CR-10S - Step By Step Guides

# 06. Stepper Current Adjustment On CR-10S

![06. Stepper Current Adjustment On CR-10S](../../../pictures/o61U6LxIlIAZf6MA.jpg)

Difficulty

Moderate

Steps

8

Time Required

00:05:00 - 00:10:00

Sections

1

* [06. Stepper Current Adjustment On CR-10S](#s1011)
  8 steps

Flags

0

* [DDX for Creality](../../../c/DDX_for_Creality/index.html)

## Introduction

This Guide relates to ALL Creality3D CR-10S Upgrade Kits:

[https://www.bondtech.se/en/product-categ...](https://www.bondtech.se/en/product-category/upgrade-kits/creality3d/ "https://www.bondtech.se/en/product-category/upgrade-kits/creality3d/")

This guide shows how to adjust the stepper driver current on the Creality3D CR-10S.

The CR-10S does not have a digiport adjustment to adjust the current for the stepper motors, instead it uses potentiometers that are manually adjusted to control the current for the stepper motors.

The Guide is compatible with the following machines:

|  |
| --- |
| Creality3D **CR-10S** |

For printers that are using a controller that uses digiports (Ultimaker, Prusa I3 MK3/S etc.) the current for the motors can normally be set by M907 followed by the axis to set and the value in milliamps. For example, to set the extruder stepper driver’s current to 630 mA the following line can be used:

M907 E630

### Tools

* [Multimeter](../../../Item/Multimeter/index.html)
* [2.0mm Hex Key](../../../Item/M2.0_Hex_Key/index.html)
* [2.5mm Hex Key](../../../Item/M2.5_Hex_Key/index.html)

### Parts

No parts specified.

- ## [**Step 1** Remove Bottom Cover](#s1011)

  ![Switch off the power to the controller.](../../../pictures/FNilJoWSVKlw5d2v.jpg)

  * Switch off the power to the controller.
  * Place the controller upside down on a table
  * Unscrew the 5 screws that holds the bottom plate with a 2.0 mm hex key.
  * Use a 2.5 mm hex key and loosen the 4 screws holding the PSU
- ## [**Step 2** Move The PSU Out Of The Way](#s1012)

  ![This image relates to the original CR-10S mainboard. Posterior versions may differ.](../../../pictures/CkBksE2lWU5BMknZ.jpg) ![Carefully move the PSU out of the way so you can access the mainboard, make sure that no cables are detached or comes loose.](../../../pictures/VvdahontWDWoSbv2.jpg)

  ![](../../../pictures/CkBksE2lWU5BMknZ.jpg)

  ![](../../../pictures/VvdahontWDWoSbv2.jpg)

  * This image relates to the original CR-10S mainboard. Posterior versions may differ.
  * Carefully move the PSU out of the way so you can access the mainboard, make sure that no cables are detached or comes loose.
  * Identify the stepperdriver for the extruder, (Cable marked with an E)
  * Locate the potentiometer.
- ## [**Step 3** Adjust Vref Setting On Original Mainboard](#s1013)

  ![This image relates to the original CR-10S mainboard. See Steps 4 to 6 to identify contact points in more recent Mainboards.](../../../pictures/FB1grECnOT66HFeC.jpg) ![Be very careful not to touch anything else than the potentiometer with the probe tip, otherwise it might damage the controller.](../../../pictures/VDrktyiSdE3QCtmh.jpg)

  ![](../../../pictures/FB1grECnOT66HFeC.jpg)

  ![](../../../pictures/VDrktyiSdE3QCtmh.jpg)

  * This image relates to the original CR-10S mainboard. **See Steps 4 to 6 to identify contact points in more recent Mainboards.**
  * **Be very careful not to touch anything else than the potentiometer with the probe tip, otherwise it might damage the controller.**
  * Use a Multimeter on the DC voltage setting.
  * Place the negative lead (black) on the negative voltage supply to the board
  * Place the positive lead probe on the small potentiometer on the stepperdriver
  * Power up the controller
  * Adjust the Vref by turning the potentiometer, anti clockwize lowers the value, clockwize increases the value.
  * For DDX (25 mm pancake stepper) adjust to a **Vref value around 0.7 Volts**.
- ## [**Step 4** If V2.0: Adjust Vref Setting](#s1014)

  ![If You have a Creality3D with the Creality3D V2.0 Mainboard:](../../../pictures/O2NIMGemihVlqWmb.jpg)

  * If You have a Creality3D with the Creality3D V2.0 Mainboard:
  * The negative lead (black) should be placed on the negative voltage supply to the board here.
  * The positive lead probe should be placed on the small potentiometer of the E0 stepperdriver here.
- ## [**Step 5** If V2.1 : Adjust Vref Setting](#s1015)

  ![If You have a Creality3D with the Creality3D V2.1 Mainboard:](../../../pictures/YMS6YZ5nqJ1IjZJ5.jpg)

  * If You have a Creality3D with the Creality3D V2.1 Mainboard:
  * The negative lead (black) should be placed on the negative voltage supply to the board here.
  * The positive lead probe should be placed on the small potentiometer of the E0 stepperdriver here.
- ## [**Step 6** If V2.2 : Adjust Vref Setting](#s1016)

  ![If You have a Creality3D with the Creality3D V2.2 Mainboard:](../../../pictures/KRKwBynpRBpCFJSE.jpg)

  * If You have a Creality3D with the Creality3D V2.2 Mainboard:
  * The negative lead (black) should be placed on the negative voltage supply to the board here.
  * The positive lead probe should be placed on the small potentiometer of the E0 stepperdriver here.
- ## [**Step 7** If V2.4 : Adjust Vref Setting](#s1017)

  ![If You have a Creality3D with the Creality3D V2.4 Mainboard:](../../../pictures/w3okASmEPTRHioUm.jpg)

  * If You have a Creality3D with the Creality3D V2.4 Mainboard:
  * The negative lead (black) should be placed on the negative voltage supply to the board here.
  * The positive lead probe should be placed on the small potentiometer of the E1 stepperdriver here.
- ## [**Step 8** Re-assemble The Controller](#s1018)

  ![Carefully place the PSU back in it´s original position making sure not pinching or disconnecting any wires.](../../../pictures/dxT5YdiZCIpCh2K1.jpg)

  * Carefully place the PSU back in it´s original position making sure not pinching or disconnecting any wires.
  * Use a 2.5 mm hex key and fasten the 4 screws holding the PSU
  * Use a 2.0 mm hex key and fasten the 5 screws securing the bottom plate.

Almost done!

Finish Line
