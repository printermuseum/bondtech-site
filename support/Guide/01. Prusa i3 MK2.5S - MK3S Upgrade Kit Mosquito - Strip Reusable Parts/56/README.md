<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://support.bondtech.se/Guide/01.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20Upgrade%20Kit%20Mosquito%20-%20Strip%20Reusable%20Parts/56.html from 2026-12-25. Text and pictures belong to Bondtech AB.

# 01. Prusa i3 MK2.5S / MK3S Upgrade Kit Mosquito - Strip Reusable Parts - Step By Step Guides

# 01. Prusa i3 MK2.5S / MK3S Upgrade Kit Mosquito - Strip Reusable Parts

![01. Prusa i3 MK2.5S / MK3S Upgrade Kit Mosquito - Strip Reusable Parts](../../../pictures/xUCFjNLG4MdF2WWS.jpg)

Difficulty

Moderate

Steps

36

Time Required

03:20:00 - 03:40:00

Sections

1

* [01. Prusa i3 MK2.5S / MK3S Upgrade Kit Mosquito - Strip Reusable Parts](#s533)
  36 steps

Flags

0

* [MK2.5S and MK3S Mosquito](../../../c/MK2.5S_and_MK3S_Mosquito/index.html)

## Introduction

This Guide relates to this Prusa i3 MK2.5S / MK3S Upgrade Kit:

[https://www.bondtech.se/en/product/prusa...](../../../../en/product/prusa-i3-mk3s-extruder-upgrade/index.html "https://www.bondtech.se/en/product/prusa-i3-mk3s-extruder-upgrade/")

This is a co-development work with some awesome guys in the Prusa Community like Chris Warkocki, Grégorie Saunier (Bear Upgrades), Olof Ogland, Erik Bjorgan, Josh Jones, Kyle Wiehe, Marc Evertz, Matt Harrison, Ocie Ward, Sando Bendig, Vecko Kojchevski (Vecko Extruder), and last but not least Steven Mölby that have provided excellent feedback and suggestions of how to develop the "perfect" extruder setup for the Prusa series printer. A lot of work has been spent in this project and we have tried to listen to all the inputs in order to find a solution that can be fitted to a Prusa i3 MK2, MK2S, MK2.5, MK3, and MK3S.

The upgrade is compatible with the following machines:

|  |
| --- |
| Prusa i3 **MK2.5S** |
| Prusa i3 **MK3S** |

The pictures in this guide is captured using a MK3s printer but can be applied to MK2.5S, with the exception of connecting the cables to your board. Please check Prusa's electronics guide on how to connect the cables on your specific board.

### Tools

* [1.5mm Hex Key](../../../Item/M1.5_Hex_Key/index.html)
* [2.5mm Hex Key](../../../Item/M2.5_Hex_Key/index.html)
* [Cutting Pliers](../../../Item/Cutting_Pliers/index.html)

### Parts

No parts specified.

- ## [**Step 1** Download And 3D Print The X-Carriage R2](#s533)

  ![Before stripping down your printer, you can buy here or download and 3D print these models using Black PLA:](../../../pictures/kXsUyOrlFNXHCPKW.jpg) ![Download X-Carriage R2 Rear](../../../pictures/xKjCkhQKyOquFfhw.jpg)

  ![](../../../pictures/kXsUyOrlFNXHCPKW.jpg)

  ![](../../../pictures/xKjCkhQKyOquFfhw.jpg)

  * Before stripping down your printer, you can [buy here](../../../../en/product/x-carriage-kit-for-prusa-i3-mk3s/index.html) or download and 3D print these models using Black PLA:
  * [Download](../../../../downloads/X-Carriage_Rear%28R2%29.stl) X-Carriage R2 Rear
  * **MK3s** users [Download](../../../../downloads/X-Carriage%28R2%29_bondtech_MK3s.stl) this X-Carriage R2 by Bondtech
  * **MK2.5s** users [Download](../../../../downloads/X-carriage%28R2%29_Bondtech_MK2.5s.STL) this X-Carriage R2 by Bondtech
  * If you are using Bear X-Ends or Revised X-Axis...
  * ... [Download](https://www.thingiverse.com/thing:3477926) **this** X-Carriage by Bear Upgrades instead.
  * ... or [Download](https://www.thingiverse.com/thing:3748932) **this** X-Carriage by Vecko Kojchevski instead.
- ## [**Step 2** OPTIONAL: Download And 3D Print The PTFE Cutting Fixture](#s534)

  ![Before stripping down your printer, we recommend you to download and 3D print our PTFE Cutting Fixture.](../../../pictures/n1m1GWH1NHCkD2Ga.jpg)

  * Before stripping down your printer, we recommend you to download and 3D print our PTFE Cutting Fixture.
  * [Download](https://github.com/BondtechAB/Bondtech_Prusa_i3/raw/master/CAD-Files/PTFE-CUTTER_1.0.STL) the PTFE Cutting Fixture
  * **This step is optional.** You can cut the PTFE tube without this fixture, but it's not so easy, and the risks of getting a bad cut are higher.
- ## [**Step 3** Unload Material](#s535)

  ![In the User Interface rotate the Control knob no navigate and press it to select options.](../../../pictures/WoUZ4ipKYLSxfULc.jpg) ![First search and select the option Unload Material](../../../pictures/5tgCpEpwDsUj3RUD.jpg) ![Then select the material you have loaded to initiate unloading.](../../../pictures/DcRtM2kZlkaniXVJ.jpg)

  ![](../../../pictures/WoUZ4ipKYLSxfULc.jpg)

  ![](../../../pictures/5tgCpEpwDsUj3RUD.jpg)

  ![](../../../pictures/DcRtM2kZlkaniXVJ.jpg)

  * In the User Interface rotate the Control knob no navigate and press it to select options.
  * First search and select the option Unload Material
  * Then select the material you have loaded to initiate unloading.
  * After reaching processing temperature pull the filament up and out of the extruder.
  * If you will reuse the heater and thermistor for your Mosquito HotEnd it's recommended to loosen them now as they may get stuck when the heatblock is cooled down. **Turn the printer off or set HotEnd temperature to 0 before preforming this step. The heater will get really hot otherwise.**
  * Make sure the HotEnd have cooled down before you start stripping down the extruder.
- ## [**Step 4** Turn Printer Off](#s536)

  ![On the right hand side of the printer](../../../pictures/WE6U45R1WhXQBFWL.jpg) ![Turn the switch off.](../../../pictures/fRhrqqICGDmnStGo.jpg) ![Disconnect the power cable.](../../../pictures/EIUYv2i1kBa2NLCY.jpg)

  ![](../../../pictures/WE6U45R1WhXQBFWL.jpg)

  ![](../../../pictures/fRhrqqICGDmnStGo.jpg)

  ![](../../../pictures/EIUYv2i1kBa2NLCY.jpg)

  * On the right hand side of the printer
  * Turn the switch off.
  * Disconnect the power cable.
- ## [**Step 5** Open The Control Box](#s537)

  ![On the left hand side of the printer](../../../pictures/YpV2j2OcAElrRdxX.jpg) ![This screw holds the Control Box back door.](../../../pictures/Wro6Jm1WF2ubaPYx.jpg) ![Use the 2.5mm Hex Key to unscrew it.](../../../pictures/I1VCJRUjRRoJXCgT.jpg)

  ![](../../../pictures/YpV2j2OcAElrRdxX.jpg)

  ![](../../../pictures/Wro6Jm1WF2ubaPYx.jpg)

  ![](../../../pictures/I1VCJRUjRRoJXCgT.jpg)

  * On the left hand side of the printer
  * This screw holds the Control Box back door.
  * Use the 2.5mm Hex Key to unscrew it.
  * While you unscrew it, the back cover will open.
  * Remove the screw and open the back door wide.
- ## [**Step 6** Detach Main Cable](#s538)

  ![Unscrew these 2 screws](../../../pictures/KEZfrlJELCvHuZoD.jpg) ![Remove the plastic holder](../../../pictures/CnkB1JSLBoLBFwVC.jpg) ![Put the main cable aside.](../../../pictures/npcxMSJcsjBTXDSL.jpg)

  ![](../../../pictures/KEZfrlJELCvHuZoD.jpg)

  ![](../../../pictures/CnkB1JSLBoLBFwVC.jpg)

  ![](../../../pictures/npcxMSJcsjBTXDSL.jpg)

  * Unscrew these 2 screws
  * Remove the plastic holder
  * Put the main cable aside.
- ## [**Step 7** Release Main Cable](#s539)

  ![In the back of the extruder locate the 3 zip ties holding the main cable](../../../pictures/PxF5C3PRGEVlmGSw.jpg) ![Use cutting pliers to cut the 3 zip ties.](../../../pictures/pMpRYUvIhLGRDYIb.jpg) ![The main cable and sleeve is now released.](../../../pictures/Rk3YklIZQY4V2PhG.jpg)

  ![](../../../pictures/PxF5C3PRGEVlmGSw.jpg)

  ![](../../../pictures/pMpRYUvIhLGRDYIb.jpg)

  ![](../../../pictures/Rk3YklIZQY4V2PhG.jpg)

  * In the back of the extruder locate the 3 zip ties holding the main cable
  * Use cutting pliers to cut the 3 zip ties.
  * The main cable and sleeve is now released.
- ## [**Step 8** Remove Main Cable Sleeve](#s540)

  ![Gently peel the sleeve from the main cable starting near the print head until the other extremity.](../../../pictures/uk2hPkAkNRueQVW5.jpg) ![Gently peel the sleeve from the main cable starting near the print head until the other extremity.](../../../pictures/226Te6Un6pl5HUrU.jpg) ![Gently peel the sleeve from the main cable starting near the print head until the other extremity.](../../../pictures/jIwONBFugoM3Z1qH.jpg)

  ![](../../../pictures/uk2hPkAkNRueQVW5.jpg)

  ![](../../../pictures/226Te6Un6pl5HUrU.jpg)

  ![](../../../pictures/jIwONBFugoM3Z1qH.jpg)

  * Gently peel the sleeve from the main cable starting near the print head until the other extremity.
- ## [**Step 9** Disconnecting Cables From Control Box](#s541)

  ![Locate and unplug from the Control Box the following cables:](../../../pictures/iy2ohDsUOG6G1EaS.jpg) ![Filament sensor cable](../../../pictures/CQgIOATQwQurNOGr.jpg) ![Radial Fan Cable](../../../pictures/u5CEPpvdFxl2KAUD.jpg)

  ![](../../../pictures/iy2ohDsUOG6G1EaS.jpg)

  ![](../../../pictures/CQgIOATQwQurNOGr.jpg)

  ![](../../../pictures/u5CEPpvdFxl2KAUD.jpg)

  * Locate and unplug from the Control Box the following cables:
  * Filament sensor cable
  * Radial Fan Cable
  * Axial fan cable
  * PINDA Z-off set sensor cable
  * Extruder motor cable
  * Isolate them from the others to proceed.
- ## [**Step 10** Remove X-Carriage R2 Rear Plate](#s542)

  ![Unscrew this central screw.](../../../pictures/SZwBuvnYdExuvFgB.jpg) ![To detach the heat block cables holder](../../../pictures/aEqyBRloD6plNfNw.jpg) ![Remove these 4 screws.](../../../pictures/dmDTGA2OYr4E5xdU.jpg)

  ![](../../../pictures/SZwBuvnYdExuvFgB.jpg)

  ![](../../../pictures/aEqyBRloD6plNfNw.jpg)

  ![](../../../pictures/dmDTGA2OYr4E5xdU.jpg)

  * Unscrew this central screw.
  * To detach the heat block cables holder
  * Remove these 4 screws.
  * And detach the rear plate.
- ## [**Step 11** Free Cables From The Rear Plate](#s543)

  ![The rear plate holds the 5 cables detached from the control unit.](../../../pictures/hOTjdhomKy5trYTw.jpg) ![Start by removing the Radial Fan cable](../../../pictures/UKJfrSgPpaUpHw5N.jpg) ![Remove the Axial Fan and Extruder Motor cables in any order.](../../../pictures/mTWekPZ3lqGnc31I.jpg)

  ![](../../../pictures/hOTjdhomKy5trYTw.jpg)

  ![](../../../pictures/UKJfrSgPpaUpHw5N.jpg)

  ![](../../../pictures/mTWekPZ3lqGnc31I.jpg)

  * The rear plate holds the 5 cables detached from the control unit.
  * Start by removing the Radial Fan cable
  * Remove the Axial Fan and Extruder Motor cables in any order.
  * Remove the PINDA cable in second place.
  * Leave the Filament Sensor cable to remove last
  * While removing the cables through the back plate hole, use caution instead of force.
- ## [**Step 12** Remove and Save Screws and Nut from Back Plate](#s544)

  ![After removing the cables from the back plate remove and save the following:](../../../pictures/sFC6WTQxAqNyVDks.jpg)

  * After removing the cables from the back plate remove and save the following:
  * The 4 screws that hold the back plate.
  * The nut embedded in the plate.
  * These screws and nut will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 13** Detach Belt From The Carriage](#s545)

  ![Loosen these 3 screws first.](../../../pictures/epfMRMjSAFPXtE5F.jpg) ![Then loosen the top screw to take tension from the belt.](../../../pictures/CFlqjNXEDr5jGrpk.jpg) ![On the carriage, remove both belt ends, one at a time.](../../../pictures/OsNlyOZtSC1KlVDA.jpg)

  ![](../../../pictures/epfMRMjSAFPXtE5F.jpg)

  ![](../../../pictures/CFlqjNXEDr5jGrpk.jpg)

  ![](../../../pictures/OsNlyOZtSC1KlVDA.jpg)

  * Loosen these 3 screws first.
  * Then loosen the top screw to take tension from the belt.
  * On the carriage, remove both belt ends, one at a time.
  * Take both ends away from the carriage and place them over the build plate.
  * During assembling these belt ends will be reconnected.
- ## [**Step 14** Remove Main Cable Support](#s546)

  ![Remove the 3.0mm filament cord from this carriage hole](../../../pictures/2C2TZOunEm2x1QRw.jpg) ![Hold the carriage and linear guides with one hand.](../../../pictures/Lpo5vlcmXdqApMjy.jpg) ![Pull the cord away from the carriage with the other hand.](../../../pictures/DRZsIySRhTenBJoG.jpg)

  ![](../../../pictures/2C2TZOunEm2x1QRw.jpg)

  ![](../../../pictures/Lpo5vlcmXdqApMjy.jpg)

  ![](../../../pictures/DRZsIySRhTenBJoG.jpg)

  * Remove the 3.0mm filament cord from this carriage hole
  * Hold the carriage and linear guides with one hand.
  * Pull the cord away from the carriage with the other hand.
- ## [**Step 15** Release Extruder From Linear Guides](#s547)

  ![We will now remove the extruder from the linear guides. Hold the extruder with one hand while cutting the zip ties.](../../../pictures/ZTMjEDAFyCruJaTe.jpg) ![Cut and remove one zip tie.](../../../pictures/LYsv6C5uCe6CSihP.jpg) ![Cut and remove the other zip tie.](../../../pictures/UGntcQBqG13624Yd.jpg)

  ![](../../../pictures/ZTMjEDAFyCruJaTe.jpg)

  ![](../../../pictures/LYsv6C5uCe6CSihP.jpg)

  ![](../../../pictures/UGntcQBqG13624Yd.jpg)

  * We will now remove the extruder from the linear guides. Hold the extruder with one hand while cutting the zip ties.
  * Cut and remove one zip tie.
  * Cut and remove the other zip tie.
  * Move the extruder away from the linear guides.
- ## [**Step 16** Disconnect Filament Sensor](#s548)

  ![Remove the Filament Sensor cover by unscrewing this screw.](../../../pictures/SKAcUDfas1AvFE2g.jpg) ![Unplug the Filament Sensor cable and pull it away from the PCB.](../../../pictures/ZXoEVIXKNpIgTTno.jpg) ![Unplug the Filament Sensor cable and pull it away from the PCB.](../../../pictures/oULHg1pCcIrA3JZl.jpg)

  ![](../../../pictures/SKAcUDfas1AvFE2g.jpg)

  ![](../../../pictures/ZXoEVIXKNpIgTTno.jpg)

  ![](../../../pictures/oULHg1pCcIrA3JZl.jpg)

  * Remove the Filament Sensor cover by unscrewing this screw.
  * Unplug the Filament Sensor cable and pull it away from the PCB.
- ## [**Step 17** Remove Filament Sensor PCB](#s549)

  ![This is the filament sensor PCB.](../../../pictures/ogEWBoRxRMXE61O3.jpg) ![Remove this screw first.](../../../pictures/LBYnuvqhoIov4Jne.jpg) ![Then remove the PCB and store it.](../../../pictures/Dgl2DKQdByRCWOqk.jpg)

  ![](../../../pictures/ogEWBoRxRMXE61O3.jpg)

  ![](../../../pictures/LBYnuvqhoIov4Jne.jpg)

  ![](../../../pictures/Dgl2DKQdByRCWOqk.jpg)

  * This is the filament sensor PCB.
  * Remove this screw first.
  * Then remove the PCB and store it.
  * The Filament Sensor PCB and its Set Screw will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 18** Release PINDA Probe](#s550)

  ![Remove this screw to release the PINDA probe.](../../../pictures/ZM3WLHSxVfM1LLNi.jpg) ![Pull the PINDA probe upwards.](../../../pictures/vURDlJj24AyLCpIN.jpg) ![Store the PINDA probe.](../../../pictures/MuOxHZE2WyPIIOJW.jpg)

  ![](../../../pictures/ZM3WLHSxVfM1LLNi.jpg)

  ![](../../../pictures/vURDlJj24AyLCpIN.jpg)

  ![](../../../pictures/MuOxHZE2WyPIIOJW.jpg)

  * Remove this screw to release the PINDA probe.
  * Pull the PINDA probe upwards.
  * Store the PINDA probe.
  * The PINDA probe will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 19** Remove Radial Fan](#s551)

  ![Remove these 2 screws to detach the Radial Fan.](../../../pictures/bvOe1L1EhPbEYNFU.jpg) ![Store the Radial Fan](../../../pictures/MghR6xBC1seqLRV2.jpg)

  ![](../../../pictures/bvOe1L1EhPbEYNFU.jpg)

  ![](../../../pictures/MghR6xBC1seqLRV2.jpg)

  * Remove these 2 screws to detach the Radial Fan.
  * Store the Radial Fan
  * The Radial Fan and cable will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 20** Remove the Axial Fan](#s552)

  ![Remove these 4 screws to detach the Axial Fan.](../../../pictures/5aUlkdkHZVHoZdUd.jpg) ![Store the axial fan.](../../../pictures/tYA6ZpnyTcXkmkPm.jpg)

  ![](../../../pictures/5aUlkdkHZVHoZdUd.jpg)

  ![](../../../pictures/tYA6ZpnyTcXkmkPm.jpg)

  * Remove these 4 screws to detach the Axial Fan.
  * Store the axial fan.
  * The Axial Fan will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 21** Remove Extruder-idler](#s553)

  ![Remove this screw to detach the Extruder-idler.](../../../pictures/dfHXGmfqEitPYONS.jpg) ![The Extruder-idler includes the secondary gear that will be used to assemble the Bondtech MK2.5S / MK3S upgrade.](../../../pictures/LQEEl5lJGHblxPlD.jpg)

  ![](../../../pictures/dfHXGmfqEitPYONS.jpg)

  ![](../../../pictures/LQEEl5lJGHblxPlD.jpg)

  * Remove this screw to detach the Extruder-idler.
  * The Extruder-idler includes the secondary gear that will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 22** Extract Secondary Drive Gear](#s554)

  ![The secondary drive gear is attached to the Idle Door.](../../../pictures/MOkEU4Hd5ANcPpTR.jpg) ![Use the Hex Key to push the gear out of the Idle Door.](../../../pictures/cnmjSkdWBInUdASv.jpg) ![Store the Secondary Drive Gear components.](../../../pictures/tunZ6qChAbClZD5j.jpg)

  ![](../../../pictures/MOkEU4Hd5ANcPpTR.jpg)

  ![](../../../pictures/cnmjSkdWBInUdASv.jpg)

  ![](../../../pictures/tunZ6qChAbClZD5j.jpg)

  * The secondary drive gear is attached to the Idle Door.
  * Use the Hex Key to push the gear out of the Idle Door.
  * Store the Secondary Drive Gear components.
- ## [**Step 23** Assemble Secondary Drive Gear](#s555)

  ![Insert the axis...](../../../pictures/VNxCgeMkcDAhAY3t.jpg) ![inside the ball bearings...](../../../pictures/hGMCX6BjBBPD6GrG.jpg) ![through the gear axis.](../../../pictures/DDJBYSXG5EDPgcSP.jpg)

  ![](../../../pictures/VNxCgeMkcDAhAY3t.jpg)

  ![](../../../pictures/hGMCX6BjBBPD6GrG.jpg)

  ![](../../../pictures/DDJBYSXG5EDPgcSP.jpg)

  * Insert the axis...
  * inside the ball bearings...
  * through the gear axis.
  * Store the Secondary Drive Gear.
  * The Secondary Drive Gear will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 24** Detach Extruder Cable](#s556)

  ![Detach Extruder cable from the housing guide.](../../../pictures/RUGIMXYA6ahWDmHt.jpg) ![Detach Extruder cable from the housing guide.](../../../pictures/mmuEtTNVPcCBRLya.jpg)

  ![](../../../pictures/RUGIMXYA6ahWDmHt.jpg)

  ![](../../../pictures/mmuEtTNVPcCBRLya.jpg)

  * Detach Extruder cable from the housing guide.
- ## [**Step 25** Detach Carriage Mount 1/3](#s557)

  ![Unscrew and remove this screw.](../../../pictures/WiijXFgHhe1SJgDu.jpg) ![Unscrew and remove this screw.](../../../pictures/utI6CQVqvXUDEtXI.jpg)

  ![](../../../pictures/WiijXFgHhe1SJgDu.jpg)

  ![](../../../pictures/utI6CQVqvXUDEtXI.jpg)

  * Unscrew and remove this screw.
- ## [**Step 26** Detach Carriage Mount 2/3](#s558)

  ![To remove the carriage mount we need to loosen up 2 more screws.](../../../pictures/UnBft1HU3WolDkjE.jpg) ![One sitting below the hotend on the left hand side.](../../../pictures/4ZrpP3CxDpvjo2uu.jpg) ![The other sitting below the hotend on the right hand side.](../../../pictures/jlFLskAXPEjAPgY3.jpg)

  ![](../../../pictures/UnBft1HU3WolDkjE.jpg)

  ![](../../../pictures/4ZrpP3CxDpvjo2uu.jpg)

  ![](../../../pictures/jlFLskAXPEjAPgY3.jpg)

  * To remove the carriage mount we need to loosen up 2 more screws.
  * One sitting below the hotend on the left hand side.
  * The other sitting below the hotend on the right hand side.
- ## [**Step 27** Detach Carriage Mount 3/3](#s559)

  ![With the carriage mount facing down, pull the top group up to detach it.](../../../pictures/Y2sCuArgHIc2QDJk.jpg) ![Remove the Filament Sensor cable from the carriage mount](../../../pictures/4AJhUBgXwOa34yxE.jpg) ![Remove the Filament Sensor cable from the carriage mount](../../../pictures/dMeOIcI5fF2lOlBb.jpg)

  ![](../../../pictures/Y2sCuArgHIc2QDJk.jpg)

  ![](../../../pictures/4AJhUBgXwOa34yxE.jpg)

  ![](../../../pictures/dMeOIcI5fF2lOlBb.jpg)

  * With the carriage mount facing down, pull the top group up to detach it.
  * Remove the Filament Sensor cable from the carriage mount
- ## [**Step 28** Store The 4 Square Nuts](#s560)

  ![Embedded in the Carriage Mount there are 4 square nuts that must be removed.](../../../pictures/rLZoGpHggqDRTR3r.jpg) ![Use an Hex Key to push each square nut out of the housing.](../../../pictures/IdDvThsQ6wvgrcsP.jpg) ![Store the square nuts.](../../../pictures/joGQkXDA5OElJJ1y.jpg)

  ![](../../../pictures/rLZoGpHggqDRTR3r.jpg)

  ![](../../../pictures/IdDvThsQ6wvgrcsP.jpg)

  ![](../../../pictures/joGQkXDA5OElJJ1y.jpg)

  * Embedded in the Carriage Mount there are 4 square nuts that must be removed.
  * Use an Hex Key to push each square nut out of the housing.
  * Store the square nuts.
  * The square nuts will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
  * If you buy our [X-Carriage kit](../../../../index.html), you will not need to remove and store these square nuts.
- ## [**Step 29** Ungroup Hotend, Extruder, and Stepper 1/2](#s561)

  ![Unscrew these 2 screws.](../../../pictures/cNq5pJYPcmkYUiNs.jpg) ![Pull the Hotend's front housing upwards.](../../../pictures/dNLASvy2YTTRCiAx.jpg) ![Put it aside.](../../../pictures/35MncYB1r3NPHMGY.jpg)

  ![](../../../pictures/cNq5pJYPcmkYUiNs.jpg)

  ![](../../../pictures/dNLASvy2YTTRCiAx.jpg)

  ![](../../../pictures/35MncYB1r3NPHMGY.jpg)

  * Unscrew these 2 screws.
  * Pull the Hotend's front housing upwards.
  * Put it aside.
- ## [**Step 30** Ungroup Hotend, Extruder, and Stepper 2/2](#s562)

  ![At this stage all elements will come apart. We will later need the following:](../../../pictures/irYkZnX1ptmOFs5F.jpg) ![Hotend and cable;](../../../pictures/KTQGkUoX4jVXUNjA.jpg) ![Main drive gear;](../../../pictures/A45aYAJx4RRRIKYL.jpg)

  ![](../../../pictures/irYkZnX1ptmOFs5F.jpg)

  ![](../../../pictures/KTQGkUoX4jVXUNjA.jpg)

  ![](../../../pictures/A45aYAJx4RRRIKYL.jpg)

  * At this stage all elements will come apart. We will later need the following:
  * Hotend and cable;
  * Main drive gear;
  * 2 magnets;
  * Filament sensor steel ball.
- ## [**Step 31** Remove And Store The Primary Drive Gear](#s563)

  ![Unscrew the set screw on the primary drive gear...](../../../pictures/RlTBCGbHPtWMTVrr.jpg) ![with a Hex Key...](../../../pictures/LPmEotUsZx5LYEw3.jpg) ![To isolate and store the Primary Drive Gear.](../../../pictures/nSTvS6QD4BKtHYRI.jpg)

  ![](../../../pictures/RlTBCGbHPtWMTVrr.jpg)

  ![](../../../pictures/LPmEotUsZx5LYEw3.jpg)

  ![](../../../pictures/nSTvS6QD4BKtHYRI.jpg)

  * Unscrew the set screw on the primary drive gear...
  * with a Hex Key...
  * To isolate and store the Primary Drive Gear.
  * The Primary Drive Gear will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 32** Prepare The Hotend](#s564)

  ![Remove the PTFE tube from the Hotend and store the whole assembly:](../../../pictures/crhHi53VQeZOvgmn.jpg) ![Hotend;](../../../pictures/CCLQXxnL4YNPkhgF.jpg)

  ![](../../../pictures/crhHi53VQeZOvgmn.jpg)

  ![](../../../pictures/CCLQXxnL4YNPkhgF.jpg)

  * Remove the PTFE tube from the Hotend and store the whole assembly:
  * Hotend;
  * Cable;
  * Cable Mount;
  * Cable Mount Screw.
  * The Hotend, Hotend cable, and Hotend cable mount with screw will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
  * If you did not remove the heater and thermistor in **step 3** and will use them in your mosquito hotend, you can remove them now.
- ## [**Step 33** Extract And Store The Steel Ball](#s565)

  ![Remove the Steel Ball housing from the Print Head housing.](../../../pictures/kn2ofP1WHcBRmdtK.jpg) ![Remove and store the Steel Ball.](../../../pictures/NkpOBPLNQ2TMXUDa.jpg)

  ![](../../../pictures/kn2ofP1WHcBRmdtK.jpg)

  ![](../../../pictures/NkpOBPLNQ2TMXUDa.jpg)

  * Remove the Steel Ball housing from the Print Head housing.
  * Remove and store the Steel Ball.
  * The Steel Ball will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 34** Remove And Store The Long Magnet](#s566)

  ![Remove the long magnet...](../../../pictures/O635mMI2iUIjAO2a.jpg) ![by pushing it from the housing using a Hex Key...](../../../pictures/VuCqCLNL4SUA6sRL.jpg)

  ![](../../../pictures/O635mMI2iUIjAO2a.jpg)

  ![](../../../pictures/VuCqCLNL4SUA6sRL.jpg)

  * Remove the long magnet...
  * by pushing it from the housing using a Hex Key...
  * while holding in place the other magnet.
  * Hold the second magnet to avoid attraction and collision of the magnets. THIS MAY BREAK THEM.
  * Both magnets will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 35** Remove And Store The Short Magnet](#s567)

  ![First remove the lever that contains the short magnet.](../../../pictures/QWNJOIGcZLpIYjvq.jpg) ![Then  remove the magnet from the lever.](../../../pictures/bns4n1hotC4YQs6G.jpg) ![Store the short magnet.](../../../pictures/cMDDy2gSFsWIM2Ep.jpg)

  ![](../../../pictures/QWNJOIGcZLpIYjvq.jpg)

  ![](../../../pictures/bns4n1hotC4YQs6G.jpg)

  ![](../../../pictures/cMDDy2gSFsWIM2Ep.jpg)

  * First remove the lever that contains the short magnet.
  * Then remove the magnet from the lever.
  * Store the short magnet.
  * The short magnet will be used to assemble the Bondtech MK2.5S / MK3S upgrade.
- ## [**Step 36** Reusable Parts Summary](#s568)

  ![1x 3.0mm Main Cable Guide; 1x Main Cable Sleeve;](../../../pictures/HwkwURBBJfisfETs.jpg)

  * 1x 3.0mm Main Cable Guide; 1x Main Cable Sleeve;
  * 1x Long Magnet; 1x Short Magnet; 4x square nuts; 1x square nut; 5x M3x10 screw; 1x M3x18 screw;
  * 1x Filament sensor PCB; 1x PCB set screw;
  * 1x Primary Drive Gear; 1x Secondary Drive Gear;
  * 1x Filament Sensor Cable PCB; 1x Steel Ball;
  * 1x PINDA probe with cable;
  * 1x Axial Fan with cable; 1x Radial Fan with cable;
  * 1x Hotend with cable; 1x Hotend cable mount with screw.

Almost done!

Finish Line
