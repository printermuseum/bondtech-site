<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/21.%20QR%20Software%20Configuration/36.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 21. QR Software Configuration - Step By Step Guides

# 21. QR Software Configuration

![21. QR Software Configuration](../../../pictures/LYAAuLwMEeRwFZlP.jpg)

Difficulty

Easy

Steps

7

Time Required

00:02:00 - 00:05:00

Sections

1

* [21. QR Software Configuration](#s146)
  7 steps

Flags

0

* [Bondtech > Ultimaker](../../../c/Ultimaker/index.html)

## Introduction

|  |  |
| --- | --- |
| This Guide relates to this QR for Ultimaker 3 Upgrade Kit: | [https://www.bondtech.se/en/product/qr-ul...](https://www.bondtech.se/en/product/qr-ultimaker-3-kit/ "https://www.bondtech.se/en/product/qr-ultimaker-3-kit/") |

This guide is provided to assist you finishing installing a Bondtech upgrade that requires a firmware update of your 3D printer. The firmware update will be performed by the application this guide refers to. No more need to manually search, edit and update the firmware.

Applies to the following Application:

* Ultimaker 3 QR Updater

Applies to the following Operative System:

* Windows

Applies to the following Operative System Environment:

* **JRE (Java Runtime Environment) must be installed**

Applies to the following Bondtech product:

* QR Extruder

Applies to the following 3D printers:

* Ultimaker 3; Ultimaker 3 Extended

**NOTE: Do not attempt to perform this procedure using this app, with any other Bondtech product; 3D printer; or Operative System.**

The following 3D printer's firmware parameters will be adjusted:

* Default Steps per mm (default\_steps\_per\_mm, set to 492.45)
* Default Motor Current (default\_motor\_current, set to 1000)
* Filament Feeding Speed (\_\_\_LONG\_MOVE\_SPEED, set to 60)

- ## [**Step 1** Is PuTTY Installed?](#s146)

  ![Make sure your PC has the JRE (Java Runtime Environment) installed.](../../../pictures/IPE5hfXkj1U5k6hZ.jpg)

  * Make sure your PC has the JRE (Java Runtime Environment) installed.
  * If you haven't follow this guide:
  * [Installing JRE](https://docs.oracle.com/goldengate/1212/gg-winux/GDRAD/java.htm)
  * Make sure you have PuTTY installed in your PC.
  * If you haven't, follow our guide:
  * [How to install PuTTY in Windows](../../How%20to%20install%20PuTTY%20in%20Windows/35/index.html)
- ## [**Step 2** Identify The Printers IP address](#s147)

  ![Make sure:](../../../pictures/DoO6dYGZd34SCVLk.jpg)

  * Make sure:
  * the printer is ON
  * has finished starting up
  * is **connected to your WiFi** and on **Developer Mode**.
  * Once connected the printer's display should show his IP address in the start layout of the user interface.
  * Note that your printer can show another IP. It will depend on how your LAN is setup.
- ## [**Step 3** Activate Developer Mode (optional)](#s148)

  ![If you are connected to your network, and  there is no IP address showing in the main screen proceed this way:](../../../pictures/ZucUuyZuaQfhvvDi.jpg) ![Activate Developer mode by following these steps:](../../../pictures/utISCdS4bTxFPhLC.jpg) ![Navigate the menu SYSTEM&gt;Maintenance&gt;Diagnostics&gt;Developer mode](../../../pictures/F1RMoIybHgkUse2n.jpg)

  ![](../../../pictures/ZucUuyZuaQfhvvDi.jpg)

  ![](../../../pictures/utISCdS4bTxFPhLC.jpg)

  ![](../../../pictures/F1RMoIybHgkUse2n.jpg)

  * If you are connected to your network, and there is no IP address showing in the main screen proceed this way:
  * Activate Developer mode by following these steps:
  * Navigate the menu SYSTEM>Maintenance>Diagnostics>Developer mode
  * In the next screen, select YES to enable remote login to the printer.
  * The printer will reboot and show the DEV and IP address in the top line of the main screen.
- ## [**Step 4** Download Ultimaker 3 QR Updater](#s149)

  ![Download our Ultimaker 3 QR Updater:](../../../pictures/beIeGOoMMCtyekEi.jpg) ![Click here to download it](../../../pictures/1PcGcBUmfK4VFRub.jpg) ![Click here to download it](../../../pictures/2wMGbiuoXCne4Fwb.jpg)

  ![](../../../pictures/beIeGOoMMCtyekEi.jpg)

  ![](../../../pictures/1PcGcBUmfK4VFRub.jpg)

  ![](../../../pictures/2wMGbiuoXCne4Fwb.jpg)

  * Download our Ultimaker 3 QR Updater:
  * [Click here to download it](https://www.bondtech.se/downloads/firmware/ultimaker/Ultimaker_3_QR_Updater.exe)
- ## [**Step 5** Run The QR Updater](#s150)

  ![Run the «Ultimaker 3 QR Updater» executable file.](../../../pictures/kOrBGgwECOUCp32M.jpg)

  * Run the «Ultimaker 3 QR Updater» executable file.
  * Allow for the application to make changes in your device when requested.
  * Accept or change where the installer will place the required files.
  * Click Install
- ## [**Step 6** Login And Update](#s151)

  ![In the upcoming interface input the required data.](../../../pictures/fCXBNZXUXPhuVmSL.jpg)

  * In the upcoming interface input the required data.
  * Use the IP provided by the 3D printer interface.
  * For your convenience the default user and password of the Ultimaker 3 are already set.
  * If you have changed these values please replace them with the updated ones.
  * Click Update.
- ## [**Step 7** Finishing Update](#s152)

  ![A CMD window will be open during the update.](../../../pictures/Zayb3YxNccciuaQT.jpg)

  * A CMD window will be open during the update.
  * After “Update Complete!” you can close the window.
  * **You are ready to use the Bondtech QR extruders on your Ultimaker 3!!**

Almost done!

Finish Line
