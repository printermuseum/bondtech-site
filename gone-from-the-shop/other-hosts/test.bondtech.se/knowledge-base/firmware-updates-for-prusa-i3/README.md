<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20260715094623/https://test.bondtech.se/knowledge-base/firmware-updates-for-prusa-i3/ from 2026-07-15. Text and pictures belong to Bondtech AB.

# Bondtech Firmware Variation Updates For Prusa 3D Printers

![](https://test.bondtech.se/wp-content/uploads/2019/11/Prusa-Firmware-Updates-article-1.jpg)

# **Bondtech Firmware Variation Updates For Prusa 3D Printers**

Find below all available Bondtech versions of Prusa firmware.

Prusa is doing an amazing job on continuously improving the firmware they supply to run their 3D printers. Bondtech is also doing an amazing job, if we can say it ourselves, on adding value to the many already awesome Prusa printers. Our hardware does add something extra to the Prusa units, and because of that, we always need to sprinkle a bit of firmware magic dust to every new version Prusa releases.

This presents us, and our customers, some challenges we will try to overcome here. Below you will find several groups, each one relating to a specific Prusa Firmware version. Inside each group several tabs host the multiple versions we have prepared to be used with our products.

This list will be updated every time there is a new firmware version from Prusa, by keeping older versions on bottom, and the new on top.

### Instructions On How To Choose The Right Firmware:

1. Identify your Prusa model to select the proper accordion tab inside each firmware tab;
   > To check which printer model you have, in the LCD menu, you will see the model name in the bottom line of the main screen.

   - Identify your Prusa's mainboard version;
     > In the LCD menu, go to Support. and scroll down to the second line below the
     > - - - - - - - - - - - - - - and you will see the mainboard version (eg: RAMBo10a; RAMBo13a; EINSy10a;...).

     - Identify any hardware setup variant you may have and relate it to the files available.
       > Hardware setup variants include, so far, the presence of Slice Engineering HT Thermistor . Others may be added in the Future.

[Firmware file naming rules and examples](#accordion-item-firmware-file-naming-rules-and-examples)

##### About the firmware files naming

The name of the firmware file you download should match your setup.

**Take the following as an example:**

notice the **printer model**:
bondtech\_fw\_**MK25s**\_RAMBo10a\_3.8.1-SliceE-HT-Mosquito\_Magnum

notice the **mainboard model**:
bondtech\_fw\_MK25s\_**RAMBo10a**\_3.8.1-SliceE-HT-Mosquito\_Magnum

notice the base **Prusa firmware**:
bondtech\_fw\_MK25s\_RAMBo10a\_**3.8.1**-SliceE-HT-Mosquito\_Magnum

notice the **HT thermistor**:
bondtech\_fw\_MK25s\_RAMBo10a\_3.8.1-**SliceE-HT**-Mosquito\_Magnum

notice the **Mosquito Magnum hot end**:
bondtech\_fw\_MK25s\_RAMBo10a\_3.8.1-SliceE-HT-**Mosquito\_Magnum**

If there is no mention to thermistor or hotend models, the firmware file is used to the default ones supplied by Prusa in your 3D printer.

* [Firmware for BMG Based](#tab_firmware-for-bmg-based)
* [3.12.2 Firmware](#tab_3.12.2-firmware)
* [3.12.1 Firmware](#tab_3.12.1-firmware)
* [3.12.0 Firmware](#tab_3.12.0-firmware)
* [3.11.0 Firmware](#tab_3.11.0-firmware)
* [3.10.1 Firmware](#tab_3.10.1-firmware)
* [3.10.0 Firmware](#tab_3.10.0-firmware)

Applies to the following models:

[![Prusa I3 MK2.5-MK3 Extruder upgrade](https://test.bondtech.se/wp-content/uploads/2018/12/Prusa-MKX-1_web-300x225.jpg)](https://test.bondtech.se/product/prusa-i3-mk2-5-mk3-extruder-upgrade/)

[Quick View](#quick-view)

[Prusa I3 MK2.5-MK3 Extruder upgrade](https://test.bondtech.se/product/prusa-i3-mk2-5-mk3-extruder-upgrade/)

$105.00

[![Product image of a Bondtech BMG extruder upgrade for Prusa i3 MK3S](https://test.bondtech.se/wp-content/uploads/2019/06/Prusa-i3-MK3S-1200x800-7-300x225.jpg)](https://test.bondtech.se/product/prusa-i3-mk3s-extruder-upgrade/)

[Quick View](#quick-view)

[Prusa I3 MK2.5S / MK3S / MK3S+ Extruder upgrade IDGA](https://test.bondtech.se/product/prusa-i3-mk3s-extruder-upgrade/)

$110.00

[![Product picture](https://test.bondtech.se/wp-content/uploads/2019/08/ProductPic-6579-1200x1200-300x225.jpg)](https://test.bondtech.se/product/prusa-i3-mk3s-mosquito-extruder-upgrade/)

[Quick View](#quick-view)

[Prusa i3 MK3S+/MK3S / MK2.5S Mosquito IDGA](https://test.bondtech.se/product/prusa-i3-mk3s-mosquito-extruder-upgrade/)

$113.00

## Based on 3.12.2 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S Support

This firmware release **supports Bondtech customers that are using the MMU2S** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.12.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.2 "About Prusa Firmware 3.12.2 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3122** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  351 KB

[FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  351 KB

[FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum-PT1000.zip)  351 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  351 KB

[FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip)  351 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3122-Build6243-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3122-Build6243-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3122-Build6243-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3122-Build6243-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3122-Build6243-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3122-Build6243-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3122-Build6243-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3122-Build6243-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.12.1 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S Support

This firmware release **supports Bondtech customers that are using the MMU2S** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.12.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.1 "About Prusa Firmware 3.12.1 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3121** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  264 KB

[FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  265 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  264 KB

[FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  264 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3121-Build6197-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  265 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3121-Build6197-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3121-Build6197-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3121-Build6197-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3121-Build6197-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3121-Build6197-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3121-Build6197-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3121-Build6197-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.12.0 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S Support

This firmware release **supports Bondtech customers that are using the MMU2S** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.12.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.0 "About Prusa Firmware 3.12.0 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3120** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  264 KB

[FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  265 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  264 KB

[FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  264 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3120-Build6195-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  265 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3120-Build6195-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3120-Build6195-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3120-Build6195-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3120-Build6195-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3120-Build6195-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3120-Build6195-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3120-Build6195-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.11.0 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S Support

This firmware release **supports Bondtech customers that are using the MMU2S** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.11.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.11.0 "About Prusa Firmware 3.11.0 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3110** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  264 KB

[FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  265 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  264 KB

[FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  264 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3110-Build5475-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  265 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3110-Build5475-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3110-Build5475-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3110-Build5475-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3110-Build5475-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3110-Build5475-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3110-Build5475-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3110-Build5475-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.10.1 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S Support

This firmware release **supports Bondtech customers that are using the MMU2S** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.10.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.1 "About Prusa Firmware 3.10.1 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3101** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  264 KB

[FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  265 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  264 KB

[FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  264 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3101-Build5214-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  265 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3101-Build5214-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3101-Build5214-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3101-Build5214-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3101-Build5214-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3101-Build5214-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3101-Build5214-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3101-Build5214-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.10.0 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S Support

This firmware release **supports Bondtech customers that are using the MMU2S** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Compiled firmware to support the following upgrade kits:

* Bondtech Prusa i3 MK25 / MK3;* Bondtech Prusa i3 MK25s / MK3s;* Bondtech Prusa i3 MK25s / MK3s Mosquito.

Firmware based on Prusa's latest release with adjustments to support bondtech extruders. Please read Prusa's release note to know about all changes : [3.10.0 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.0)

### Summary of Bondtech Specific Changes

* Adjusted Load/Unload filament sequence.* MK3/MK3s: Variants for Slice Engineering's High temperature thermistor (SE\_HT-thermistor).* MK3/MK3s: Changed microstep resolution to 16.* MK3s/MK25s: Correct Z\_MAX\_POS adjustments to allow XYZ Calibration.* MK3s/Mk25s: Adjusted mmu.cpp to correct values for E3Dv6, Mosquito and Mosquito Magnum together with the Bondtech extruder when preforming can\_load and mmu\_load\_to\_nozzle.* Full speed enabled for custom fans.

Click the title below that best fits your setup to download the right firmware update.

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  264 KB

[FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  265 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  264 KB

[FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  264 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3100-Build4990-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  265 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3100-Build4990-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3100-Build4990-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3100-Build4990-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3100-Build4990-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3100-Build4990-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3100-Build4990-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3100-Build4990-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.0/FW3100-Build4990-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

[Source Code (For advanced Users)](#accordion-item-source-code-(for-advanced-users))

Click the link below to visit the Source Code page to clone or download.

> [**Bondtech-Prusa-Firmware MK3 FW3100 branch**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/tree/Bondtech-MK3-FW3100)  973 KB

* [Firmware for LGX and Mosquito](#tab_firmware-for-lgx-and-mosquito)
* [3.12.2 Firmware](#tab_3.12.2-firmware)
* [3.12.1 Firmware](#tab_3.12.1-firmware)
* [3.12.0 Firmware](#tab_3.12.0-firmware)
* [3.11.0 Firmware](#tab_3.11.0-firmware)
* [3.10.1 Firmware](#tab_3.10.1-firmware)
* [3.10.0 Firmware](#tab_3.10.0-firmware)

Applies to the following models:

[![right view](https://test.bondtech.se/wp-content/uploads/2021/09/LGX-Mosquito-Prusa-upgrade-kit-6321-2500px-scaled-300x225.jpg)](https://test.bondtech.se/product/bondtech-lgx-for-mk3s-mosquito/)

[Quick View](#quick-view)

[Bondtech LGX for MK3S & Mosquito](https://test.bondtech.se/product/bondtech-lgx-for-mk3s-mosquito/)

From: $178.00

### Based on Prusa v3.12.2

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3122 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3122 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.2/FW3122-Build6243-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito-PT1000.zip "Download FW3122 Build 6243 for LGX on Prusa with Mosquito & PT1000 RTD").

Please read Prusa’s release note to know about all changes : [3.12.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.2 "3.12.2 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3122** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.12.1

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3121 Build 6197 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.1/FW3121-Build6197-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3121 Build 6197 for LGX on Prusa with Mosquito").

Please read Prusa’s release note to know about all changes : [3.12.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.1 "3.12.1 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3121** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.12.0

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3120 Build 6195 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.12.0/FW3120-Build6195-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3120 Build 6195 for LGX on Prusa with Mosquito").

Please read Prusa’s release note to know about all changes : [3.12.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.0 "3.12.0 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3120** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.11.0

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3110 Build 5214 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.11.0/FW3110-Build5475-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3110 Build 5214 for LGX on Prusa with Mosquito").

Please read Prusa’s release note to know about all changes : [3.11.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.11.0)

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3110** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.10.1

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3101 Build 5214 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.10.1/FW3101-Build5214-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3101 Build 5214 for LGX on Prusa with Mosquito").

Please read Prusa’s release note to know about all changes : [3.10.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.1)

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3101** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

#### Based on Prusa v3.10.0

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3100-Build4993-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3100-Build4993-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip).

Please read Prusa’s release note to know about all changes : [3.10.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.0)

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3100** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

* [Firmware for LGX Shortcut](#tab_firmware-for-lgx-shortcut)
* [3.12.2 Firmware](#tab_3.12.2-firmware)
* [3.12.1 Firmware](#tab_3.12.1-firmware)
* [3.12.0 Firmware](#tab_3.12.0-firmware)
* [3.11.0 Firmware](#tab_3.11.0-firmware)
* [3.10.1 Firmware](#tab_3.10.1-firmware)
* [3.10.0 Firmware](#tab_3.10.0-firmware)

Applies to the following models:

[![Bondtech LGX Shortcut Copperhead for Prusa MK3S](https://test.bondtech.se/wp-content/uploads/2022/01/LGX-Shortcut-Copperhead-Upgrade-Kit-for-MK3S-2500px-scaled-300x225.jpg)](https://test.bondtech.se/product/bondtech-lgx-shortcut-copperhead-for-prusa-mk3s/)

[Quick View](#quick-view)

[Bondtech LGX Shortcut Copperhead for Prusa MK3S](https://test.bondtech.se/product/bondtech-lgx-shortcut-copperhead-for-prusa-mk3s/)

From: $229.00

[![Bondtech LGX Shortcut Mosquito For Prusa MK3S](https://test.bondtech.se/wp-content/uploads/2022/01/LGX-Shortcut-Mosquito-Upgrade-Kit-for-MK3S-2500px-scaled-300x225.jpg)](https://test.bondtech.se/product/bondtech-lgx-shortcut-mosquito-for-prusa-mk3s/)

[Quick View](#quick-view)

[Bondtech LGX Shortcut Mosquito For Prusa MK3S](https://test.bondtech.se/product/bondtech-lgx-shortcut-mosquito-for-prusa-mk3s/)

From: $299.00

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.12.2

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3122-Build6242-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3122-Build6242-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3122-Build6242-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.12.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.2 "Prusa 3.12.2 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3122 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.12.2

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3122-Build6242-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3122-Build6242-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3122-Build6242-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.12.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.2 "Prusa 3.12.2 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3122 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.12.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3121-Build6198-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3121-Build6198-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.12.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.1 "Prusa 3.12.1 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3121 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.12.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3121-Build6198-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3121-Build6198-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.12.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.1 "Prusa 3.12.1 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3121 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.12.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3120-Build6193-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3120-Build6193-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.12.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.0 "Prusa 3.12.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3120 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.12.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3120-Build6193-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3120-Build6193-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.12.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.12.0 "Prusa 3.12.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3120 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.11.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3110-Build5471-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3110-Build5471-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.11.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.11.0 "Prusa 3.11.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3110 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.11.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3110-Build5471-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3110-Build5471-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.11.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.11.0 "Prusa 3.11.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3110 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.10.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3101-Build5211-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3101-Build5211-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.10.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.1)

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3101 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.10.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3101-Build5211-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3101-Build5211-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.10.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.1)

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3101 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

#### Based on Prusa v3.10.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3100-Build4992-Bondtech-LGX_FF-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3100-Build4992-Bondtech-LGX_FF-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.10.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.0)

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3100 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

#### Based on Prusa v3.10.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3100-Build4992-Bondtech-LGX_FF-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://test.bondtech.se/downloads/firmware/prusa/FW3100-Build4992-Bondtech-LGX_FF-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

Please read Prusa’s release note to know about all changes : [3.10.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.10.0)

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3100 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

##### To learn how to install a firmware update on your Prusa i3

[**Click here**](../../../../../support/Guide/00.%20Bondtech%20Prusa%20i3%20-%20Firmware%20Update/44/index.html "00. Bondtech Prusa i3 - Firmware Update Guide")
