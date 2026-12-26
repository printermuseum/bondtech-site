<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20260715103730/https://test.bondtech.se/knowledge-base/firmware-updates-for-creality3d/ from 2026-07-15. Text and pictures belong to Bondtech AB.

# Bondtech Firmware Updates For Creality 3D Printers

![](https://test.bondtech.se/wp-content/uploads/2019/11/Creality-Firmware-Updates-article.jpg)

# **Bondtech Firmware Updates For Creality 3D Printers**

Find below Bondtech firmware to use on Creality 3D printers.

Creality3D is a chinese manufacturer that went above just low cost to reach high levels of print quality with most of their models. These barebones systems are well built and robust and can make amazingly detailed parts when properly tuned. Bondtech has available some upgrades based on our Bondtech Mini Geared (BMG) extruder, either with bowden or Direct Drive System (DDS), and we add value to many of the excellent Creality3D printers. Our hardware adds extra extrusion power and resolution to the Creality3D units, and because of that we need to spray a bit of firmware parfum on the Creality3Ds powered by Bondtech.

Updating a printer firmware may be challenging for some people, but with this article we want to make the process more accessible.

This list may be updated if there is a new firmware update from Bondtech. Older versions will stay on bottom, and the new on top.

##### Use only firmware that matches your hardware setup.

* [How To Choose](#tab_how-to-choose)
* [Using a BMG Based Kit](#tab_using-a-bmg-based-kit)
* [Using a DDS Upgrade Kit](#tab_using-a-dds-upgrade-kit)
* [Using a DDX Upgrade Kit](#tab_using-a-ddx-upgrade-kit)

### Instructions On How To Choose The Right Firmware:

1. Identify which Bondtech extruder you are using to upgrade your Creality;
> You are either using **BMG**, **DDS** or **DDX** extruder kit to power your Creality.
> **Select on the left the according extruder kit tab**.
>
> ##### DDX PHase 1, 2 or 3 does not require firmware update.

2. Identify your Creality model;
> To identify your Creality model check on the startup screen of the User Interface display. **Identify the proper model to help you select the proper hardware setup**;

3. Identify your hardware setup to select the right process to perform.
> Firmware files and processes may be different to different Creality models. Using the wrong update process can cause severe hardware damages. **Select the proper accordion tab inside each extruder tab**.

### Updating Creality models upgraded with BMG only

#### Not for DDX Direct Drive eXtruder

The BMG uses a gear reduction to create high extrusion resolution and high torque. Because of this, the E-step value needs to be increased from 96 to 415. The E-step is the value that tells the printer how many steps to send to the motor for each mm of filament. Adding a BMG increases the extrusion resolution above 4 fold.

Your CR-10 or CR-10S model may be in one of the following states:

* **EEPROM writing not enabled**;

If you try to save settings, they get lost each time you power off the printer.

* **EEPROM writing enabled**;

If you can save settings that do not get lost each time you power off the printer.

* **EEPROM flashed with bootloader**;

The bootloader is software that enables to write firmware over USB.

### Summary of Bondtech Specific Changes

* E-step is now 415:

[For Creality printers with unwritable EEPROM](#accordion-item-for-creality-printers-with-unwritable-eeprom)

#### Updating Creality Ender or CR old models

Old Ender or CR models’ firmware cannot be flashed, so we are not supplying any firmware update for that specific model. In this case the required change of e-steps is made by gCode in the start script.

Because the change is implemented only in the start gCode the filament moves, loads and unloads done with the User Interface of the printer will require 3 times more repetitions.

**In the printer profile of your slicer** you will have to add the following line to the start script so it will set the new E-step value to 415:

**M92 E415**

This is the standard start G-code for Creality CR-10/CR-10S on your slicer:

> G28 ; home all axes
> G1 Z5 F3000 ; lift
> G1 X5 Y10 F1500 ;move to prime
> G1 Z0.2 F3000 ; get ready to prime
> G92 E0 ; reset extrusion distance
> G1 Y80 E10 F600 ; prime nozzle
> G1 Y100 F5000 ; quick wipe

You should add the **following line**:

> G28 ; home all axes
> **M92 E415; set new E-step value for Bondtech BMG Extruder**
> G1 Z5 F3000 ; lift
> G1 X5 Y10 F1500 ;move to prime
> G1 Z0.2 F3000 ; get ready to prime
> G92 E0 ; reset extrusion distance
> G1 Y80 E10 F600 ; prime nozzle
> G1 Y100 F5000 ; quick wipe

[For Creality CR-10 or CR-10S EEPROM Is Writable](#accordion-item-for-creality-cr-10-or-cr-10s-eeprom-is-writable)

#### Updating Creality CR-10 model

If you can write to the EEPROM of your Creality, and/or you do not wish to make any other changes, you can use a gCode file to set and store the new E-steps setting.

In a text editor write the following two gCode commands and save the file with .gcode extension :

> **M92 E415; set new E-step value for Bondtech BMG Extruder**
>
> **M500; store setting**

After finishing editing save the file to the SD card and use the printer interface to 3D print it.

[For Creality CR-10 or CR-10S EEPROM With Bootloader](#accordion-item-for-creality-cr-10-or-cr-10s-eeprom-with-bootloader)

**If you have installed a custom firmware** in your printer you can change the e-step value directly in the firmware so there will be no need to put the command into the start script.

**In the file configuration.h** there is a section that contains the step values for the printer:

> /\*\*
> \* Default Axis Steps Per Unit (steps/mm)
> \* Override with M92
> \*X, Y, Z, E0 [, E1[, E2[, E3[, E4]]]]
> \*/#define DEFAULT\_AXIS\_STEPS\_PER\_UNIT{ 80, 80, 4000, 96}

In order to set the new steps per unit from 96 to 415 **make this change**:

> /\*\*
> \* Default Axis Steps Per Unit (steps/mm)
> \* Override with M92
> \*X, Y, Z, E0 [, E1[, E2[, E3[, E4]]]]
> \*/#define DEFAULT\_AXIS\_STEPS\_PER\_UNIT{ 80, 80, 4000, **415**}

After customizing your firmware with the required change, you can just flash it into the printer.

[For Creality3D CR-10S Pro](#accordion-item-for-creality3d-cr-10s-pro)

[![](https://test.bondtech.se/wp-content/uploads/2020/10/Tiny-Machines-3D.png)](https://docs.google.com/document/d/1cuYWpDw8aPuLEXus3uNsgDIEAKEze3Z9-hIDMWcqMK8/edit)

**< Click the logo to visit a page from TinyMachines3D to learn how to upgrade the firmware and download the necessary files.**

#### Not suited to use with DDX Direct Drive eXtruder

### Updating Creality printers upgraded with DDS only

#### Not for DDX Direct Drive eXtruder

To properly use the Bondtech Direct Drive on a Creality users need to update the firmware with our version. There are several reasons why we recommend our version, and the main one is the use of E3D's V6 Hot-End. This Hot-End is using a different kind of thermistor from the original one and will not show the right temperature on your display otherwise.

Another reason why we highly recommend you to change to Marlin 1.1.9 is because it enables Thermal Runaway Protection.

### Summary of Bondtech Specific Changes

* E-Step value set to 415.
* Acceleration set to 500.
* Load/Unload Filament tweaks.
* Printer name set to "Bondtech CR-10s".

#### Updating Creality CR-10S / CR-10S4, and CR-10S5 models

Bondtech has revised versions of Marlin firmware to update the Creality 3D CR-10S printer models. This firmware collection includes variations for S4 and S5 models, and also variations to support machines with or without BLtouch. See links to guides below.

[For Creality CR-10S](#accordion-item-for-creality-cr-10s)

[![](https://test.bondtech.se/wp-content/uploads/2019/10/download-icon.png)](https://github.com/BondtechAB/Bondtech-CR10s/raw/master/Firmware/bondtech_fw_CR10s_1.3.hex.zip)

**< click this image to download the firmware archive for Creality CR-10S**
No BLtouch.

**Click this image to visit our Creality CR-10S Firmware setup guide >**
and check in the guide where to download the firmware from.

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Firmware-Marlin-119-400x300.jpg)](../../../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)

[For Creality CR-10S With BLtouch](#accordion-item-for-creality-cr-10s-with-bltouch)

[![](https://test.bondtech.se/wp-content/uploads/2019/10/download-icon.png)](https://github.com/BondtechAB/Bondtech-CR10s/raw/master/Firmware/bondtech_fw_CR10s_1.4_BLTouch_v3.hex.zip)

**< click this image to download the firmware archive for Creality CR-10S**
BLtouch version 3.X

**Click this image to visit our Creality CR-10S Firmware setup guide >**
and check in the guide where to download the firmware from.

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Firmware-Marlin-119-400x300.jpg)](../../../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)

[For Creality CR-10S4](#accordion-item-for-creality-cr-10s4)

[![](https://test.bondtech.se/wp-content/uploads/2019/10/download-icon.png)](https://github.com/BondtechAB/Bondtech-CR10s/raw/master/Firmware/bondtech_fw_CR10s4_1.3.hex.zip)

**< click this image to download the firmware archive for Creality CR-10S**
No BLtouch.

**Click this image to visit our Creality CR-10S Firmware setup guide >**
and check in the guide where to download the firmware from.

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Firmware-Marlin-119-400x300.jpg)](../../../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)

[For Creality CR-10S4 With BLtouch](#accordion-item-for-creality-cr-10s4-with-bltouch)

[![](https://test.bondtech.se/wp-content/uploads/2019/10/download-icon.png)](https://github.com/BondtechAB/Bondtech-CR10s/raw/master/Firmware/bondtech_fw_CR10s4_1.4_BLTouch_v3.hex.zip)

**< click this image to download the firmware archive for Creality CR-10S**
BLtouch version 3.X

**Click this image to visit our Creality CR-10S Firmware setup guide >**
and check in the guide where to download the firmware from.

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Firmware-Marlin-119-400x300.jpg)](../../../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)

[For Creality CR-10S5](#accordion-item-for-creality-cr-10s5)

[![](https://test.bondtech.se/wp-content/uploads/2019/10/download-icon.png)](https://github.com/BondtechAB/Bondtech-CR10s/raw/master/Firmware/bondtech_fw_CR10s5_1.3.hex.zip)

**< click this image to download the firmware archive for Creality CR-10S**
No BLtouch.

**Click this image to visit our Creality CR-10S Firmware setup guide >**
and check in the guide where to download the firmware from.

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Firmware-Marlin-119-400x300.jpg)](../../../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)

[For Creality CR-10S5 With BLtouch](#accordion-item-for-creality-cr-10s5-with-bltouch)

[![](https://test.bondtech.se/wp-content/uploads/2019/10/download-icon.png)](https://github.com/BondtechAB/Bondtech-CR10s/raw/master/Firmware/bondtech_fw_CR10s5_1.4_BLTouch_v3.hex.zip)

**< click this image to download the firmware archive for Creality CR-10S**
BLtouch version 3.X

**Click this image to visit our Creality CR-10S Firmware setup guide >**
and check in the guide where to download the firmware from.

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Firmware-Marlin-119-400x300.jpg)](../../../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)

![](https://test.bondtech.se/wp-content/uploads/2021/12/Firmware-for-Creality-and-DDX-1200x628.jpg)

## Choose the right firmware for your Creality and DDX setup from 625 different options

Below you will find guidance on how to locate the links to download firmware compressed archives that support using the DDX Direct Drive eXtruder on compatible Creality 3D printers, and extended firmware support to many other after-market upgrade options.

All machines with touchscreens require the installation of the touch screen DW firmware.
**Do not update the firmware on your unit without updating the screen firmware as well.**

> Firmware for the Ender-6 is available since version 7.4.5

**Preferably update the firmware only if you upgraded your thermistor and heater.**

### Follow these steps to get the mainboard firmware

1. Visit [Insanity Automation firmware](https://insanityautomation.com/index.php/firmware-projects/ "Insanity Automation Firmware") page;- find the drop down selector BondtechCreality;- Click it to expand;- Expand the version you want to download;- Scroll down until you find the firmware that matches the features of your setup with the right **shortcodes**;- If no fitting option can be found, then there is no available firmware support for your setup.

[![](https://test.bondtech.se/wp-content/uploads/2022/03/InsanityAutomationFirmwarePage-01-600x149.jpg)

Find the BondtechCreality drop down](https://test.bondtech.se/wp-content/uploads/2022/03/InsanityAutomationFirmwarePage-01.jpg "Find the BondtechCreality drop down")

[![](https://test.bondtech.se/wp-content/uploads/2022/03/InsanityAutomationFirmwarePage-02-600x292.jpg)

Expand the latest version](https://test.bondtech.se/wp-content/uploads/2022/03/InsanityAutomationFirmwarePage-02.jpg "Expand the latest version")

[![](https://test.bondtech.se/wp-content/uploads/2022/03/InsanityAutomationFirmwarePage-03-600x319.jpg)

Scroll down to find the right firmware](https://test.bondtech.se/wp-content/uploads/2022/03/InsanityAutomationFirmwarePage-03.jpg "Scroll down to find the right firmware")

Feature **shortcodes** to match against your unit's :

* **50W** > 50W heater* **ET** > 300C thermistor* **ST** > 450C thermistor* **PT** > 500C PT1000 RTD* **BLT** > BL Touch* **EZABL** > EZABL 18mm* **12MM** > EZABL 12mm* **422** > 4.2.2 Mainboard* **427** > 4.2.7 Silent Mainboard

Model **shortcodes** with **.hex** firmware files:

* **CR10S** > CR-10S;* **CR10S4** > CR-10 S4;* **CR10S5** > CR-10 S5;* **CR10V2** > CR-10 V2 / V3;* **10SPro** > CR-10S Pro;* **10SProV2** > CR-10S Pro v2;* **CR10Max** > CR-10 Max;* **Ender3** > Ender-3;* **Ender5** > Ender-5;* **E5P** > Ender-5 Plus.

Model  **shortcodes** with **.bin** firmware files:

* **E3** > Ender-3 Pro;* **E3V2** > Ender-3 V2;* **E5** > Ender-5 Pro* **Ender6** > Ender-6.

### Important Notices

The absence of a **shortcode** in the firmware file name may only signal the feature is included in the stock versions. For instance the firmware file names related to the Creality models below, do not include the **BLT** **shortcode**, but the BL Touch is supported on the versions that do not include a bed levelling probe **shortcode** (eg. EZABL, 12MM).

* CR-10S Pro v2 - stock version supports the BL Touch* CR-10 Max - stock version supports the BL Touch* Ender-5 Plus - stock version supports the BL Touch

> Before upgrading the firmware to a new version, **upgrade the screen firmware to the latest version first**.
> Check screen firmware versions below.

Check this [**Teaching Tech**](https://www.youtube.com/channel/UCbgBDBrwsikmtoLqtpc59Bw "Teaching Tech YouTube Channel") video on how to update both printer and touch screen firmware on the CR-10S Pro, **before downloading and updating any firmware**, in case you don't know how to do it.

* [Screen Firmware v7](#tab_screen-firmware-v7)
* [Screen Firmware v5](#tab_screen-firmware-v5)
* [Screen Firmware v4](#tab_screen-firmware-v4)
* [Screen Firmware v3](#tab_screen-firmware-v3)

[**Click here to download the DWIN\_SET archive (version 7) with the touch screen firmware.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_7/DWIN_SET.zip "Download the LCD firmware archive v4")
 For all DDX compatible models except Ender-3 V2 (see below).
CR10-S / S4 / S5 and CR-10 V2/V3 don't need separate screen firmware.

[**Click here to download the DWIN\_SET archive with the touch screen firmware for Ender-3 V2.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_E3V2/DWIN_SET.zip "Download the LCD firmware archive")

[**Click here to download the DWIN\_SET archive (version 5) with the touch screen firmware.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_5/DWIN_SET.zip "Download the LCD firmware archive v4")
 For all DDX compatible models except Ender-3 V2 (see below).
CR10-S / S4 / S5 and CR-10 V2/V3 don't need separate screen firmware.

[**Click here to download the DWIN\_SET archive with the touch screen firmware for Ender-3 V2.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_E3V2/DWIN_SET.zip "Download the LCD firmware archive")

[**Click here to download the DWIN\_SET archive (version 4) with the touch screen firmware.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_4/DWIN_SET.zip "Download the LCD firmware archive v4")
 ( all DDX compatible models except Ender-3 V2 )

[**Click here to download the DWIN\_SET archive with the touch screen firmware for Ender-3 v2.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_E3V2/V4Set/DWIN_SET.zip "Download the LCD firmware archive")

[**Click here to download the DWIN\_SET archive (version 3) with the touch screen firmware.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_3.1/DWIN_SET.zip "Download the LCD firmware archive v4")
 ( all DDX compatible models except Ender-3 V2 )

[**Click here to download the DWIN\_SET archive with the touch screen firmware for Ender-3 v2.**](https://test.bondtech.se/downloads/firmware/creality/DWIN_SET_E3V2/V3Set/DWIN_SET.zip "Download the LCD firmware archive")

> Printers and screens firmware are supplied by our Partner [**Tiny Machines 3D**](https://tiny-machines-3d.myshopify.com/collections/bondtech-genuine-parts "Bondtech at Tiny Machines 3D") in cooperation with [Insanity Automation](https://insanityautomation.com/).
>
> Find the **Source Code** in the [Insanity Automation Github](https://github.com/InsanityAutomation/Marlin/tree/Creality_Bondtech)
> and also the [Release Notes](https://github.com/InsanityAutomation/Marlin/releases).
>
> In case there are issues accessing the firmware files, find them under "BondtechCreality" [in this page.](https://insanityautomation.com/index.php/firmware-projects/ "Insanity Automation Firmware for Creality")
>
> **We remind everyone there are now 625 combinations available. Tests were performed on all the available printer models for each specific feature. Most of the combinations available were not tested together.**
>
> We ask **for** any **Customer Support questions** to be sent to us with [**this form**](https://test.bondtech.se/en/contact/#tab_technical-support-requests "Technical Support Form").

> #### Final Firmware Update Notes
>
> * When printing via SD card, You may experience issues with longer file names as RAM usage is higher. We are aware of this but the current solution is to keep your file names under 8 characters. Also, do not use your SD card as a storage device. Instead, keep the files stored remotely and only add frequently printed files to the card.
> * If the firmware version did not change, Initialize EEPROM manually through the Tools Menu (Settings>Tools). For example, DW7 updating to another variation of DW7 needs the EEPROM initialized. DW7 updating to DW7.1 does not as a version change will automatically clear the EEPROM.
> * After updating the firmware please verify the Levelling Sensor XY Offset values set on your unit, against the recommended values in the following document :
>   [**Level Sensors OffSets for DDX**](https://test.bondtech.se/downloads/firmware/creality/LevelSensorsOffSetsForDDX.pdf "Download a PDF file with the Level Sensors OffSets for DDX")
>   You can learn about the added User Interface screens and how to change the offset values [here](https://www.ifixit.com/Guide/TM3D+DWIN+Added+Screens/134303 "Added Screens").

###### [Visit the Bondtech DDX Direct Drive eXtruder Ecosystem landing page](https://test.bondtech.se/en/bondtech-ddx-direct-drive-extruder-for-creality/ "Bondtech DDX Ecosystem")

> **Find the DDX Step By Step Guides by [clicking here](../../../../../support/c/DDX_for_Creality/index.html "Step by step guides for DDX installation").**
