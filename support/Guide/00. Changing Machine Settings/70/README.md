<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/00.%20Changing%20Machine%20Settings/70.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 00. Changing Machine Settings - Step By Step Guides

# 00. Changing Machine Settings

![00. Changing Machine Settings](../../../pictures/tL4qfVMquLPPJnYk.jpg)

Difficulty

Easy

Steps

10

Time Required

00:05:00 - 00:10:00

Sections

1

* [00. Changing Machine Settings](#s794)
  10 steps

Flags

0

* [DDX for Creality](../../../c/DDX_for_Creality/index.html)

- ## [**Step 1** Open Cura](#s794)

  ![Open Cura.](../../../pictures/AXmIFXekdhmEFkud.jpg)

  * Open Cura.
  * In this guide we are using Windows 10 and Cura 4.5.0
- ## [**Step 2** Access Manage printers](#s795)

  ![Using the navigation menu](../../../pictures/BjfYvQt6dusN6IlT.jpg)

  * Using the navigation menu
  * Click Manage Printers...
- ## [**Step 3** Select The Printer With DDX](#s796)

  ![Select your printer with the DDX](../../../pictures/2ua2gW2ADMvG1CSF.jpg)

  * Select your printer with the DDX
  * Click Machine Settings
  * In this guide we are using the CR-10S Pro as example.
- ## [**Step 4** Editing Start G-code](#s834)

  ![To set the proper e-steps value we will use the Start G-code](../../../pictures/MvImqv3ilEWgrm5Z.jpg)

  * To set the proper e-steps value we will use the Start G-code
- ## [**Step 5** Set E-steps Value With G-code](#s835)

  ![Just before &quot;Reset Extruder&quot;](../../../pictures/qhMxW3W6P5Tusnl3.jpg)

  * Just before "Reset Extruder"
  * Add the following G-code:
  * M92 E415; set e-steps value
  * M500; save settings
  * Click Close to save the changes.
  * The M500 g-code will only work on Creality units that have a bootloader, like the CR-10S Pro.
  * **Ender-3, Ender-3 Pro, Ender-5, and CR-10 are examples of models without bootloader. There may be other models.**
- ## [**Step 6** Perform One Print Job](#s836)

  ![Add a model to the print table (something you do want to print would be recommended : )](../../../pictures/YhWD6GEXXHfuHanV.jpg) ![Click to slice it](../../../pictures/KNLNxHBCsC1Ffjbc.jpg) ![Click to save it](../../../pictures/wleySvIQwZIeTsAn.jpg)

  ![](../../../pictures/YhWD6GEXXHfuHanV.jpg)

  ![](../../../pictures/KNLNxHBCsC1Ffjbc.jpg)

  ![](../../../pictures/wleySvIQwZIeTsAn.jpg)

  * Add a model to the print table (something you do want to print would be recommended : )
  * Click to slice it
  * Click to save it
  * Choose a location and name to save the file
- ## [**Step 7** Check The G-code](#s839)

  ![Navigate to the location where you saved the G-code file.](../../../pictures/iDSoKgMluWrCFncO.jpg)

  * Navigate to the location where you saved the G-code file.
  * Edit the file with a text editor.
  * The code inserted in the Start G-code will be there at the beginning.
  * Close the file without saving and exit the text editor.
- ## [**Step 8** 3D Print The G-code File](#s840)

  ![3D print the G-code file](../../../pictures/PQLiIvnPl3ba1JNU.jpg)

  * 3D print the G-code file
  * **If your printer has a bootloader, printing this model will set and save the e-steps value.**
- ## [**Step 9** Revert Start G-code To Default](#s837)

  ![Perform this step only after you have a print job without under-extrusion.](../../../pictures/TItHUbNrs2fPe6es.jpg)

  * **Perform this step only after you have a print job without under-extrusion.**
  * Go back to the printer Machine Settings and revert the Start G-code section to default.
  * You can instead:
  * keep the M92 E415 command
  * delete the M500 command.
- ## [**Step 10** What If My Settings Were Not Saved???](#s838)

  ![Printers without bootloader will not save the  e-steps value.](../../../pictures/Bdx226sBFiOAaBWC.jpg)

  * Printers without bootloader will not save the e-steps value.
  * **Ender-3, Ender-3 Pro, Ender-5, and CR-10 are examples of models without bootloader. There may be other models.**
  * In this case the change in the Start G-code must be permanent:
  * Before the Extruder reset
  * Add the following code:
  * M92 E415; set e-steps value

Almost done!

Conclusion
