<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20260715100729/https://test.bondtech.se/knowledge-base/firmware-updates-for-ultimaker/ from 2026-07-15. Text and pictures belong to Bondtech AB.

# Bondtech Firmware Updates For Ultimaker 3D Printers

![](https://test.bondtech.se/wp-content/uploads/2019/11/Ultimaker-Firmware-Updates-article-1.jpg)

# **Bondtech Firmware Updates For Ultimaker 3D Printers**

Find below Bondtech firmware to use on Ultimaker 3D printers.

Ultimaker builds some of the most reliable desktop 3D printers in the market. This is achieved with construction quality and also much effort put on developing the best firmware possible to optimize features and enhance print speeds while giving access to the latest features. Bondtech is known for delivering outstanding extrusion quality and with our products we add value to many of the excellent Ultimaker 3D printers. Our hardware adds extra extrusion power to the Ultimaker units, and because of that we need to spread a bit of firmware peanut butter to every chip on Ultimakers powered by Bondtech.

Updating a printer firmware may be challenging for some people, but with this article we want to make the process more accessible.

This list may be updated if there is a new firmware update from Bondtech. Older versions will stay on bottom, and the new on top.

##### Use only firmware that matches your hardware setup.

* [How To Choose](#tab_how-to-choose)
* [Using Bondtech QR Extruders](#tab_using-bondtech-qr-extruders)
* [Using Bondtech DDG Extruders](#tab_using-bondtech-ddg-extruders)

### Instructions On How To Choose The Right Firmware:

1. Identify which Bondtech extruder you are using to upgrade your Ultimaker;
> You are either using DDG or QR extruders to power your Ultimaker.
> **Select above the according extruder tab**.

2. Identify your Ultimaker model;
> To identify which printer model you have, check the top of the front panel on the right hand site of the Ultimaker logo. **Select the proper accordion tab inside each extruder tab**;

3. Identify the right firmware file to download and/or the right process to perform.
> Firmware files and processes may be different to different Ultimaker models. If you load an Extended firmware into a standard unit, you may crash the head into the printing surface.

## Updating Ultimaker 2, Ultimaker 2+, And Ultimaker 3

The **QR extruder** can be used in the Ultimaker 2 Go, Ultimaker 2, Ultimaker 2 Extended, Ultimaker 2+, Ultimaker 2 Extended +, Ultimaker 3, and Ultimaker 3 Extended. It replaces the original feeder(s) and comes with its own Nema 17 high precision geared stepper motor.

The Ultimaker firmware needs to be updated since the new feeder uses another E-step value and also the speed for loading/unloading material needs to be lowered in order not to stall the new motor. The reason for this is that the Bondtech QR uses a planetary gearbox with 5.18:1 gearing ratio making the motor turn faster than standard, this gives the advantage that the extrusion will have higher resolution and the extruder gets much stronger in order to push the material with higher force.

### Summary of Bondtech Specific Changes

* E-step is now 492.45:
* Loading speed is 50 mm/sec;
* Rotation direction is as for UM2 (ungeared)

[For Ultimaker 2 and Ultimaker 2 Extended](#accordion-item-for-ultimaker-2-and-ultimaker-2-extended)

On the Ultimaker 2 and 2 Extended use may now use Cura latest version 4.13.1 to update the firmware.

### Firmware for Ultimaker 2

* [Ultimaker 2 Bondtech QR 2.85 Firmware](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2.zip)  105 KB
* [Ultimaker 2 Bondtech QR 2.85 Firmware (reversed)](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2_reverse.zip)  105 KB

### Firmware for Ultimaker 2 Extended

* [Ultimaker 2 Extended Bondtech QR 2.85 Firmware](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2_Extended.zip)  105 KB
* [Ultimaker 2 Extended Bondtech QR 2.85 Firmware (reversed)](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2_Extended_reverse.zip)  105 KB

> ##### About the Reversed firmware versions
>
> If installed correctly according to the guides the “reversed” firmware versions should not be necessary. If the QR is installed upside down, or if the QR has the wires twisted, then reversed can be used to correct the feeding direction.

> Once you have downloaded and unzipped the file use Cura (new versions are supported now) to install the firmware in your printer by using the function Machine/install custom firmware. Select the firmware file you have downloaded.

> **After the firmware has been installed you need to perform a “Factory reset” on the printer to ensure that the printer uses the new values in the firmware.**

> After the restore to factory settings is complete you will have to level your build plate and load material (the same procedure as when the printer was new).

> After this is completed enter the Advanced menu and navigate to motion settings where you need to change the Current for the Extruder to 1000 mA, max current is 1200 mA for this motor but in order to keep the motor cooler we recommend to use 1000 mA.

##### There is an alternative to use the firmware Bondtech prepared for these units. You may use the Tinker firmware from TinkerGnome we present on the UM2Go tab below, where the required changes are done via User Interface.

[For Ultimaker 2+ And Ultimaker 2 Extended+](#accordion-item-for-ultimaker-2+-and-ultimaker-2-extended+)

### Firmware for Ultimaker 2+

* [Ultimaker 2+ Bondtech QR 2.85](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2plus.zip)  112 KB
* [Ultimaker 2+ Bondtech QR 2.85 (reversed)](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2plus_reverse.zip)  112 KB

### Changes for Ultimaker 2 Extended+

* [Ultimaker 2+ Extended Bondtech QR 2.85 Firmware](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2plus_Extended.zip)  112 KB
* [Ultimaker 2+ Extended Bondtech QR 2.85 Firmware (reversed)](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2plus_Extended_reverse.zip)  112 KB

> ##### About the Reversed firmware versions
>
> If installed correctly according to the guides the “reversed” firmware versions should not be necessary. If the QR is installed upside down, or if the QR has the wires twisted, then reversed can be used to correct the feeding direction.

Same as Ultimaker Extended 2.

> Once you have downloaded and unzipped the file use Cura (new versions are supported now) to install the firmware in your printer by using the function Machine/install custom firmware. Select the firmware file you have downloaded.

> **After the firmware has been installed you need to perform a “Factory reset” on the printer to ensure that the printer uses the new values in the firmware.**

> After the restore to factory settings is complete you will have to level your build plate and load material (the same procedure as when the printer was new).

> After this is completed enter the Advanced menu and navigate to motion settings where you need to change the Current for the Extruder to 1000 mA, max current is 1200 mA for this motor but in order to keep the motor cooler we recommend to use 1000 mA.

##### There is an alternative to use the firmware Bondtech prepared for these units. You may use the Tinker firmware from TinkerGnome we present on the UM2Go tab below, where the required changes are done via User Interface.

[For Ultimaker 3 and Ultimaker 3 Extended](#accordion-item-for-ultimaker-3-and-ultimaker-3-extended)

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Ultimaker-3-QR-Updater-01.png)](../../../../../support/Guide/21.%20QR%20Software%20Configuration/36/README.md)

After installing the Bondtech hardware and downloading the right updater software for your machine you need to set it up.

**< click this image to visit our QR Software Configuration guide**.

[For Ultimaker 2 Go](#accordion-item-for-ultimaker-2-go)

On the Ultimaker 2 Go use may now use Cura latest version 4.13.1 to update the firmware.

### Firmware for Ultimaker 2Go

* [Ultimaker 2Go Bondtech QR 2.85 Firmware](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2-Go.zip)  103 KB
* [Ultimaker 2Go Bondtech QR 2.85 Firmware (reversed)](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-QR-UM2-Go_reverse.zip)  105 KB

> ##### About the Reversed firmware versions
>
> If installed correctly according to the guides the “reversed” firmware versions should not be necessary. It is possible to install it upside down for example, some may have twisted wires, then reversed can be used to correct the feeding direction.

You may want to implement the the Tinker firmware, based on, and extending, the Ultimaker firmware.

> What is the Tinker firmware
>  [community.ultimaker.com/topic/15939-tinker-firmware-introduction](https://community.ultimaker.com/topic/15939-tinker-firmware-introduction/)
>
> Tinker Firmware repository:
>  [github.com/TinkerGnome/Ultimaker2Marlin/releases](https://github.com/TinkerGnome/Ultimaker2Marlin/releases)

## Updating Ultimaker 2+ and Ultimaker 3

The **DDG extruder** can be used with the Ultimaker 2+, Ultimaker 2+ Extended, Ultimaker 3, and Ultimaker 3 Extended. It replaces the factory extruder and mounts in the same position making the installation very easy and fast with minimal effort.

The Ultimaker firmware needs to be updated since the new feeder uses another E-step value and also the speed for loading/unloading material needs to be lowered in order not to stall the stepper motor. The reason for this is that the Bondtech Dual Drive system has a different drive gear diameter and needs a bit more torque while loading due to gripping the filament on both sides. The additional grip allows to push the material with higher force and reliability.

### Summary of Bondtech Specific Changes

* check below inside each models tab.

[For Ultimaker 2+ and Ultimaker 2 Extended+](#accordion-item-for-ultimaker-2+-and-ultimaker-2-extended+)

### Specific Changes

* E-step set to 311:
* Loading Speed set to 50 mm/s

### Firmware for Ultimaker 2+

* [Bondtech-DDG-UM2plus](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-DDG-UM2plus.zip)  124 KB

### Firmware for Ultimaker 2 Extended+

* [Bondtech-DDG-UM2plus\_Extended](https://test.bondtech.se/downloads/firmware/ultimaker/Bondtech-DDG-UM2plus_Extended.zip)  124 KB

> Once you have downloaded and unzipped the file use Cura to install the firmware in your printer by using the function Machine/install custom firmware. Select the firmware file you have downloaded.

> **After the firmware has been installed you need to perform a “Factory reset” on the printer to ensure that the printer uses the new values in the firmware.**

> After the restore to factory settings is complete you will have to level your build plate and load material (the same procedure as when the printer was new).

[For Ultimaker 3 and Ultimaker 3 Extended](#accordion-item-for-ultimaker-3-and-ultimaker-3-extended)

[![](https://test.bondtech.se/wp-content/uploads/2019/11/Ultimaker-3-DDG-Updater-01.png)](../../../../../support/Guide/11.%20DDG%20Software%20Configuration/34/README.md)

After installing the Bondtech hardware and downloading the right updater software for your machine you need to set it up.
**< click this image to visit our DDG Software Configuration guide**.

### Specific Changes

* E-step set to 311:
* Bowden tube length set 730;
* Long move speed lowered to 70 mm/s.
