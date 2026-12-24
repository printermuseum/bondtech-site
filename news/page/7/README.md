<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://www.bondtech.se/news/page/7/ from 2026-12-24. Text and pictures belong to Bondtech AB.

# Bondtech's Blog with News, Product launches, Tips and Tricks, and more

**All3DP, the prestigious 3D printing magazine,** presents Bondtech’s DDS for CR-10S as top of the 10 best upgrades for Creality 3D CR-10 S5, in their recent article named “[10 Best Creality CR-10 S5 Upgrades and Mods in 2019](https://all3dp.com/2/best-creality-cr-10-s5-upgrades-and-mods/?utm_source=push)“.

To All3DP, **adding our DDS “is really a great starting point to improve the Creality CR-10 S5’s performance”**.

Check out this [review](https://www.inov3d.net/bondtech-bmg-extruder-review?fbclid=IwAR08tgOzR-GLXIxTsGVGKWPE-h2ui1nOJJdkJwSN_imWNIU-ZewgsDKtxN8) from Inov3D where they put an **BMG™** Extruder on a Tevo Tornado
[![](../../../wp-content/uploads/2019/03/inov3d-logo.png)](https://www.inov3d.net/bondtech-bmg-extruder-review?fbclid=IwAR08tgOzR-GLXIxTsGVGKWPE-h2ui1nOJJdkJwSN_imWNIU-ZewgsDKtxN8)

We have now a design ready that will make it possible to use the new filament sensor that Prusa released with the MK3s with our upgrade for Prusa printers. You will need the new sensor and the parts that came with this. The design can be downloaded from our Github and printed by yourself in about 1 hour.

Link to [Github](https://github.com/BondtechAB/Bondtech_Prusa_i3/tree/master/CAD-Files):

This [video](https://youtu.be/pWN-0C2E-bc) shows how the auto load / unload works:

![](../../../wp-content/uploads/2019/03/IMG_4791.jpg)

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

A lot of the people who visit our website, have a 3D printer extrusion problem. Unreliable extrusion is a universal problem and that is why we made a solution for it.We noticed that there were some problem with the extrusion when we built our own 3D printer, after the patents connected to the FDM technology were released. The extrusion was not reliable and we were not satisfied at all. We began to wonder if there could be a better way to extrude the material and we started to work on a solution. The first extruder we produced worked very well and it solved the extrusion problem due to be able to provide high extrusion force without slipping on the filament.

## Solution for the 3D printer extrusion problem

Filament grinding and slippage is now a thing of the past. Our extruders gives you the markets highest performance, precision and reliability with its Dual Drive gear system. The Quick Release lever makes it easy to change filament. The spring-loaded secondary drive gear adapts to filament variations and optimal pressure and it can be adjusted to match your preferences. The extruders CNC-machined precision drive gears are hardened to withstand wear from abrasive filaments. The super sharp drive gear teeth’s, grips the filament from both sides which gives very high available feeding force to ensure uninterrupted material flow to avoid under extrusions.
> Throughout the duration of my relationship with 3d printing, I have at one point or another experimented with nearly every conceivable type of extruder, working my way from PLA all the way to the most exotic of filament. I’ve gone direct, Bowden, I’ve modded and tinkered and succeeded and failed and then… Then came the Bondtech QR with a [genuine] E3Dv6 hot end. I feel like the perpetual bachelor who, after 20 odd years of failed relationships, has at long last found the one!This extruder might very well be the most effective product I’ve ever purchased, in any category. It just keeps on going, with utter consistency, no matter the filament type. I have watched with utter shock and gratitude as it laid down perfect layers of Flexible, Nylon, wood-filled, carbon-filled, and countless others. Its double-hobbed, geared drive system will just keep going, and your prints will exude quality that you didn’t think possible right off the bed.**-Technology Specialist | Dallas, TX**

**Michael Hackney is one of Bondtech’s customers, who had a problem which were solved by Bondtech’s extruders. He found Bondtech in a 3D printing community. Here is his story:**

“I have been involved with the 3D printing community for over 7 years. I wrote the original assembly guide for the SeeMeCNC H1 3D printer and am a moderator in their forum with well over 250,000 views of my posts. I spend a significant amount of time researching, experimenting and testing new 3D printing technologies-printers, controllers and firmware, extruders, hot ends, etc. My work in understanding the dynamics in E3D Online’s E3D V5 hot end led to them revising their nozzle geometry for the V6 hot end. They gave me attribution on their web site about it.

I own and run The Eclectic Angler and Reel Lines Press. It is a 1 person company and I do all the design, manufacturing, marketing, sales and support. Several years ago I designed the world’s first completely 3D printed fly fishing reel and have been manufacturing and selling these globally. I also make the STL files available for free download so others can print their own reel. [Watch the video](http://www.eclecticangler.com/3d-printed-fly-reels/) on my web site that Field & Stream Magazine made.

I focus on both the mechanical and aesthetic design of my 3D printed objects as you can see here.

##

## My discovery of Bondtech

I had long known that existing extruders caused significant damage to the filament and could not apply enough force to push challenging filaments effectively. I was in the process of purchasing and testing as many extruders as I could find when I discovered Bondtech during these searches. As soon as I saw that it used opposing driven gears to push the filament I KNEW that it was unique and would solve many of the problems I experienced with filament damage and challenging filaments and hot ends. At the same time I was testing a prototype dual extrusion hot end from E3D Online called the Cyclops. This hot end is very challenging as it has two 90° sharp bends in the melt path for each filament. NONE of my other extruders could push filament through it reliably. Again, as soon as I saw the Bondtech extruder I was intrigued that it might actually have the gripping power to push filament through the Cyclops.

I ordered two Bondtech QRs in my first order specifically so I could test this. I was extremely pleased as they worked flawlessly. Attached is a photo graph of a two color print made with the two Bondtech QR extruders and the E3D Cyclops hot end. This is by far the most challenging part I’ve ever made and probably one of the most challenging parts anyone could make! To date, the Bondtech QR is the ONLY extruder that I’ve had 100% success and 100% reliability with and I use them on all 10 of my 3D printers.

![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI1NDAiIGhlaWdodD0iNTQwIiB2aWV3Qm94PSIwIDAgNTQwIDU0MCI+PHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgc3R5bGU9ImZpbGw6I2NmZDRkYjtmaWxsLW9wYWNpdHk6IDAuMTsiLz48L3N2Zz4=)

I frequently recommend bondtech to others. I have a fairly large following in the 3D printing community and many people follow my example and recommendations. I’ve written several posts about Bondtech on my blog and MANY in various forums and groups.

[Installing a Bondtech QR extruder on my Rostock MAX V3](https://sublimelayers.blogspot.com/2016/10/installing-bondtech-qr-extruder-on-my.html)

[My current Rostock Max “ultimate configuration”](https://sublimelayers.blogspot.com/2015/12/my-current-rostock-max-ultimate.html) ”

– Michael Hackney, [Eclectic Angler](http://www.eclecticangler.com/)

Bondtech is launching a new extruder for 3D-printing that combines low weight with high feeding capacity, together with their proven and highly celebrated Dual-Drive technology for maximum performance without grinding and slipping. This new design gives the markets best force to weight ratio, which will give the most responsive and best solution for feeding material with high reliability and performance.

From slippery nylons and soft TPU/TPE filaments to highly rigid and sometimes brittle carbon-filled high-strength materials,The BMG extruder feeds all material with high reliability.The thumbscrew tensioner allows the user to fine-tune the pressure exerted by the drive gears onto the filament. This gives the power to adjust according to the preferences and to optimize for the type of material that will be used.

The extruders from Bondtech are being used worldwide of a daily basis. Martin Bondéus who is the founder of the brand has listen to his customers and made an even better extruder then before and the owners of 3D-printers are more than satisfied with this new design.

*“How did it perform? It’s a Bondtech so it performed flawlessly! In fact, it is the best performing extruder that I have ever used. So much so, it has set me on a mission to eliminate Bowdens from all of my printers.”* **Michael Hackney – The Eclectic Angler, USA**

*“This is hands down one of the best extruders I’ve used. The supplied stepper is the perfect rating for torque and electrical specifications. The 3:1 ratio provides the correct balance of higher torque and finer control, without sacrificing overall speeds such as retraction or maximum feed rate.”* **Vernon Barry, USA**

Bondtech was started by Martin Bondéus in the year of 2014 after that he had been very frustrating at the extruders, when he tried to built his own 3D-printer. They was not that reliable. He began to wonder if there could be a better way to extrude the material.

He searched the internet for information and realized that the problem with unreliable extrusion was universal. He started to work on a solution and the first extruder Martin produced, worked very well and solved the extrusion problem due to be able to provide high extrusion force without slipping on the filament.

[Video](https://www.youtube.com/embed/gUzqtpTxMgY)

Please accept [marketing](javascript:Cookiebot.renew()) cookies to watch this video.

More information [here.](../../../en/product-category/extruders/index.html)

Martin Bondéus is the founder of Bondtech. As a child Martin had a big interest in technology. Besides carpentry he also liked to tinker with cars, mopeds and build radio controlled airplanes.

He studied a four year technical program in school and after a few other jobs, he began working as a production engineer at AGÅ-machines, who manufactures components in steel and metal for example for Volvo Trucks. His interest in CAD started to grow and Martin thought that specially 3D CAD was very fun and exciting.

## Big interest in 3D technology

Martin has worked at several companies where they manufactures products and components with 3D technology. He has worked as a engineer, project manager and he had several senior management positions. He worked as a design engineer and he was chief of the development department at GP Plastics that worked with customers in the packaging field. High cavity stack molds were one of the companies specialties for producing high volume parts as closures and caps.

On Wemo, a company who manufactures robots, Martin worked as production manager and his mission was to improve their production. There, he managed to reduce the delivery time from 9 weeks down to 4 weeks, by re-arranging the way the robots were build by using pre-assembling multiple components into pre-made building blocks. When an order arrived, many components was already assembled and the total time for final assembly drastically reduced.

At Kinnarps Martin worked as a materials expert in polymers and were also head of the Design Centre that were developing products for interior spaces, during this time Martin was also a project manager for one of the new office chairs that were developed.

### From hobby to a business idea

Some of the patents that was connected to the FDM technology, was released for 4 to 5 years ago. That made an explosion on the market and now there are a lot of different machines to buy.

Martin bought a kit to a machine that he built with his son Gustav. The machine was not working as expected and requried extensive rebuilding but at some point Martin felt it was not worth spending more time on that machine, so instead he started to build his very own printer from the ground up, not using kit products. Martin was not totally satisfied. The extrusion was not that reliable, which Martin thought was very frustrating. He began to wonder if there could be a better way to extrude the material. He searched the internet for information and realized that the problem with unreliable extrusion was universal. There was a lot of people with exactly the same problem. So he started to work on a solution. The first extruder Martin produced, worked very well and solved the extrusion problem due to be able to provide high extrusion force without slipping on the filament.

Martin realized that he had found a solution to a problem that he shared with a lot of people and decided to analyze whether there was a market for his extruders. He began developing 25 extruders to begin with. He knew people in a 3D printer group on the Internet, which had the same problems as he did with the extrusion. They became a test group and Martin got their feedback. Many of them were very satisfied, this product solved their problems. They gave Martin a little feedback on improvements. When Martin had made the improvements, he started to sell the extruder and people were very pleased with the result.

### Extruders for a lot of printers

After a while he got some new observations. People thought it was a bit clumsy to shift materials. Martin took out a new version of the extruder, with a QuickRelease button to easily displace the material, if needed. Martin thought that the design of the extruder was a bit too cute, so he took the opportunity to release the new improved version of the extruder with a new design. After this version, he has also developed a few [different extruder models](../../../en/product-category/extruders/index.html), for 1.75 and 3.0 mm and also a right-hand and a left-hand version of theese.

![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI2NjUiIGhlaWdodD0iNDAwIiB2aWV3Qm94PSIwIDAgNjY1IDQwMCI+PHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgc3R5bGU9ImZpbGw6I2NmZDRkYjtmaWxsLW9wYWNpdHk6IDAuMTsiLz48L3N2Zz4=)

Martin have continued to develop customized feeders for a perfect replacement on several of the most popular 3D-printers on the market and are continuing to create feeding solutions for more and more printers in order to help people all over the world solving their extrusion issues. Today Martin have manufactured [extruders for a lot of different printers](../../../en/product-category/extruders/index.html).

Martin is really passionate about using technology, he thinks that the most amazing about technology is how quickly it develops. He is absolutely convinced that there soon will be a printer on every development department throughout Sweden.

Stepper motors natural behavior that it moves in steps instead of a continues motion does generate vibrations that transforms to sound giving it it´s classical sound. In some applications a more quiet operation is needed and we have been working to find a solution for this. On the Ultimaker printers where the extruder is mounted on the back plate the vibrations transfers to the rear panel that will actually amplify the sound generated making it louder. In order to solve this we have developed a new mount that uses a special type of foam material that isolates the motor from the mount itself greatly reducing the sound generated. Our now mount is included in all Ultimaker upgrade kits and is also available as a separate purchase. This mount is 3D printed in a professional industrial SLS printer in very strong nylon and then painted in black color.

![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzMDAiIGhlaWdodD0iMjcwIiB2aWV3Qm94PSIwIDAgMzAwIDI3MCI+PHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgc3R5bGU9ImZpbGw6I2NmZDRkYjtmaWxsLW9wYWNpdHk6IDAuMTsiLz48L3N2Zz4=) ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzMDAiIGhlaWdodD0iMjQ2IiB2aWV3Qm94PSIwIDAgMzAwIDI0NiI+PHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgc3R5bGU9ImZpbGw6I2NmZDRkYjtmaWxsLW9wYWNpdHk6IDAuMTsiLz48L3N2Zz4=)

* [1](https://www.bondtech.se/news/page/1/?v=2b8741a3dcda)
* …
* [4](../4/index.html)
* [5](https://www.bondtech.se/news/page/5/?v=2b8741a3dcda)
* [6](https://www.bondtech.se/news/page/6/?v=2b8741a3dcda)
* 7
