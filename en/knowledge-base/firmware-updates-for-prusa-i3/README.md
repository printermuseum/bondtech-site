<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://www.bondtech.se/en/knowledge-base/firmware-updates-for-prusa-i3/ from 2026-12-24. Text and pictures belong to Bondtech AB.

# Bondtech Firmware Variation Updates For Prusa 3D Printers

![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDIwIiBoZWlnaHQ9IjQwMyIgdmlld0JveD0iMCAwIDEwMjAgNDAzIj48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBzdHlsZT0iZmlsbDojY2ZkNGRiO2ZpbGwtb3BhY2l0eTogMC4xOyIvPjwvc3ZnPg==)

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
* [3.14.1 Firmware](#tab_3.14.1-firmware)
* [3.14.0 Firmware](#tab_3.14.0-firmware)
* [3.13.3 Firmware](#tab_3.13.3-firmware)
* [3.13.2 Firmware](#tab_3.13.2-firmware)
* [3.13.1 Firmware](#tab_3.13.1-firmware)
* [3.13.0 Firmware](#tab_3.13.0-firmware)
* [Older versions](#tab_older-versions)

Applies to the following models:

[![Prusa I3 MK2.5-MK3 Extruder upgrade](../../../wp-content/uploads/2018/12/Prusa-MKX-1_web.jpg)](https://www.bondtech.se/product/prusa-i3-mk2-5-mk3-extruder-upgrade/)

[Quick View](#quick-view)

[Prusa I3 MK2.5-MK3 Extruder upgrade](https://www.bondtech.se/product/prusa-i3-mk2-5-mk3-extruder-upgrade/)

$105.00

[![Product image of a Bondtech BMG extruder upgrade for Prusa i3 MK3S](../../../wp-content/uploads/2019/06/Prusa-i3-MK3S-1200x800-7.jpg)](https://www.bondtech.se/product/prusa-i3-mk3s-extruder-upgrade/)

[Quick View](#quick-view)

[Prusa I3 MK2.5S / MK3S / MK3S+ Extruder upgrade IDGA](https://www.bondtech.se/product/prusa-i3-mk3s-extruder-upgrade/)

$110.00

[![Product picture](../../../wp-content/uploads/2019/08/ProductPic-6579-1200x1200.jpg)](https://www.bondtech.se/product/prusa-i3-mk3s-mosquito-extruder-upgrade/)

[Quick View](#quick-view)

[Prusa i3 MK3S+/MK3S / MK2.5S Mosquito IDGA](https://www.bondtech.se/product/prusa-i3-mk3s-mosquito-extruder-upgrade/)

$113.00

## Based on 3.14.1 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S & MMU3 Support

This firmware release **supports Bondtech customers that are using the MMU2S or MMU3** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.14.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.1 "About Prusa Firmware 3.14.1 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3141** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito_Magnum.zip)  351 KB

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito-SliceE\_HT\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito_Magnum-SliceE_HT.zip)  351 KB

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito\_Magnum-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito_Magnum-PT1000.zip)  351 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito.zip)  351 KB

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito-SliceE\_HT.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito-SliceE_HT.zip)  266 KB

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-Mosquito-PT1000.zip)  351 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3S Using Revo Six](#accordion-item-for-mk3s-using-revo-six)

#### For EINSy 10a Mainboards

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-E3DREVO.zip)  351 KB

[FW3141-Build8552-Bondtech-MK3S-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3141-Build8552-Bondtech-MK3-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3 Using Revo Six](#accordion-item-for-mk3-using-revo-six)

#### For EINSy 10a Mainboards

[FW3141-Build8552-Bondtech-MK3-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3-EINSy10a-E3DREVO.zip)  351 KB

[FW3141-Build8552-Bondtech-MK3-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3141-Build8552-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3141-Build8552-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3141-Build8552-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3141-Build8552-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3141-Build8552-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3141-Build8552-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3141-Build8552-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.14.0 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S & MMU3 Support

This firmware release **supports Bondtech customers that are using the MMU2S or MMU3** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.14.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.0 "About Prusa Firmware 3.14.0 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3140** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito_Magnum.zip)  351 KB

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito-SliceE\_HT\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito_Magnum-SliceE_HT.zip)  351 KB

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito\_Magnum-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito_Magnum-PT1000.zip)  351 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito.zip)  351 KB

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito-SliceE\_HT.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito-SliceE_HT.zip)  266 KB

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-Mosquito-PT1000.zip)  351 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3S Using Revo Six](#accordion-item-for-mk3s-using-revo-six)

#### For EINSy 10a Mainboards

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-E3DREVO.zip)  351 KB

[FW3140-Build8370-Bondtech-MK3S-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3140-Build8370-Bondtech-MK3-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3 Using Revo Six](#accordion-item-for-mk3-using-revo-six)

#### For EINSy 10a Mainboards

[FW3140-Build8370-Bondtech-MK3-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3-EINSy10a-E3DREVO.zip)  351 KB

[FW3140-Build8370-Bondtech-MK3-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3140-Build8370-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3140-Build8370-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3140-Build8370-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3140-Build8370-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3140-Build8370-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3140-Build8370-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3140-Build8370-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.13.3 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S & MMU3 Support

This firmware release **supports Bondtech customers that are using the MMU2S or MMU3** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.13.3 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.3 "About Prusa Firmware 3.13.3 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3133** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  351 KB

[FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  351 KB

[FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum-PT1000.zip)  351 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  351 KB

[FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip)  351 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3S Using Revo Six](#accordion-item-for-mk3s-using-revo-six)

#### For EINSy 10a Mainboards

[FW3133-Build7864-Bondtech-MK3S-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-EINSy10a-E3DREVO.zip)  351 KB

[FW3133-Build7864-Bondtech-MK3S-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3133-Build7864-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3 Using Revo Six](#accordion-item-for-mk3-using-revo-six)

#### For EINSy 10a Mainboards

[FW3133-Build7864-Bondtech-MK3-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3-EINSy10a-E3DREVO.zip)  351 KB

[FW3133-Build7864-Bondtech-MK3-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3133-Build7864-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3133-Build7864-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3133-Build7864-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3133-Build7864-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3133-Build7864-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3133-Build7864-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3133-Build7864-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.13.2 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S & MMU3 Support

This firmware release **supports Bondtech customers that are using the MMU2S or MMU3** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.13.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.2 "About Prusa Firmware 3.13.2 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3132** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  351 KB

[FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  351 KB

[FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum-PT1000.zip)  351 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  351 KB

[FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip)  351 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3S Using Revo Six](#accordion-item-for-mk3s-using-revo-six)

#### For EINSy 10a Mainboards

[FW3132-Build7846-Bondtech-MK3S-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-EINSy10a-E3DREVO.zip)  351 KB

[FW3132-Build7846-Bondtech-MK3S-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3132-Build7846-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3 Using Revo Six](#accordion-item-for-mk3-using-revo-six)

#### For EINSy 10a Mainboards

[FW3132-Build7846-Bondtech-MK3-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3-EINSy10a-E3DREVO.zip)  351 KB

[FW3132-Build7846-Bondtech-MK3-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3132-Build7846-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3132-Build7846-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3132-Build7846-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3132-Build7846-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3132-Build7846-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3132-Build7846-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3132-Build7846-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.13.1 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S & MMU3 Support

This firmware release **supports Bondtech customers that are using the MMU2S or MMU3** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.13.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.1 "About Prusa Firmware 3.13.1 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3131** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  351 KB

[FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  351 KB

[FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum-PT1000.zip)  351 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  351 KB

[FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip)  351 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3S Using Revo Six](#accordion-item-for-mk3s-using-revo-six)

#### For EINSy 10a Mainboards

[FW3131-Build7615-Bondtech-MK3S-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-EINSy10a-E3DREVO.zip)  351 KB

[FW3131-Build7615-Bondtech-MK3S-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3131-Build7615-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3 Using Revo Six](#accordion-item-for-mk3-using-revo-six)

#### For EINSy 10a Mainboards

[FW3131-Build7615-Bondtech-MK3-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3-EINSy10a-E3DREVO.zip)  351 KB

[FW3131-Build7615-Bondtech-MK3-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3131-Build7615-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3131-Build7615-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3131-Build7615-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3131-Build7615-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3131-Build7615-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3131-Build7615-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3131-Build7615-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

## Based on 3.13.0 Firmware for MK3, MK3S, MK3S+, MK2.5 and MK2.5S

The firmware archives you will find below are based on the Prusa release mentioned above. All updates were done by Bondtech to optimize the usage of our BMG based hardware and sometimes to tweak specific features. You may find more information on the release notes below.

### MMU2S & MMU3 Support

This firmware release **supports Bondtech customers that are using the MMU2S or MMU3** with Prusa i3 MK25s or MK3s, and E3D or Mosquito hotends. Expand the tab that fits your 3D printer and choose the firmware file most adjusted to your configuration.

### About this release

Please read Prusa’s release note to know about all changes : [3.13.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.0 "About Prusa Firmware 3.13.0 release")

### Source Code

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3130** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

> **Remember!**
>  The HT firmware versions should only be used with Slice's 450C thermistors.
> For Slice's 300C thermistor, choose the non HT version.
>
> **Do not use any of the files below with LGX based Upgrade Kits.**
> For LGX based upgrade kits look for firmware on the related Product Page.

[For MK3S Using Mosquito Magnum](#accordion-item-for-mk3s-using-mosquito-magnum)

#### For EINSy 10a Mainboards

[FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum.zip)  351 KB

[FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito_Magnum.zip)  351 KB

[FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito\_Magnum-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito_Magnum-PT1000.zip)  351 KB

[For MK3S Using Mosquito](#accordion-item-for-mk3s-using-mosquito)

#### For EINSy 10a Mainboards

[FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito.zip)  351 KB

[FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-SliceE\_HT-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-SliceE_HT-Mosquito.zip)  266 KB

[FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-Mosquito-PT1000.zip)  351 KB

[For MK3S Using AllMetal V6](#accordion-item-for-mk3s-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3S Using Revo Six](#accordion-item-for-mk3s-using-revo-six)

#### For EINSy 10a Mainboards

[FW3130-Build7609-Bondtech-MK3S-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-EINSy10a-E3DREVO.zip)  351 KB

[FW3130-Build7609-Bondtech-MK3S-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK3 Using AllMetal V6](#accordion-item-for-mk3-using-allmetal-v6)

#### For EINSy 10a Mainboards

[FW3130-Build7609-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3-16-EINSy10a-E3Dv6full.zip)  351 KB

[For MK3 Using Revo Six](#accordion-item-for-mk3-using-revo-six)

#### For EINSy 10a Mainboards

[FW3130-Build7609-Bondtech-MK3-EINSy10a-E3DREVO.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3-EINSy10a-E3DREVO.zip)  351 KB

[FW3130-Build7609-Bondtech-MK3-EINSy10a-E3DREVO\_HF\_60W.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3-EINSy10a-E3DREVO_HF_60W.zip)  351 KB

[For MK2.5S Using Mosquito Magnum](#accordion-item-for-mk2.5s-using-mosquito-magnum)

#### For RAMBo 10a Mainboards

[FW3130-Build7609-Bondtech-MK25S-RAMBo10a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25S-RAMBo10a-Mosquito_Magnum.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3130-Build7609-Bondtech-MK25S-RAMBo13a-Mosquito\_Magnum.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25S-RAMBo13a-Mosquito_Magnum.zip)  1.16 MB

[For MK2.5S Using Mosquito](#accordion-item-for-mk2.5s-using-mosquito)

#### For RAMBo 10a Mainboards

[FW3130-Build7609-Bondtech-MK25S-RAMBo10a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25S-RAMBo10a-Mosquito.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3130-Build7609-Bondtech-MK25S-RAMBo13a-Mosquito.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25S-RAMBo13a-Mosquito.zip)  1.16 MB

[For MK2.5S Using AllMetal V6](#accordion-item-for-mk2.5s-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3130-Build7609-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25S-RAMBo10a-E3Dv6full.zip)  1.16 MB

#### For RAMBo 13a Mainboards

[FW3130-Build7609-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25S-RAMBo13a-E3Dv6full.zip)  1.16 MB

[For MK2.5 Using AllMetal V6](#accordion-item-for-mk2.5-using-allmetal-v6)

#### For RAMBo 10a Mainboards

[FW3130-Build7609-Bondtech-MK25-RAMBo10a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25-RAMBo10a-E3Dv6full.zip)  1.18 MB

#### For RAMBo 13a Mainboards

[FW393-Build4117-Bondtech-MK25-RAMBo13a-E3Dv6full.zip](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK25-RAMBo13a-E3Dv6full.zip)  1.18 MB

### For versions previous to 3.13.0

Click the link below to visit our GitHub and browse to clone or download.

> [All **Bondtech MK3 FW** branches](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

* [Firmware for LGX and Mosquito](#tab_firmware-for-lgx-and-mosquito)
* [3.14.1 Firmware](#tab_3.14.1-firmware)
* [3.14.0 Firmware](#tab_3.14.0-firmware)
* [3.13.3 Firmware](#tab_3.13.3-firmware)
* [3.13.2 Firmware](#tab_3.13.2-firmware)
* [3.13.1 Firmware](#tab_3.13.1-firmware)
* [3.13.0 Firmware](#tab_3.13.0-firmware)
* [Older versions](#tab_older-versions)

Applies to the following models:

[![right view](../../../wp-content/uploads/2021/09/LGX-Mosquito-Prusa-upgrade-kit-6321-2500px.jpg)](../../../product/bondtech-lgx-for-mk3s-mosquito/index.html)

[Quick View](#quick-view)

[Bondtech LGX for MK3S & Mosquito](../../../product/bondtech-lgx-for-mk3s-mosquito/index.html)

From: $178.00

### Based on Prusa v3.14.1

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-LGX-Mosquito.zip "Download FW3141 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-LGX-Mosquito-SliceE_HT.zip "Download FW3141 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.1/FW3141-Build8552-Bondtech-MK3S-EINSy10a-LGX-Mosquito-PT1000.zip "Download FW3141 Build 6243 for LGX on Prusa with Mosquito & PT1000 RTD").

Please read Prusa’s release note to know about all changes : [3.14.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.1 "3.14.1 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3141** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.14.0

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-LGX-Mosquito.zip "Download FW3140 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-LGX-Mosquito-SliceE_HT.zip "Download FW3140 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.14.0/FW3140-Build8370-Bondtech-MK3S-EINSy10a-LGX-Mosquito-PT1000.zip "Download FW3140 Build 6243 for LGX on Prusa with Mosquito & PT1000 RTD").

Please read Prusa’s release note to know about all changes : [3.14.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.0 "3.14.0 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3140** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.13.3

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3133 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3133 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.3/FW3133-Build7864-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito-PT1000.zip "Download FW3133 Build 6243 for LGX on Prusa with Mosquito & PT1000 RTD").

Please read Prusa’s release note to know about all changes : [3.13.3 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.3 "3.13.3 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3133** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.13.2

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3132 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3132 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.2/FW3132-Build7846-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito-PT1000.zip "Download FW3132 Build 6243 for LGX on Prusa with Mosquito & PT1000 RTD").

Please read Prusa’s release note to know about all changes : [3.13.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.2 "3.13.2 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3132** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.13.1

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3131 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3131 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.1/FW3131-Build7615-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito-PT1000.zip "Download FW3131 Build 6243 for LGX on Prusa with Mosquito & PT1000 RTD").

Please read Prusa’s release note to know about all changes : [3.13.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.1 "3.13.1 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3131** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### Based on Prusa v3.13.0

**If you are using stock, Bondtech or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito.zip "Download FW3130 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-LGX-Slice_HT-Mosquito.zip "Download FW3130 Build 6243 for LGX on Prusa with Mosquito").

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/Firmware/3.13.0/FW3130-Build7609-Bondtech-MK3S-16-EINSy10a-LGX-Mosquito-PT1000.zip "Download FW3130 Build 6243 for LGX on Prusa with Mosquito & PT1000 RTD").

Please read Prusa’s release note to know about all changes : [3.13.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.0 "3.13.0 Firmware")

Click the link below to visit the **Source Code page** to clone or download.

> [Select the **Bondtech MK3 FW3130** branch](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

### For versions previous to 3.13.0

Click the link below to visit our GitHub and browse to clone or download.

> [All **Bondtech MK3 FW** branches](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

* [Firmware for LGX Shortcut](#tab_firmware-for-lgx-shortcut)
* [3.14.1 Firmware](#tab_3.14.1-firmware)
* [3.14.0 Firmware](#tab_3.14.0-firmware)
* [3.13.3 Firmware](#tab_3.13.3-firmware)
* [3.13.2 Firmware](#tab_3.13.2-firmware)
* [3.13.1 Firmware](#tab_3.13.1-firmware)
* [3.13.0 Firmware](#tab_3.13.0-firmware)
* [Older versions](#tab_older-versions)

Applies to the following models:

[![Bondtech LGX Shortcut Copperhead for Prusa MK3S](../../../wp-content/uploads/2022/01/LGX-Shortcut-Copperhead-Upgrade-Kit-for-MK3S-2500px.jpg)](../../../product/bondtech-lgx-shortcut-copperhead-for-prusa-mk3s/index.html)

[Quick View](#quick-view)

[Bondtech LGX Shortcut Copperhead for Prusa MK3S](../../../product/bondtech-lgx-shortcut-copperhead-for-prusa-mk3s/index.html)

From: $229.00

[![Bondtech LGX Shortcut Mosquito For Prusa MK3S](../../../wp-content/uploads/2022/01/LGX-Shortcut-Mosquito-Upgrade-Kit-for-MK3S-2500px.jpg)](../../../product/bondtech-lgx-shortcut-mosquito-for-prusa-mk3s/index.html)

[Quick View](#quick-view)

[Bondtech LGX Shortcut Mosquito For Prusa MK3S](../../../product/bondtech-lgx-shortcut-mosquito-for-prusa-mk3s/index.html)

From: $290.00

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.14.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3141-Build8551-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3141-Build8551-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Copperhead-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3141-Build8551-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Copperhead-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.14.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.1 "Prusa 3.14.1 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3141 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.14.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3141-Build8551-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3141-Build8551-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Mosquito-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3141-Build8551-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Mosquito-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.14.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.1 "Prusa 3.14.1 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3141 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.14.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3140-Build8370-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3140-Build8370-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Copperhead-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3140-Build8370-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Copperhead-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.14.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.0 "Prusa 3.14.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3140 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.14.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3140-Build8370-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3140-Build8370-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Mosquito-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3140-Build8370-Bondtech-LGX-Shortcut-MK3S-EINSy10a-Mosquito-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.14.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.14.0 "Prusa 3.14.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3140 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.13.3

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3133-Build7864-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3133-Build7864-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3133-Build7864-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.3 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.3 "Prusa 3.13.3 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3133 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.13.3

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3133-Build7864-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3133-Build7864-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3133-Build7864-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.3 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.3 "Prusa 3.13.3 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3133 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.13.2

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3132-Build7846-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3132-Build7846-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3132-Build7846-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.2 "Prusa 3.13.2 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3132 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.13.2

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3132-Build7846-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3132-Build7846-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3132-Build7846-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.2 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.2 "Prusa 3.13.2 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3132 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.13.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3131-Build7615-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3131-Build7615-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3131-Build7615-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.1 "Prusa 3.13.1 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3131 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.13.1

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3131-Build7615-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3131-Build7615-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3131-Build7615-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.1 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.1 "Prusa 3.13.1 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3131 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Copperhead](#accordion-item-for-mk3s-using-lgx-shortcut-copperhead)

### Based on Prusa v3.13.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3130-Build7610-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3130-Build7610-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3130-Build7610-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Copperhead-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.0 "Prusa 3.13.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3130 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

[For MK3S Using LGX Shortcut Mosquito](#accordion-item-for-mk3s-using-lgx-shortcut-mosquito)

### Based on Prusa v3.13.0

**If you are using stock or Slice's 300C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3130-Build7610-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito.zip).

**If you are using Slice's 450C thermistor and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3130-Build7610-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-SliceE-HT.zip).

**If you are using Slice's 500C PT1000 RTD and EINSy10A board**
[Click here to download an archive with the firmware](../../../downloads/firmware/prusa/FW3130-Build7610-Bondtech-LGX-Shortcut-MK3S-16-EINSy10a-Mosquito-PT1000.zip).

Please read Prusa’s release note to know about all changes : [3.13.0 Firmware](https://github.com/prusa3d/Prusa-Firmware/releases/tag/v3.13.0 "Prusa 3.13.0 Firmware for MK3S")

Click the link below to visit the **Source Code page** to clone or download.

> [Select **Bondtech MK3 FW3130 LGX**](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all)

### For versions previous to 3.13.0

Click the link below to visit our GitHub and browse to clone or download.

> [All **Bondtech MK3 FW** branches](https://github.com/BondtechAB/Bondtech-Prusa-Firmware/branches/all "Bondtech branch of Prusa firmware")

##### To learn how to install a firmware update on your Prusa i3

[**Click here**](https://support.bondtech.se/Guide/00.%20Bondtech%20Prusa%20i3%20-%20Firmware%20Update/44.html "00. Bondtech Prusa i3 - Firmware Update Guide")
