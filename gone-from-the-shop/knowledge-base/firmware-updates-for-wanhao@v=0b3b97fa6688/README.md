<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20260729141131/https://www.bondtech.se/knowledge-base/firmware-updates-for-wanhao/?v=0b3b97fa6688 from 2026-07-29. Text and pictures belong to Bondtech AB.

# Bondtech Firmware Updates For Wanhao 3D Printers

![](https://b1394146.smushcdn.com/1394146/wp-content/uploads/2019/12/Wanhao-Firmware-Updates-article.jpg?lossy=0&strip=1&webp=1)

# **Bondtech Firmware Updates For Wanhao 3D Printers**

Find below Bondtech firmware to use on Wanhao 3D printers.

Wanhao is a popular chinese manufacturer that presents many interesting models in their product line. Bondtech has available some Wanhao upgrades based on our Bondtech Mini Geared (BMG) extruder, to which we add value by increasing the reliability and performance extrusion of the units. The extra extrusion power and resolution we add to the Wanhao units requires some firmware changes on the Wanhaos powered by Bondtech.

Updating a printer firmware may be challenging for some people, but with this article we want to make the process more accessible.

This list may be updated if there is a new firmware update from Bondtech. Older versions will stay on bottom, and the new on top.

##### Use only firmware that matches your hardware setup.

* [How To Choose](#tab_how-to-choose)
* [Using Wanhao D6 Kit](#tab_using-wanhao-d6-kit)

### Instructions On How To Choose The Right Firmware:

1. Identify which Bondtech extruder you are using to upgrade your Wanhao;
> **Select the according extruder kit tab on the left**.

2. Identify your Wanhao model;
> **Select the according Wanhao model in the accordion tab on the bottom**.

### Updating Wanhao models with the Wanhao D6 kit

The Wanhao D5 kit uses a gear reduction to create high extrusion resolution and high torque. Because of this, the E-step value needs to be increased from 96 to 415. The E-step is the value that tells the printer how many steps to send to the motor for each mm of filament. Adding this upgrade kit increases the extrusion resolution above 4 fold.

Because the new extruder pushes out the stepper motor, there is a shorter Y axis available. The Y max position is 183mm.

Because we are using a geared extruder we need to reverse the direction in which the stepper motor turns, otherwise the motor will rotate the wrong way.

### Summary of Bondtech Specific Changes

* Set E-step to 415: #define DEFAULT\_AXIS\_STEPS\_PER\_UNIT{80,80,400,415}
* Set Max Y axis to 183mm: #define Y\_MAX\_POS 183
* Reverse direction of extruder motor: #define INVERT\_E0\_DIR true

> After installing the new firmware perform a “Factory Reset” from the LCD panel to make sure the new values are used.
>
> After the Factory Reset, don’t forget to level your build plate.

[For Wanhao D6 MK2](#accordion-item-for-wanhao-d6-mk2)

[![](https://b1394146.smushcdn.com/1394146/wp-content/uploads/2019/10/download-icon.png?lossy=0&strip=1&webp=1)](https://test.bondtech.se/downloads/firmware/wanhao/bondtech_fw_WD6v2.4_E0reverse.zip)

**< click this image to download the firmware archive for Wanhao D6 MK2**

**Use Cura to install this Marlin based Custom Firmware**
The update process is similar to the one we have in the Creality Firmware Update Guide. Click the image to read it.

[![](https://b1394146.smushcdn.com/1394146/wp-content/uploads/2019/11/kRuHOGnMDZVIypON-400x300.jpg?lossy=0&strip=1&webp=1)](../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)

[For Wanhao D6](#accordion-item-for-wanhao-d6)

[![](https://b1394146.smushcdn.com/1394146/wp-content/uploads/2019/10/download-icon.png?lossy=0&strip=1&webp=1)](https://test.bondtech.se/downloads/firmware/wanhao/bondtech_fw_WD6.zip)

**< click this image to download the firmware archive for Wanhao D6**

**Use Cura to install this Marlin based Custom Firmware**
The update process is similar to the one we have in the Creality Firmware Update Guide. Click the image to read it.

[![](https://b1394146.smushcdn.com/1394146/wp-content/uploads/2019/11/kRuHOGnMDZVIypON-400x300.jpg?lossy=0&strip=1&webp=1)](../../../support/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10/README.md)
