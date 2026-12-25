<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/02.%20BMG-HT%20for%20Funmat%20HT%20-%20Firmware%20Update%20Guide/38.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 02. BMG-HT for Funmat HT - Firmware Update Guide - Step By Step Guides

# 02. BMG-HT for Funmat HT - Firmware Update Guide

![02. BMG-HT for Funmat HT - Firmware Update Guide](../../../pictures/O5UPVBgulkhOQMGD.jpg)

Difficulty

Easy

Steps

11

Time Required

00:06:00 - 00:12:00

Sections

1

* [02. BMG-HT for Funmat HT - Firmware Update Guide](#s1056)
  11 steps

Flags

0

* [Bondtech > Intamsys](../../../c/Intamsys/index.html)

## Introduction

This Guide relates to this Intamsys Funmat HT Upgrade Kit:

[https://www.bondtech.se/en/product/bmg-h...](https://www.bondtech.se/en/product/bmg-ht-for-funmat-ht/ "https://www.bondtech.se/en/product/bmg-ht-for-funmat-ht/")

**This is a Firmware Update Guide only**. Use the [Hardware Installation Guide](../../01.%20BMG-HT%20for%20Funmat%20HT%20-%20Hardware%20Installation%20Guide/37/index.html) to start the BMG-HT for Funmat HT setup.

- ## [**Step 1** ALERT : Set Stepper Motor Current to 0.7A](#s1056)

  * **Stepper motor must run below 1A. We recommended to set current to 0.7A.**
  * Different Funmat-HT versions come from factory with different stepper driver setups. Be sure your machine is running the extruder stepper motor at 0.7A by checking the driver DIP switches configuration.
  * **Checking the current in the User Interface as shown above may not be enough.**
  * In case you don’t know how to perform this check, please contact our [Customer Support](../../../../en/customer-service/index.html#tab_12-ask-for-technical-support). Thank you.
- ## [**Step 2** Navigate to Other Params](#s167)

  ![Use the touch display interface to setup the Extruder Current](../../../pictures/rPpxQDgFCtWiVYho.jpg) ![Press &quot;Settings&quot;](../../../pictures/riGpK6cZrOZaocWO.jpg)

  ![](../../../pictures/rPpxQDgFCtWiVYho.jpg)

  ![](../../../pictures/riGpK6cZrOZaocWO.jpg)

  * Use the touch display interface to setup the Extruder Current
  * Press "Settings"
  * Press "Other Param"
- ## [**Step 3** Access "Motion Settings"](#s168)

  ![Press the Scroll Down Button until the option&quot;Motion Settings&quot; is selected.](../../../pictures/QDPIZ2vnkpLy2hFO.jpg) ![Press the Check button to enter the option.](../../../pictures/nsNjJBBAUXAOhK3M.jpg)

  ![](../../../pictures/QDPIZ2vnkpLy2hFO.jpg)

  ![](../../../pictures/nsNjJBBAUXAOhK3M.jpg)

  * Press the Scroll Down Button until the option"Motion Settings" is selected.
  * Press the Check button to enter the option.
- ## [**Step 4** Access "Current E"](#s169)

  ![Click the Scroll Down button until the option &quot;Current E&quot; is selected.](../../../pictures/IOgmnYQ5UknagZHP.jpg)

  * Click the Scroll Down button until the option "Current E" is selected.
  * Default Extruder Current is 800 mA.
  * Press the Check button to change the Current E value
- ## [**Step 5** Set Current E to 700 mA](#s170)

  ![Press the Minus button until you reach the 700 mA.](../../../pictures/rLNnOIGARV2uxuAi.jpg)

  * Press the Minus button until you reach the 700 mA.
  * Press the < (Back) button after the 700 mA value is reached.
- ## [**Step 6** Create The eSteps G-code File](#s172)

  ![Create a new Text Document](../../../pictures/UFIe2xHZWx1NiIWF.jpg) ![Edit it with NotePad](../../../pictures/SEuGRIcjgZhhGgXT.jpg) ![Insert the following G-code command:](../../../pictures/iJHONJH2ZoV2QWvR.jpg)

  ![](../../../pictures/UFIe2xHZWx1NiIWF.jpg)

  ![](../../../pictures/SEuGRIcjgZhhGgXT.jpg)

  ![](../../../pictures/iJHONJH2ZoV2QWvR.jpg)

  * Create a new Text Document
  * Edit it with NotePad
  * Insert the following G-code command:
  * M92 E415; set e-steps value
  * Insert the following G-code command:
  * M500; save settings
- ## [**Step 7** ALERT : 8 bit microstepping versions](#s1058)

  * The original, and older Funmat HT models use 8 bit microstepping.
  * **If you are experiencing over extrusion when using 415 as e-steps value, most probably that is the case.**
  * In this case **207** will be the right **e-steps value**.
- ## [**Step 8** Save the G-code In Your SD-Card](#s173)

  ![Name it SetEsteps415.gcode](../../../pictures/I6uYwTM1JQ3KDVWI.jpg) ![You can use any other name but the extension must be gcode](../../../pictures/yX5O4NcjgBSYMIYd.jpg)

  ![](../../../pictures/I6uYwTM1JQ3KDVWI.jpg)

  ![](../../../pictures/yX5O4NcjgBSYMIYd.jpg)

  * Name it SetEsteps415.gcode
  * You can use any other name but the extension must be **gcode**
  * Set the type to All Files
  * Set the encoding to ANSI
  * Click Save to store the file
  * Checking the properties of the file, the name must end with gcode.
  * If the name in the properties dialog box ends in .txt, create a new file and follow this instructions to properly name it.
- ## [**Step 9** Setup The Extruder Steps](#s171)

  ![To change the e-steps value in the firmware we will &quot;print&quot; a specific g-code file.](../../../pictures/KRjQl42Kul36WTr5.jpg)

  * To change the e-steps value in the firmware we will "print" a specific g-code file.
  * Press the Print button to access the list of files in the SD-Card.
- ## [**Step 10** Select and "Print" The Gcode](#s174)

  ![Press the Down Arrow button...](../../../pictures/cXyq6Fx5A5LVGOK1.jpg)

  * Press the Down Arrow button...
  * ... until the SetEsteps415 file is selected
  * Click the Check button to run the Gcode
  * Congratulations!!! Your Firmware Update is completed.
- ## [**Step 11** ALERT : Set Stepper Motor Current to 0.7A](#s1057)

  * **Stepper motor must run below 1A. We recommended to set current to 0.7A.**
  * Different Funmat-HT versions come from factory with different stepper driver setups. Be sure your machine is running the extruder stepper motor at 0.7A by checking the driver DIP switches configuration.
  * **Checking the current in the User Interface as shown below may not be enough.**
  * In case you don’t know how to perform this check, please contact our [Customer Support](../../../../en/customer-service/index.html#tab_12-ask-for-technical-support). Thank you.

Almost done!

You've finished the installation of the BMG-HT in what regards to the Firmware update. If you previously followed and completed the Hardware Installation Guide you are ready to start 3D printing!!!

Enjoy your Intamsys Funmat HT with our Bondtech BMG-HT !!!

Conclusion

You've finished the installation of the BMG-HT in what regards to the Firmware update. If you previously followed and completed the Hardware Installation Guide you are ready to start 3D printing!!!

Enjoy your Intamsys Funmat HT with our Bondtech BMG-HT !!!
