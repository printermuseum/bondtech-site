<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://www.bondtech.se/2018/05/03/load-unload-script/ from 2026-12-24. Text and pictures belong to Bondtech AB.

# Load / Unload script - Bondtech

In order to load or unload the filament in your printer a simple G-code script can be used.
Thees script can be copied to your SD-Card and be executed by simply selecting to print the specific program and it will be executed accordingly.
Name your file so something that is easy to remember and maybe also put them in a subfolder on the SD-card for easy access.
Name your file ex. “load.gcode” so the printer will recognize the file as a programThere are two versions of each load/unload script, a simple version and a more advanced version. Please note that you will have to put in the lenght of the bowden tube on your printer in order to get the function working properly.**The scripts can be downloaded as a zip-file on this [link](https://drive.google.com/open?id=1TDAyAE9IdSmTD5JSIBqBTcX3p_NbcR3c)**

#### Simple version of Load-script

G92 E0 ;Reset the position of the extruder
G1 E600 F2000 ;Feed 600 mm of filament at 2000 mm/minute speed, change 600 to the lenght of your bowdentube.
G92 E0 ;Reset the position of the extruder

#### Simple version of Unload-script

G92 E0 ;Reset the position of the extruder
G1 E-700 F2000 ;Retract 700 mm of filament at 2000 mm/minute speed, change 700 to the lenght of your bowdentube + 100 mm.
G92 E0 ;Reset the position of the extruder

#### Advanced version of Load-script

G21 ;Let the printer know you are following this point with metric values
G90 ;Let the printer know you are using absolute positioning
M109 S200.000 ;Heat hotend to 200C for PLA ‘S245.000’ for ABS
G92 E0 ;Reset the position of the extruder
G1 E600 F2000 ;Feed 600 mm of filament at 2000 mm/minute speed, change 600 to the lenght of your bowdentube.
G92 E0 ;Reset the position of the extruder

#### Advanced version of Unload-script

G21 ;Let the printer know you are following this point with metric values
G90 ;Let the printer know you are using absolute positioning
M109 S200.000 ;Heat hotend to 200C for PLA ‘S245.000’ for ABS
G92 E0 ;Reset the position of the extruder
G1 E10 F100 ; Extrude a short distance before unloading to avoid blob forming
G92 E0 ;Reset the position of the extruder
G1 E-700 F2000 ;Retract 700 mm of filament at 2000 mm/minute speed, change 700 to the lenght of your bowdentube + 100 mm.
G92 E0 ;Reset the position of the extruder
M117 REMOVE FILAMENT NOW ;Display message on LCD-display to remove the filament

## Latest Bondtech Blog Posts

[![](../../../../wp-content/uploads/2025/12/bondtech_UPG01PRS41804_Founders_Edition_INDX_For_CORE_One_8-tools_DSC0552_3750x2500-2048x1366.jpg)](https://www.bondtech.se/2026/07/29/indx-hardened-nozzles-update/)

Bondtech INDX NEWS

##### [INDX – Hardened Nozzles Update](https://www.bondtech.se/2026/07/29/indx-hardened-nozzles-update/)

July 29, 2026

Dear customers, You backed the INDX before anyone had one in their hands, and we deeply appreciate you putting your faith in our new product. [...]

[![](../../../../wp-content/uploads/2026/01/Bondtech_Production_Floor_0104-2048x1024.jpg)](https://www.bondtech.se/2026/01/23/all-duties-included-at-checkout-for-us-customers/)

NEWS

##### [All Duties Included at Checkout for US Customers](https://www.bondtech.se/2026/01/23/all-duties-included-at-checkout-for-us-customers/)

January 23, 2026

A smoother shopping experience for our customers in the US We’re happy to share an update that makes shopping with us even easier. To improve [...]

[![](../../../../wp-content/uploads/2025/10/NewExchangePolicy_banner-2048x1144.jpg)](https://www.bondtech.se/2025/10/08/new-currency-exchange-policy/)

NEWS

##### [New Currency Exchange Policy](https://www.bondtech.se/2025/10/08/new-currency-exchange-policy/)

October 8, 2025

[![](../../../../wp-content/uploads/2025/09/Good-Things-Take-Time_Header-2048x1166.jpg)](https://www.bondtech.se/2025/09/26/good-things-take-time/)

Bondtech INDX

##### [Good Things Take Time](https://www.bondtech.se/2025/09/26/good-things-take-time/)

September 26, 2025

[![](../../../../wp-content/uploads/2025/08/Import-Tariffs-and-VAT-Header_v04.jpg)](https://www.bondtech.se/2025/09/02/why-extra-costs-may-apply-to-your-order/)

LEARN

##### [Why Extra Costs May Apply to Your Order](https://www.bondtech.se/2025/09/02/why-extra-costs-may-apply-to-your-order/)

September 2, 2025

[![](../../../../wp-content/uploads/2025/04/INDX_IN_Explained_v04_Logo.jpg)](https://www.bondtech.se/2025/04/25/what-in-means-in-bondtech-indx/)

Bondtech INDX LEARN NEWS

##### [What IN means, in Bondtech INDX](https://www.bondtech.se/2025/04/25/what-in-means-in-bondtech-indx/)

April 25, 2025

We unveil more about the Bondtech INDX. What IN means? It relates to a couple of technologies at the core of the INDX's multi-tool capacity.

[![](../../../../wp-content/uploads/2025/04/INDX_DX_Explained_v09_Logo.jpg)](https://www.bondtech.se/2025/04/04/what-dx-means-in-bondtech-indx/)

Bondtech INDX LEARN NEWS

##### [What DX means, in Bondtech INDX](https://www.bondtech.se/2025/04/04/what-dx-means-in-bondtech-indx/)

April 4, 2025

Today we unveil a bit more about the Bondtech INDX. We explain what the DX means, and what is it all about.

[![](../../../../wp-content/uploads/2024/03/spinningtop2.jpg)](https://www.bondtech.se/2024/10/01/beat-our-design-and-engineering-skills-the-bondtech-ultimate-3d-printed-spinning-top-challenge/)

LEARN

##### [Beat our Design and Engineering skills – The Bondtech Ultimate 3D Printed Spinning Top Challenge!](https://www.bondtech.se/2024/10/01/beat-our-design-and-engineering-skills-the-bondtech-ultimate-3d-printed-spinning-top-challenge/)

October 1, 2024

![](../../../../wp-content/uploads/2021/10/5-SECS-newsletter-1200x1200-1.jpg)

##### **Bondtech Newsletter** : trash it or read it. Just never miss what is important to you.

Join this journey by subscribing to our newsletter and get the latest insights right in your mailbox.

Leave this field empty if you're human:

![](../../../../wp-content/uploads/2021/10/5-SECS-newsletter-1200x1200-1.jpg)

##### **Bondtech Newsletter** : trash it or read it. Just never miss what is important to you.

Join this journey by subscribing to our newsletter and get the latest insights right in your mailbox.

Leave this field empty if you're human:

##### **Bondtech Newsletter** : trash it or read it. Just never miss what is important to you.

Join this journey by subscribing to our newsletter and get the latest insights right in your mailbox.

Leave this field empty if you're human:
