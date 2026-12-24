<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://www.bondtech.se/en/customer-service/troubleshooting/ from 2026-12-24. Text and pictures belong to Bondtech AB.

# Troubleshooting Bondtech extruders and Upgrade Kits setup and operation

![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxOTgwIiBoZWlnaHQ9IjUyMSIgdmlld0JveD0iMCAwIDE5ODAgNTIxIj48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBzdHlsZT0iZmlsbDojY2ZkNGRiO2ZpbGwtb3BhY2l0eTogMC4xOyIvPjwvc3ZnPg==)

# **Troubleshooting**

Choose below the reason why you are searching for help and we'll try our best to help you out. Find here also other simple solutions to small doubts or problems.

## Hi! Is there something we can help you with?

### Is it about something a troubleshooting could help?

* [Extrusion](#tab_extrusion)
* [Stepper Motors](#tab_stepper-motors)
* [Bowden Tube](#tab_bowden-tube)
* [Hotends](#tab_hotends)
* [Filament](#tab_filament)

[Extruder turning in the wrong direction](#accordion-item-extruder-turning-in-the-wrong-direction)

Depending on the orientation of your extruder and if you use the top or bottom port as the output port to your hotend you might need to change the rotation direction of the motor. Also using a gearing ratio will reverse the rotation direction compared to an un geared extruder.

There are two ways of doing this, either by reversing two of the 4 cables to the stepper motor or by doing a change of direction in the firmware.

In order to reverse two cables you can use a sharp tool to lift the little plastic tab on the connector on the cable and gently pull the crimping contact out of the housing.

Remove two cables (for 1 of the coils of the stepper motor) and let them switch place with each other. Please take note of how the two coils are placed in the connector.

#### For Bondtech CR-10 Upgrade Kit (Based on BMG)

Use the following image sent by our friend Tom Quach as guide:

![](../../../wp-content/uploads/2020/02/TomQuachWiringBeforeAfterH.jpg)

#### For Bondtech geared stepper motors

Coil 1 is A-C and Coil 2 is B-D, this is valid for our geared steppers, other stepper motors can have different positions and different connectors, please look at the datasheet for your motor.

[![](../../../wp-content/uploads/2018/09/Connector-300x269.jpg)](../../../wp-content/uploads/2018/09/Connector-300x269.jpg)

[![](../../../wp-content/uploads/2018/09/Coils.png)](../../../wp-content/uploads/2018/09/Coils.png)

[![](../../../wp-content/uploads/2018/09/steppermotor-300x296.png)](../../../wp-content/uploads/2018/09/steppermotor-300x296.png)

#### For the 25m Pancake stepper motor

Our 25 mm pancake motor uses another configuration of the connection as shown below.

On this motor the middle wires is swapped when compared to the 40 mm Geared Nema 17 motor.

Coil 1 is between PIN1 and PIN3, Coil 2 between pin 4 and 6.

[![](../../../wp-content/uploads/2020/01/23mmPancake01.png)](../../../wp-content/uploads/2020/01/23mmPancake01.png)

[![](../../../wp-content/uploads/2020/01/23mmPancake02.png)](../../../wp-content/uploads/2020/01/23mmPancake02.png)

[![](../../../wp-content/uploads/2020/01/23mmPancake03.png)](../../../wp-content/uploads/2020/01/23mmPancake03.png)

#### Revert direction using the firmware

You can also change the setting in the firmware, the below picture shows the file Configuration.h in the Marlin Firmware for Ultimaker, to change the rotation direction edit the appropriate line from TRUE to FALSE or the other way round.

![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/marlin-768x148-1-380x73-1.jpg?lossy=0&strip=1&webp=1)

The picture below shows the configuration file for Smoothieboard. Change the direction by adding a ! after the 0.22 on the line highlighted below.

![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/Smoothie-1024x152-300x45.png?lossy=0&strip=1&webp=1)

[Retract distance too long](#accordion-item-retract-distance-too-long)

If the material gets pulled up in the heat-break during retractions there is a risk that molten material get stuck in the heat-break. Make sure that you are not using longer retracts than necessary.

Click the button below to read an interesting guide on retractions.

[Click here to visit 'Musings on retractions'](http://www.sublimelayers.com/2016/10/some-musings-on-retracts.html)

[Extrusion rate set too high](#accordion-item-extrusion-rate-set-too-high)

The volumetric extrusion rate is a combination of layer height, extrusion width and speed. If this combination of values give too a high volume / second the hotend does not have the capacity to melt the filament at the needed rate, this means that the extruder tries to push semi-molten plastic out of the nozzle orifice and this will also lead to too high extrusion force.

[Direct Drive applications](#accordion-item-direct-drive-applications)

When the QR extruder is used in a direct drive application (Hotend is placed into the extruder and the whole unit is placed on the printhead) it is important to use a piece of PTFE tube connecting the hotend with the extruder, if the PTFE is not used there is a free space in the extruder where the filament can buckle and create jams.

The length of the 4/2 mm PTFE tube on the 1.75 mm QR must be 31 mm.

For the 2.85/3.0 mm QR a PTFE tube 6/4 mm with the length of 2.5 mm must be used.

The PTFE tube is highlighted in blue color.

[![](../../../wp-content/uploads/2018/09/QR-1.75-Direct-252x300.png)

X-section of QR 1.75](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/QR-1.75-Direct-252x300.jpg?lossy=0&strip=1&webp=1 "X-section of QR 1.75")

[![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxIiBoZWlnaHQ9IjEiIHZpZXdCb3g9IjAgMCAxIDEiPjxyZWN0IHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiIHN0eWxlPSJmaWxsOiNjZmQ0ZGI7ZmlsbC1vcGFjaXR5OiAwLjE7Ii8+PC9zdmc+)](../../../wp-content/uploads/2020/01/filler.png)

[![](../../../wp-content/uploads/2018/09/QR-3.0-Bowden-adapter-264x300.png)

X-section of QR 2.85/3.00](../../../wp-content/uploads/2018/09/QR-3.0-Bowden-adapter-264x300.png "X-section of QR 2.85/3.00")

To learn how to setup a E3D V6 hotend on a BMG check [this guide](https://support.bondtech.se/Guide/BMG+-+How+To+Attach+a+V6+Hotend/61 "How to attach a V6 hotend on the BMG extruder").

To learn how to setup a Mosquito hotend on a BMG check [this guide](https://support.bondtech.se/Guide/BMG-M+-+How+To+Attach+a+Mosquito+Hotend/62 "How to attach a V6 hotend on the BMG extruder").

[Cable connectors](#accordion-item-cable-connectors)

Different controller board uses different connectors for the cables to the steppermotors. We currently have 3 different options of cables. Our standard is the PC2510 connector but we also supply cables with JST-XH4 and the Dupont connector. Outside dimensions of the connectors are presented below. Further options of different types of connectors are available as customized products, please contact us if you have a need for any special connector.

![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/Cable_Connectors-380x196-1.jpg?lossy=0&strip=1&webp=1)

[Stepper motors - Supply voltage](#accordion-item-stepper-motors---supply-voltage)

Stepper motors are normally driven in a constant current mode by the stepper driver and since the torque a motor provides is proportional to the current all the way up to the motor’s cornering speed the supply voltage controls at what speed the cornering speed happens. With higher supply voltage the motor can be run at higher speeds than with a lower voltage; this is the reason for why we recommend to use a 24V PSU on your printer. Below image is from a very nice write-up by GeckoDrives you can check by clicking this button.

[Click to visit Gecko drive](http://www.geckodrive.com/support/step-motor-basics.html)

![](../../../wp-content/uploads/2018/09/Torqe-VS-Voltage.png)

[Electric current settings](#accordion-item-electric-current-settings)

The geared Nema 17 motor that is used in our QR Extruders are rated for 1200 mA (1.2A), at this current the motor will reach about 50 degrees in continues printing, when using PLA that get soft at about this temperature we recommend to lower the current for the motor to keep it cooler. The following table shows the temperature of the motor in continuous mode at each current setting.

|  |  |  |  |
| --- | --- | --- | --- |
|  | **Current setting** | **Motor temperature** |  |
|  | 1200 mA | 50°C |  |
|  | 1100 mA | 47°C |  |
|  | 1000 mA | 45°C |  |
|  | 900 mA | 39°C |  |
|  | 800 mA | 37°C |  |
|  | 700 mA | 34°C |  |

As your slicing parameters, nozzle diameter, temperature and polymer type all affects your extrusion pressure you will need to use a setting that works best for you. Also one option is to attach a heat sink to the back of the motor to increase the heat dissipation to lower the temperature.

Depending of your printer and your controller different methods are used to set the correct current. Stepper drivers that have an adjustable potentiometer are adjusted measuring a Reference voltage that corresponds to the current used. Check the procedure in the following video.

[Video](https://www.youtube.com/embed/GNfKZ7o_7PI)

Please accept [marketing](javascript:Cookiebot.renew()) cookies to watch this video.

Stepper drivers that are using a digipot can adjust the value by sending a G-code. If your system uses a digipot you normally adjust the current for the motor sending M907 Exxxx where xxxx is the current in Milliamps. So to set the current to 1000 mA for the extruder motor send M907 E1000.

In Ultimaker you can adjust the current for the motor from the LCD-panel directly.

You can of course insert M907 Exxx to the start section of G-codes in your slicer program.

[Bowden tube gets pushed out during printing](#accordion-item-bowden-tube-gets-pushed-out-during-printing)

Our bowden couplings can withstand a force of 14 kg for the 4 mm push-fit connector and 22 kg for the 6mm push-fit connector under ideal conditions. If your bowden tube keeps getting pushed out it is not a problem with the extruder, the root cause of the problem originates from another source. Below we have listed the most common probable causes. It can originate from one of them or be a combination of several problems.

[Important to know if the tube have been pushed out.](#accordion-item-important-to-know-if-the-tube-have-been-pushed-out.)

**Very IMPORTANT!**
If the bowden tubes have been pushed out, you will need to cut off approximately 10 mm in order for the steel teeth of the bowden coupler to bite into a fresh PTFE surface. As the tube get damaged after repeated pushouts, failing to refresh the bite area will invariably result in more pushouts.

![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/Damagaged-PTFE-tube-300x171-150x86.jpg?lossy=0&strip=1&webp=1)

[Bowden tube not properly inserted](#accordion-item-bowden-tube-not-properly-inserted)

If there is a movement during retractions the teeth in the coupler will eat itself into the PTFE and this will lead to a pushout sooner or later.

We recommend that the following procedure is performed when connecting the PTFE tube:

1. Remove the bowden clip.
2. Grab the black collar with your nails.
3. Pull the black collar upwards when at the same time push the PTFE tube hard into the extruder, make sure the PTFE tube is all the way into the housing.
4. Try to jerk the PTFE tube out and in, if there is any movement repeat step 3.
5. Place the bowden clip under the black collar.

[Bowden tube diameter](#accordion-item-bowden-tube-diameter)

For our 1.75 mm extruders the PTFE tube must not be smaller than 4.0 mm, imperial size 5/32″ is 3.96 mm nominal so it is too small in order to have an optimal grip in the push-fit.

With our extruders for 2.85/3.0 mm filament we recommend to use our PTFE tube that is 6.4 mm outside diameter and 3.18 mm inside diameter (1/4″x1/8″), this will give maximum gripping force of the tube and as an added bonus it will also reduce the hysteresis effect during retractions that will make it possible to use shorter retractions distances.

> **Tip!** If your diameter is slightly too small you can use a lighter to heat up the end of the PTFE tube until it gets clear and then let it cool off, due to the memory effect from the extrusion process the diameter will increase some tens of a millimeter and will improve the grip. **Make sure to do this in a well ventilated area since the fumes from PTFE are toxic.**

[Bowden tube not fully inserted](#accordion-item-bowden-tube-not-fully-inserted)

If the bowden tube is not fully inserted into the housing it can move that can lead to that the bowden gets pushed out, make sure the PTFE is seated all the way into the housing.

[Bowden clip is not used](#accordion-item-bowden-clip-is-not-used)

If the bowden clip is not used the bowden tube will move during retractions, this can give the bowden enough momentum to break out of the bowden connector. It is also bad for your retractions since a part of the retraction distance gets eaten up of the movement of the bowden tube. If you do not have any bowden clips you can download the STL models from [this page](../../../customer-service/faq/index.html#tab_stl-models).

![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/Bowdenclip-300x192-150x96.jpg?lossy=0&strip=1&webp=1)

Bowden clip for 4mm push-fit

[Bowden Adapters](#accordion-item-bowden-adapters)

Our bowden adapters will let you connect a bowden tube to the bottom of the extruder, this way you can use the bottom port as the output port. When using it as an output port it is important to make sure that the PTFE tube extends through the bowden adapter as it otherwise will be a free space where the filament can buckle and create jams.

The PTFE tubes are highlighted in blue color in the images below.

[![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/QR-Filamentguide-1.75-269x300-135x150.png?lossy=0&strip=1&webp=1)

X-section of QR 1.75](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/QR-Filamentguide-1.75-269x300.jpg?lossy=0&strip=1&webp=1 "X-section of QR 1.75")

[![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxIiBoZWlnaHQ9IjEiIHZpZXdCb3g9IjAgMCAxIDEiPjxyZWN0IHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiIHN0eWxlPSJmaWxsOiNjZmQ0ZGI7ZmlsbC1vcGFjaXR5OiAwLjE7Ii8+PC9zdmc+)](../../../wp-content/uploads/2020/01/filler.png)

[![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/QR-Filamentguide-3.0-250x300-125x150-1.jpg?lossy=0&strip=1&webp=1)

X-section of QR 2.85/3.00](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/QR-Filamentguide-3.0-250x300.jpg?lossy=0&strip=1&webp=1 "X-section of QR 2.85/3.00")

[Heat-creep](#accordion-item-heat-creep)

Heat-creep is one of the most common causes for extrusion related problems.

In order to reduce the risk for this check the following:

* Make sure the cooling fan for the heat-sink is mounted in the correct orientation (blowing towards the heat-sink).
* Make sure the fan blows with full power and is not obstructed.
* Adding thermal paste to the heat-break where it screws into the heat-sink will improve thermal conductivity and can make a big difference.
* PLA is sensitive for heat-creep, do not print PLA in a sealed chamber.
* Has the surrounding temp increased? This is a common problem during hot summers.

[Nozzle Temperature](#accordion-item-nozzle-temperature)

Different materials uses different temperature settings, lower extrusion temperature equals higher extrusion force and if the temperature is too low you risk pushing the bowden tube out of the coupling.

[Nozzle clogged due to dirt particles](#accordion-item-nozzle-clogged-due-to-dirt-particles)

If dirt particles enters the hot-end there is a risk of getting the nozzle clogged if the particle size is in the range of nozzle diameter, smaller nozzles equals higher risk since smaller particles will block the nozzle. A good solution for this is to use a filament filter (a small sponge that the filament goes through and that cleans the filament before the hot-end. Here is a good design from Creative Tools:

[![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/Filament_filter-300x224-150x112.jpg?lossy=0&strip=1&webp=1)](http://www.thingiverse.com/thing:492067)

[Nozzle too close to build surface](#accordion-item-nozzle-too-close-to-build-surface)

If the nozzle is too close to the build surface the extrusion pressure also goes up creating high extrusion forces. Bondtech Extruders can supply about twice the extrusion force when compared to other extruders but at some point it will of course reach the maximum holding force of the bowden connector.

![](https://b1394146.assetcdn.net/1394146/wp-content/uploads/2018/09/Nozzle_too_close-300x248-150x124.jpg?lossy=0&strip=1&webp=1)

[Hot-end cooling fan](#accordion-item-hot-end-cooling-fan)

If the cooling fan for the hot-end is not cooling the cold section of the hot-end correctly it will lead to heat creep, this will make the filament soft where it shall be hard and stiff and this will lead to problems with too high extrusion force. Make sure that there is nothing that is obstructing the flow of the fan, make also sure it is running at correct speed and also make sure it blows in the correct direction towards the heat sink, not from the heat sink.

[Thermistor/Thermocouple](#accordion-item-thermistor/thermocouple)

It is essential that the thermistor has a good contact with the heating block of the hotend. If not it will not report the correct temperature. This in turn might cause an over temperature that leads to heat-creap (heat travels up to the cold section and makes the filament soft and this results in a clog of the nozzle that creates very high extrusion pressure.

[Filament grinding](#accordion-item-filament-grinding)

If one section of the filament has a bigger diameter than the normal it can happen that the filament gets jammed in the filament path inside the extruder.

Our extruder for 1.75 mm filament has a filament channel of Ø2.0 mm. The extruder for 2.85/3.0 mm filament has a filament channel of Ø3.5 mm.

If the filament is thicker than the filament channel, it will get jammed and the gears will grind it since the filament is wider than the channel.

This problem was more common in the past but because filament manufacturers have better tolerances and higher quality now, it is no longer a very common problem.

### Do you have a doubt we can answer to?

* [0 Start](#tab_0-start)
* [1 Upgrade 3D Printer](#tab_1-upgrade-3d-printer)
* [2 Upgrade Choices](#tab_2-upgrade-choices)
* [3 Compatible Upgrades](#tab_3-compatible-upgrades)
* [4 Ask For Info On Products](#tab_4-ask-for-info-on-products)
* [5 Get STL or STEP file](#tab_5-get-stl-or-step-file)
* [6 Ask About Orders](#tab_6-ask-about-orders)
* [7 Install Upgrade](#tab_7-install-upgrade)
* [8 Share Results](#tab_8-share-results)
* [9 Recommend Bondtech](#tab_9-recommend-bondtech)
* [10 Upgrade Not Working](#tab_10-upgrade-not-working)
* [11 Repair Upgrade](#tab_11-repair-upgrade)
* [12 Ask For Technical Support](#tab_12-ask-for-technical-support)

### Support Themes Index

[xml version="1.0" encoding="iso-8859-1"?

##### 1 Should I upgrade my 3D printer?](../../../customer-service/index.html#tab_1-upgrade-3d-printer)

[![](../../../wp-content/uploads/2020/02/vectorstock_21139272_7.png)

##### 2 What upgrade choices do I have?](../../../customer-service/index.html#tab_2-upgrade-choices)

[![](../../../wp-content/uploads/2020/01/vectorstock_24179300_03.png)

##### 3 Any upgrades compatible with my 3D printer?](../../../customer-service/index.html#tab_3-compatible-upgrades)

[![](../../../wp-content/uploads/2020/02/vectorstock_21138301_3.png)

##### 4 Where to ask about a Bondtech product?](../../../customer-service/index.html#tab_4-ask-for-info-on-products)

[![](../../../wp-content/uploads/2020/02/vectorstock_24179300_4.png)

##### 5 Can you supply me a STEP or STL file?](../../../customer-service/index.html#tab_5-get-stl-or-step-file)

[![](../../../wp-content/uploads/2020/02/vectorstock_21139272_7.png)

##### 6 Questions, instructions or issues with your order?](../../../customer-service/index.html#tab_6-ask-about-orders)

[![](../../../wp-content/uploads/2020/02/vectorstock_21139272_06.png)

##### 7 How do I install my Bondtech upgrade?](../../../customer-service/index.html#tab_7-install-upgrade)

[![](../../../wp-content/uploads/2020/01/vectorstock_24179300_02.png)

##### 8 How can I share stuff I made with Bondtech hardware?](../../../customer-service/index.html#tab_8-share-results)

[![](../../../wp-content/uploads/2020/02/Select-Bondtech-512.png)

##### 9 How can I recommend Bondtech?](../../../customer-service/index.html#tab_9-recommend-bondtech)

[![](../../../wp-content/uploads/2020/01/vectorstock_24179300_01.png)

##### 10 Why is my Bondtech not working properly?](../../../customer-service/index.html#tab_10-upgrade-not-working)

[![](../../../wp-content/uploads/2020/02/vectorstock_16479835_1.png)

##### 11 How can I repair my Bondtech?](../../../customer-service/index.html#tab_11-repair-upgrade)

[![](../../../wp-content/uploads/2020/02/vectorstock_21138301_1.png)

##### 12 Where can I ask for technical support?](../../../customer-service/index.html#tab_12-ask-for-technical-support)

#### You can also explore the following resources:

[How To Prevent Issues](https://www.bondtech.se/en/knowledge-base/simple-measures-to-prevent-3d-printing-issues/)

[Knowledge Base](https://www.bondtech.se/en/knowledge-base/)

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

xml version="1.0" encoding="iso-8859-1"?

##### Should I upgrade my 3D printer?

For filament extrusion 3D printers, the feeder/extruder is the heart that pumps plastic throughout the filament path down to the nozzle. It’s one of the most critical sub-systems in each 3D printer and the most responsible for the success or failure of print jobs.

![](../../../wp-content/uploads/2020/02/vectorstock_21150104_2.png)

#### YES to:

increase printing reliability;
improve surface quality;
enable more materials;
print faster.

.

#### YES if:

you have the needed technical skills;
you can make the investment.

![](../../../wp-content/uploads/2020/02/vectorstock_21150104_3.png)

#### NO if:

current reliability is acceptable;
current surface quality is enough;
current materials are enough;
current print speed is OK.

.

#### NO if:

you don’t have the technical skills;
you’ll struggle after making the investment.

### Here is some more detailed information on our 3D printer upgrades

Bondtech designs, manufactures and sells feeders (units that feed filament to the print head) and upgrade kits (sets that improve the filament feeding and material extrusion) that users, makers and manufacturers use to improve their printers. Our products allow you to print better, faster and with unparalleled success rate. Bondtech represents reliability and performance.

Installing our hardware brings many advantages, but also comes with some costs. Deciding on adding our upgrades or not, is a personal choice that depends on personal circumstances. Think about where you stand presently, and what you want to achieve. Then ask yourself if you are willing to go through the Cons to get all the Pros.

##### Upgrading your 3D printer with Bondtech

**Pros:**

* Additional push force with lower filament tearing and deformation;
  + more reliable extrusion;
  + ability to print faster.
* Increased resolution up to 492 steps per mm;
  + more precise extrusion;
  + improves print quality.
* Smaller form factor with less moving weight;
  + more flexible to install;
  + reduced vibration that allow for better part quality.
* High quality parts and build;
* The printer gains in value and the filament drops in cost (less fails make it cheaper).

**Cons:**

* There is a premium to pay for our products;
  + High quality has a cost;
  + some original parts are replaced and discarded.
* It requires more know-how and technical expertise;
  + to disassemble the original feeding/extrusion system;
  + to install the Bondtech hardware;
  + to make the necessary firmware adjustments.
* Adding or replacing hardware requires firmware adjustments.

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/vectorstock_21139272_7.png)

##### What upgrade choices do I have?

Bondtech has many extrusion upgrade choices.
When considering to use our products you must identify what you currently use – material and extrusion type – and decide what type of upgrade you want to adopt. **We have available options for the following cases:**

> **Filament Size**
> 1.75mm
> 2.85mm (or 3.00mm)

> **Setup Type**
> Direct Drive
> Bowden

> **Upgrade Type**
> Drive Gears
> Standalone Extruders
> Upgrade Kits

**About Filament sizes**

When considering to upgrade your 3D printer with Bondtech technology, be aware that we have solutions to extrude **filament** of the following diameters:

> * 1.75mm;
> * 2.85mm;
> * or 3.00mm thickness.

**Bondtech products are not suitable to use with 3D printers that use other kinds of raw materials like thicker filament, pastes, pellets, rods, powder, or resins.**

**About setup types**

There are two main types of extrusion systems that depend on how the extruder is mounted on your 3D printer. Bondtech provides solutions to be used with both.

> **Bowden systems** have the extruder on a fixed position, usually attached to the chassis of the printer, and the filament is pulled from the spool and pushed through a tube (bowden tube) down to the print head, where it is extruded.

Thicker filaments are most commonly used with Bowden. Because it requires more push force, due to the friction inside the tube, it usually uses stronger motors. There are some limits regarding too abrasive materials, as they can damage the interior of the bowden tube. The weight of the extruder and stepper is not a problem, because it does not taxes the print head movement.

> **Direct Drive systems** have the extruder attached to the hotend on a moving position

This type is most commonly used with thinner or flexible filaments. Light stepper motors are used to lower the weight load on the axial movement.

**About upgrade types**

Our company is specialized on providing extrusion upgrade technology. We supply multiple OEMs, that manufacture 3d printers with wide world recognized brands; many more Makers, that create and manufacture their own 3D printers; and even more consumers and companies that want to upgrade the reliability and performance of their of-the-shelf 3D printers.

> **Dual Drive Gears** are the core component of our extrusion technology. They embrace the filament from two opposite sides and push it through the filament path. The Bondtech Dual Drive gears do this without grinding, slipping, or changing the shape of the filament.

> **Standalone Extruders** are our standard units (eg. BMG, QR, DDG, …) that can be used in both setups, and are not brand or model dependent. They can be adapted to many printers in many different ways.

> **Upgrade Kits** are sets of components aimed to upgrade a specific 3D printer model or 3d printer type. The upgrade kits include extruders and mounting parts, and may include additional components like hotends, cables, or others.

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/01/vectorstock_24179300_03.png)

##### Any upgrades compatible with my 3D printer?

Bondtech supplies standard extruders that can be adapted to many printer models, and also dedicated extrusion upgrade kits that are designed to fit a specific model or group of similar models. In the list below you can check what choices of Bondtech Upgrade Kits we offer you to install in specific 3D printer models.

### Compatibility Table

[BCN3D](#accordion-item-bcn3d)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | BCN3D Sigma R16  BCN3D Sigma R17 | [EXT-SIGMA-3.0](../../../product/bcn3d-sigma/index.html "BCN3D Sigma Kit") | includes QR | 492.45 | 2.85mm | Bowden |

[Creality](#accordion-item-creality)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Creality Ender 3  Creality Ender 3 Pro  Creality CR-10  Creality CR-10S  Creality CR-10 S4  Creality CR-10 S5  Creality CR-10S Pro  Creality CR-10 V2 | [EXT-KIT-48](../../../product/creality-cr-10-kit/index.html "Creality3D CR-10/Ender3 Upgrade Kit") | includes BMG | 415 | 1.75mm | Bowden |
|  | Creality Cr-10S  Creality CR-10 S4  Creality CR-10 S5 | [EXT-KIT-49](../../../product/creality-cr-10s-kit/index.html "Creality3D CR-10S Kit") | includes BMG | 415 | 1.75mm | Bowden |
|  | Creality Ender 3  Creality Ender 3 Pro  Creality CR-10  Creality CR-10S  Creality CR-10 S4  Creality CR-10 S5  Creality CR-10S Pro  Creality CR-10 V2 | [EXT-KIT-50](../../../product/creality-extruder-kit/index.html "Creality3D CR-10/Ender3 Kit Without Mount") | includes BMG | 415 | 1.75mm | Bowden |
||  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
|  | Creality CR-10S Pro | [EXT-KIT-72](../../../product/creality-cr-10s-pro-extruder-kit/index.html "Creality3D CR-10S PRO Extruder Kit") | includes BMG | 415 | 1.75mm | Bowden |
|  | Creality CR-10 V2 | [EXT-KIT-75](../../../product/creality3d-cr-10-v2-extruder-kit/index.html "Creality3D CR-10 V2 Extruder Kit") | includes BMG | 415 | 1.75mm | Bowden |

[Flashforge](#accordion-item-flashforge)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Flashforge Creator Pro 2016 | [EXT-MKB-5](../../../product/flashforge-pro-2016-kit/index.html "Flashforge Creator Pro 2016 Kit") | custom | 140 | 1.75mm | Direct Drive |

[Makerbot](#accordion-item-makerbot)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Makerbot Replicator 2x | [EXT-MKB-1](../../../product/makerbot-replicator-2x-kit/index.html "Visit Makerbot Replicator 2x Kit") | custom | 140 | 1.75mm | Direct Drive |
|  | Makerbot Replicator 2 | [EXT-MKB-4](../../../product/makerbot-replicator-2-kit/index.html "Visit Makerbot Replicator 2 single kit") | custom | 140 | 1.75mm | Direct Drive |

[Prusa](#accordion-item-prusa)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Prusa i3 MK2  Prusa i3 MK2S | [EXT-KIT-62](../../../product/prusa-i3-mk2-mk2s-extruder-upgrade/index.html "Prusa I3 MK2/MK2S extruder upgrade") | BMG type | 415 | 1.75mm | Direct Drive |
|  | Prusa i3 MK2.5  Prusa i3 MK3 | [EXT-KIT-63](../../../product/prusa-i3-mk2-5-mk3-extruder-upgrade/index.html "Prusa I3 MK2.5-MK3 Extruder upgrade") | BMG type | 415 | 1.75mm | Direct Drive |
|  | Prusa i3 MK2.5S  Prusa i3 MK3S | [EXT-KIT-68](../../../product/prusa-i3-mk3s-extruder-upgrade/index.html "Prusa I3 MK2.5S / MK3S Extruder upgrade") | BMG type | 415 | 1.75mm | Direct Drive |
|  | Prusa i3 MK2.5S  Prusa i3 MK3S | [EXT-KIT-69](../../../product/prusa-i3-mk3s-mosquito-extruder-upgrade/index.html "Prusa i3 MK3S / MK2.5S Mosquito") | BMG type | 415 | 1.75mm | Direct Drive |

[Raise3D](#accordion-item-raise3d)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Raise3D N1  Raise3D N2  Raise3D N2+ | [EXT-KIT-38](../../../product/raise3d-dualdirect/index.html "Raise3D DualDirect") | includes DualDirect | 415 | 1.75mm | Direct Drive |
|  | Raise3D N1  Raise3D N2  Raise3D N2+ | [EXT-KIT-53](../../../product/raise3d-singledirect/index.html "Raise3D Singledirect") | includes SingleDirect | 415 | 1.75mm | Direct Drive |

[Tevo](#accordion-item-tevo)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Tevo Tornado | [EXT-KIT-48](../../../product/creality-cr-10-kit/index.html "Creality3D CR-10/Ender3 Upgrade Kit") | includes BMG | 415 | 1.75mm | Bowden |
|  | Tevo Tornado | [EXT-KIT-50](../../../product/creality-extruder-kit/index.html "Creality3D CR-10/Ender3 Kit Without Mount") | includes BMG | 415 | 1.75mm | Bowden |

[Ultimaker](#accordion-item-ultimaker)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Ultimaker 2 Go  Ultimaker 2 Ultimaker 2 Extended  Ultimaker 2+  Ultimaker 2 Extended + | [EXT\_UM2](../../../product/qr-ultimaker-2-kit/index.html "QR Ultimaker 2 Kit") | includes QR | 492.45 | 2.85mm | Bowden |
|  | Ultimaker 3  Ultimaker 3 Extended | [EXT\_UM3](../../../product/qr-ultimaker-3-kit/index.html "QR Ultimaker 3 Kit") | includes QR | 492.45 | 2.85mm | Bowden |
|  | Ultimaker 2+  Ultimaker 2 Extended | [EXT-KIT-41](../../../product/ddg-extruder/index.html "DDG for Ultimaker 2+ and 3") | includes DDG | 311 | 2.85mm | Bowden |
|  | Ultimaker 3  Ultimaker 3 Extended | [EXT-KIT-43](../../../product/ddg-extruder/index.html "DDG for Ultimaker 2+ and 3") | includes DDG | 311 | 2.85mm | Bowden |

[Wanhao](#accordion-item-wanhao)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Wanhao i3 | [EXT-KIT-24](../../../product/wanhao-i3-extruder/index.html "Wanhao i3 Kit") | — | 140 | 1.75mm | Direct Drive |
|  | Wanhao Duplicator 6  Monoprice Duplicator 6 | [EXT-KIT-39](../../../product/wanhao-d6-kit/index.html "Wanhao D6 Kit") | BMG type | 415 | 1.75mm | Direct Drive |
|  | Wanhao D9 | [EXT-KIT-59](../../../product/wanhao-d9-kit/index.html "Wanhao D9 Kit") | BMG type | 415 | 1.75mm | Direct Drive |

[Zaribo](#accordion-item-zaribo)

| > | Model | Upgrade Kit | Base | E-steps | Filament ⦰ | Type |
| --- | --- | --- | --- | --- | --- | --- |
|  | Zaribo 220 MK2  Zaribo 320 MK2 | [EXT-KIT-62](../../../product/prusa-i3-mk2-mk2s-extruder-upgrade/index.html "Prusa I3 MK2/MK2S extruder upgrade") | BMG type | 415 | 1.75mm | Direct Drive |
|  | Zaribo 220 MK2.5  Zaribo 320 MK2.5 | [EXT-KIT-63](../../../product/prusa-i3-mk2-5-mk3-extruder-upgrade/index.html "Prusa I3 MK2.5-MK3 Extruder upgrade") | BMG type | 415 | 1.75mm | Direct Drive |
|  | Zaribo 220 MK2.5  Zaribo 320 MK2.5  Zaribo 220 MK3  Zaribo 320 MK3 | [EXT-KIT-68](../../../product/prusa-i3-mk3s-extruder-upgrade/index.html "Prusa I3 MK2.5S / MK3S Extruder upgrade") | BMG type | 415 | 1.75mm | Direct Drive |
|  | Zaribo 220 MK3S  Zaribo 320 MK3S  Zaribo 420 MK3S | [EXT-KIT-69](../../../product/prusa-i3-mk3s-mosquito-extruder-upgrade/index.html "Prusa i3 MK3S / MK2.5S Mosquito") | BMG type | 415 | 1.75mm | Direct Drive |

We cannot guarantee that our Bondtech Upgrade Kits can be used on models not included in this list.

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/vectorstock_21138301_3.png)

##### Where to ask about a Bondtech product?

To ask us for information about a Bondtech product, or other Bondtech related questions before you buy, please use the Pre-Sales Related Questions form and fill-in the requested information.

> **This is a form for Bondtech visitors and customers.**
> Please supply accurate information to ensure our support is performed in an expedite way.
> Incorrect info, or not related with products or features of our website, may render the form unprocessable.
> Thank you.

|  |  |
| --- | --- |
| Your Name \*  Your Email \*  Page where question originated | What is your question about? \*    * —Please choose an option— * Product features * Product compatibility * Product warranty * Website navigation * Errors on page * Registry issues * Address limitations * VAT processing * Other    Message \* |
|  | |

Δ

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/vectorstock_24179300_4.png)

##### Can you supply me a STEP or STL file?

All our products are designed in CAD, and all plastic parts have digital versions that can be 3D printed. We do supply STEP files for OEM manufacturers and makers to design their printers and seamlessly integrate our products. We also supply some plastic components as STL, that community members can print them themselves.

> **STL Files**
> [Click here to navigate to our STL files list](../../../customer-service/faq/index.html#tab_stl-models "Download STL files")

> **STEP Files**
> [Click here to navigate to our STEP files list](../../../customer-service/faq/index.html#tab_step-models "Download STL files")

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/vectorstock_21139272_7.png)

##### Questions, instructions or issues with your order?

To ask us for information or send us instructions about an Order you placed with bondtech.se please use the Orders Related Requests form and fill-in the necessary information.

> **This is a form for Bondtech.se online shop customers only.**
> Please supply accurate information to ensure our support is performed in an expedite way.
> Incorrect info, or not related with an order placed in our website, may render the form unprocessable.
>
> ##### Not for Technical Support cases
>
> **For defective or damaged products and parts use the “Ask for Technical Support” form.**
> Thank you.

|  |  |
| --- | --- |
| Your Name \*  Your Email \*  Your Order #number \* | What About Your Order? \*    * —Please choose an option— * Want to add item(s) * When is it shipping? * Send Tracking Number * Send Invoice/Receipt * Order not received yet * Want to cancel * Got it! It's awesome! Thanks! * Part(s) missing * Want to return item(s) * Not what I ordered * Want to swap * other    Message \* |
|  | |

Δ

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/vectorstock_21139272_06.png)

##### How do I install my Bondtech upgrade?

From standard extruders to full integrated upgrade kits, Bondtech supplies many solutions that will require a diverse range of installation engagements. Select below your model to have access to the step by step guides.

### Links to PDF and Step By Step Guides

[BCN3D](#accordion-item-bcn3d)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | BCN3D Sigma | [EXT-SIGMA-3.0](../../../product/bcn3d-sigma/index.html "BCN3D Sigma Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/02.%20BCN3D%20Sigma%20Upgrade%20Kit%20-%20Installation/12.html "Visit our BCN3D Sigma Upgrade Kit Installation Guide") | <- Yes | No |

[Creality](#accordion-item-creality)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | Creality Ender 3  Creality Ender 3 Pro  Creality CR-10  Creality Cr-10S  Creality CR-10 S4  Creality CR-10 S5  Creality CR-10S Pro  Creality CR-10 V2 | [EXT-KIT-48](../../../product/creality-cr-10-kit/index.html "Visit Creality3D CR-10/Ender3 Upgrade Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/11.%20Creality%20CR-10%20Kit/17.html "Visit our 11. Creality CR-10 Kit Installation Guide") | [Yes](../../../index.html#tab_using-a-bmg-based-kit "Visit Firmware Updates For Creality") | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |
|  | Creality Cr-10S  Creality CR-10 S4  Creality CR-10 S5 | [EXT-KIT-49](../../../product/creality-cr-10s-kit/index.html "Visit Creality3D CR-10S Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/12.%20Creality%20CR-10S%20Kit/18.html "Visit 12. Creality CR-10S Kit.") | [Yes](../../../index.html#tab_using-a-bmg-based-kit "Visit Firmware Updates For Creality") | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |
|  | Creality Ender 3  Creality Ender 3 Pro  Creality CR-10  Creality Cr-10S  Creality CR-10 S4  Creality CR-10 S5  Creality CR-10 V2 | [EXT-KIT-50](../../../product/creality-extruder-kit/index.html "Visit Creality3D CR-10/Ender3 Kit Without Mount") | Yes -> | [Yes](https://support.bondtech.se/Guide/11.%20Creality%20CR-10%20Kit/17.html "Visit 11. Creality CR-10 Kit Installation Guide") | [Yes](../../../index.html#tab_using-a-bmg-based-kit "Visit Firmware Updates For Creality") | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |
|  | Creality CR-10S Pro | [EXT-KIT-50](../../../product/creality-extruder-kit/index.html "Visit Creality3D CR-10/Ender3 Kit Without Mount") | Yes -> | [Yes](https://support.bondtech.se/Guide/11.%20Creality%20CR-10%20Kit/17.html "Visit 11. Creality CR-10 Kit Installation Guide") | [Yes](../../../index.html#tab_using-a-bmg-based-kit "Visit Firmware Updates For Creality") | [Yes](https://support.bondtech.se/Guide/22.%20Creality%203D%20CR-10S%20Pro%20-%20Stepper%20Current%20Adjustment/47.html "Visit 22. Creality 3D CR-10S Pro - Stepper Current Adjustment") |
|  | Creality Cr-10S  Creality CR-10 S4  Creality CR-10 S5 | EXT-KIT-66 gen I (EOL) | [Yes](https://support.bondtech.se/Guide/02.%20Stripping%20Down%20Your%20Creality%20CR-10S/8.html "Visit 02. Stripping Down Your Creality CR-10S") | [Yes](https://support.bondtech.se/Guide/02b.%20Direct%20Drive%20for%20CR-10S%20Gen%20I%20-%20Installation/51.html "Visit 02c. Direct Drive for CR-10S Gen I - Installation") | [Yes](../../../index.html#tab_using-a-dds-based-kit "Visit Updating Creality Printers with DDS") | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |
|  | Creality Cr-10S  Creality CR-10 S4  Creality CR-10 S5 | EXT-KIT-66 gen II (EOL) | [Yes](https://support.bondtech.se/Guide/02.%20Stripping%20Down%20Your%20Creality%20CR-10S/8.html "Visit 02. Stripping Down Your Creality CR-10S") | [Yes](https://support.bondtech.se/Guide/02c.%20Direct%20Drive%20for%20CR-10S%20Gen%20II%20-%20Installation/52.html "Visit 02c. Direct Drive for CR-10S Gen II - Installation") | [Yes](../../../index.html#tab_using-a-dds-based-kit "Visit Updating Creality Printers with DDS") | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |
|  | Creality Cr-10S Pro | [EXT-KIT-72](../../../product/creality-cr-10s-pro-extruder-kit/index.html "Visit Creality3D CR-10S PRO Extruder Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/21.%20Creality%203D%20CR-10S%20Pro%20-%20Installation/45.html "Visit 21. Creality 3D CR-10S Pro - Installation") | [Yes](https://support.bondtech.se/Guide/23.%20Creality%203D%20CR-10S%20Pro%20-%20Firmware/48.html "Visit 23. Creality 3D CR-10S Pro - Firmware") | [Yes](https://support.bondtech.se/Guide/22.%20Creality%203D%20CR-10S%20Pro%20-%20Stepper%20Current%20Adjustment/47.html "Visit 22. Creality 3D CR-10S Pro - Stepper Current Adjustment") |
|  | Creality Cr-10 V2 | [EXT-KIT-75](../../../product/creality3d-cr-10-v2-extruder-kit/index.html "Visit Creality3D CR-10 V2 Extruder Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/01.%20BMG%20for%20Creality%20CR-10%20V2%20-%20Installation/53.html "Visit 01. BMG for Creality CR-10 V2 - Installation") | <- Yes | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |

[Flashforge](#accordion-item-flashforge)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | Flashforge Creator Pro 2016 | [EXT-MKB-5](../../../product/flashforge-pro-2016-kit/index.html "Flashforge Creator Pro 2016 Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/03.%20Flashforge%20Creator%20Pro%202016/25.html "Visit our 03. Flashforge Creator Pro 2016 Installation Guide") | <- Yes | <- Yes |

[Prusa](#accordion-item-prusa)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | Prusa i3 MK2  Prusa i3 MK2S | [EXT-KIT-62](../../../product/prusa-i3-mk2-mk2s-extruder-upgrade/index.html "Prusa I3 MK2/MK2S extruder upgrade") | Yes -> | [Yes](https://support.bondtech.se/Guide/02.%20Prusa%20i3%20MK2%20-%20MK2S%20Upgrade%20Kit%20-%20Installation/7.html "Visit 02. Prusa i3 MK2 / MK2S Upgrade Kit - Installation") | <- Yes | No |
|  | Prusa i3 MK2.5  Prusa i3 MK3 | [EXT-KIT-63](../../../product/prusa-i3-mk2-5-mk3-extruder-upgrade/index.html "Prusa I3 MK2.5-MK3 Extruder upgrade") | Yes | [Yes](https://support.bondtech.se/Guide/01.%20Prusa%20i3%20MK2.5%20-%20MK3%20Upgrade%20Kit%20-%20Installation/29.html "Visit 03. Prusa i3 MK2.5 / MK3 Upgrade Kit - Installation") | <- Yes | No |
|  | Prusa i3 MK2.5S  Prusa i3 MK3S | [EXT-KIT-68](../../../product/prusa-i3-mk3s-extruder-upgrade/index.html "Prusa I3 MK2.5S / MK3S Extruder upgrade") | [Yes](https://support.bondtech.se/Guide/02.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20Upgrade%20Kit%20-%20Strip%20Reusable%20Parts/40.html "Visit 12. Prusa i3 MK2.5S / MK3S Upgrade Kit – Strip Reusable Parts") | [Yes](https://support.bondtech.se/Guide/03.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20Upgrade%20Kit%20-%20Installation/43.html "Visit 13. Prusa i3 MK2.5S / MK3S Upgrade Kit – Installation") | [Yes](https://support.bondtech.se/Guide/00.%20Bondtech%20Prusa%20i3%20-%20Firmware%20Update/44.html "Visit 00. Bondtech Prusa i3 – Firmware Update") | No |
|  | Prusa i3 MK2.5S  Prusa i3 MK3S | [EXT-KIT-69](../../../product/prusa-i3-mk3s-mosquito-extruder-upgrade/index.html "Prusa i3 MK3S / MK2.5S Mosquito") | [Yes](https://support.bondtech.se/Guide/02.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20Upgrade%20Kit%20-%20Strip%20Reusable%20Parts/40.html "Visit 12. Prusa i3 MK2.5S / MK3S Upgrade Kit – Strip Reusable Parts") | [Yes](https://support.bondtech.se/Guide/02.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20-%20Mosquito%20Upgrade%20Kit%20-%20Installation/49.html "Visit 23. Prusa i3 MK2.5S / MK3S – Mosquito Upgrade Kit – Installation") | [Yes](https://support.bondtech.se/Guide/00.%20Bondtech%20Prusa%20i3%20-%20Firmware%20Update/44.html "Visit 00. Bondtech Prusa i3 – Firmware Update") | No |

[Raise3D](#accordion-item-raise3d)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | Raise3D N1  Raise3D N2  Raise3D N2+ | [EXT-KIT-38](../../../product/raise3d-dualdirect/index.html "Visit Raise3D DualDirect") | Yes -> | [Yes](https://support.bondtech.se/Guide/02.%20Raise3D%20DualDirect/28.html "Visit 02. Raise3D DualDirect PDF Guide") | <- Yes | <- Yes |
|  | Raise3D N1  Raise3D N2  Raise3D N2+ | [EXT-KIT-53](../../../product/raise3d-singledirect/index.html "Visit Raise3D Singledirect") | Yes -> | [Yes](https://support.bondtech.se/Guide/01.%20Raise3D%20SingleDirect/27.html "Visit 01. Raise3D SingleDirect PDF Guide") | <- Yes | <- Yes |

[Tevo](#accordion-item-tevo)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | Tevo Tornado | [EXT-KIT-48](../../../product/creality-cr-10-kit/index.html "Creality3D CR-10/Ender3 Upgrade Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/11.%20Creality%20CR-10%20Kit/17.html "Visit our 11. Creality CR-10 Kit Installation Guide") | [Yes](../../../index.html#tab_using-a-bmg-based-kit "Visit Firmware Updates For Creality") | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |
|  | Tevo Tornado | [EXT-KIT-50](../../../product/creality-extruder-kit/index.html "Creality3D CR-10/Ender3 Kit Without Mount") | Yes -> | [Yes](https://support.bondtech.se/Guide/11.%20Creality%20CR-10%20Kit/17.html "Visit 11. Creality CR-10 Kit Installation Guide") | [Yes](../../../index.html#tab_using-a-bmg-based-kit "Visit Firmware Updates For Creality") | [Yes](https://support.bondtech.se/Guide/00.%20Stepper%20Current%20Adjustment%20On%20CR-10S/46.html "Visit 00. Stepper Current Adjustment On CR-10S") |

[Ultimaker](#accordion-item-ultimaker)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | Ultimaker 2 Go  Ultimaker 2 Ultimaker 2 Extended  Ultimaker 2+  Ultimaker 2 Extended + | [EXT\_UM2](../../../product/qr-ultimaker-2-kit/index.html "QR Ultimaker 2 Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/02.%20QR%20Ultimaker%202/15.html "Visit 02. QR Ultimaker 2") | <- Yes | No |
|  | Ultimaker 3  Ultimaker 3 Extended | [EXT\_UM3](../../../product/qr-ultimaker-3-kit/index.html "QR Ultimaker 3 Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/03.%20QR%20for%20Ultimaker%203/14.html "Visit 03. QR for Ultimaker 3") | [Yes](https://support.bondtech.se/Guide/21.%20QR%20Software%20Configuration/36.html "Visit 21. QR Software Configuration") | No |
|  | Ultimaker 2+  Ultimaker 2 Extended + | [EXT-DDG](../../../product/ddg-extruder/index.html "DDG for Ultimaker 2+ and 3") | Yes -> | [Yes](https://support.bondtech.se/Guide/01.%20DDG%20For%20Ultimaker%202%20and%203/16.html "Visit 01. DDG For Ultimaker 2+ and 3") | <- Yes | No |
|  | Ultimaker 3  Ultimaker 3 Extended | [EXT-DDG](../../../product/ddg-extruder/index.html "DDG for Ultimaker 2+ and 3") | Yes -> | [Yes](https://support.bondtech.se/Guide/01.%20DDG%20For%20Ultimaker%202%20and%203/16.html "Visit 01. DDG For Ultimaker 2+ and 3") | [Yes](https://support.bondtech.se/Guide/11.%20DDG%20Software%20Configuration/34.html "Visit 11. DDG Software Configuration") | No |

[Wanhao](#accordion-item-wanhao)

| > | Model | Upgrade  Kit | Stripping  Down | Bondtech  Installation | Firmware  Update | Current  Adjustment |
| --- | --- | --- | --- | --- | --- | --- |
|  | Wanhao i3 | [EXT-KIT-24](../../../product/wanhao-i3-extruder/index.html "Wanhao i3 Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/01.%20Wanhao%20i3/20.html "Visit 01. Wanhao i3 PDF Guide") | <- Yes | No |
|  | Wanhao Duplicator 6  Monoprice Duplicator 6 | [EXT-KIT-39](../../../product/wanhao-d6-kit/index.html "Wanhao D6 Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/02.%20Wanhao%20D6%20-%20D6%20Plus/21.html "Visit 02. Wanhao D6 Step By Step Guide") | [Yes](../../../index.html "Visit Firmware Updates for Wanhao") | No |
|  | Wanhao D9 / bob V1.5  Wanhao D9 / bob V1.7 | [EXT-KIT-59](../../../product/wanhao-d9-kit/index.html "Wanhao D9 Kit") | Yes -> | [Yes](https://support.bondtech.se/Guide/03.%20Wanhao%20D9/22.html "Visit 03. Wanhao D9 PDF Guide") | <- Yes | No |

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/01/vectorstock_24179300_02.png)

##### How can I share stuff I made with Bondtech hardware?

Users get excited after installing a Bondtech upgrade and who could blame you guys, right? Sometimes the excitement is so much you want to share with everyone what you’ve made.

> We’ll be glad to share it for you. Fill in the form below and if your piece is selected, everyone in our community will know about it. Every week we will select one project to post on our website and share it through Facebook, Instagram and Twitter. Make it amazing!

|  |  |
| --- | --- |
| Your Name\*  Your Email\*  Please name 3D printer and add-ons used \*  Please identify Bondtech hardware installed \*    * —Please choose an option— * DDS for CR-10S * Prusa Upgrade Kit * BMG extruder * BMG-M extruder * BMG-X2 dual extruder * BMG-X2-M dual extruder * QR extruder * DDG extruder * SingleDirect for Raise3D * DualDirect for Raise3D * added to description  Select your ZIP or RAR file here (max 2000k) \* | What is the name of your masterpiece?     What material did you used?      Please supply more details on this Project |
|  | |

Δ

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/Select-Bondtech-512.png)

##### How can I recommend Bondtech?

We are glad to know you enjoy our products and our After Sales services. To recommend us go to our [Facebook page](https://www.facebook.com/bondtech3D/ "Bondtech Facebook Page") and use the “Recommendations and Reviews” section to endorse our brand. We thank you a lot : )

> You can also recommend Bondtech by sending us a message using our Contact Form below.

|  |  |
| --- | --- |
| Your Name \*  Your Email \* | Message \* |
|  | |

Δ

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/01/vectorstock_24179300_01.png)

##### Why is my Bondtech not working properly?

A missed step during installation or a mistake in the print job preparation can cause errors to happen and prints to fail. If you are having trouble installing a Bondtech upgrade, or experiencing any kind of mal-function with it,use the following resources, available 24/7:

### What Best Describes Your Problem?

[The extruder's stepper motor turns in the wrong direction](#accordion-item-the-extruder's-stepper-motor-turns-in-the-wrong-direction)

There are two ways of solving this issue:

1. **Reconnect wires**
   Reverse two of the 4 wires connected to the stepper motor;
2. **Revert direction in firmware**
   Use the firmware to revert the direction of rotation.

> **See why this happens, and how to solve it here:**
> [Troubleshooting Extruder](https://www.bondtech.se/customer-service/troubleshooting/?accordion=1#tab_extrusion "Visit Troubleshooting Extruder")

[The extruder's stepper motor vibrates and doesn't rotate](#accordion-item-the-extruder's-stepper-motor-vibrates-and-doesn't-rotate)

There are 3 main possible causes for this issue to happen:

* **Broken wires**
  One or more wires connected to the stepper motor are broken;
* **Wrong wire connection**
  One or more wires connected to the stepper motor are using the wrong pin.
* **Connector not properly seated**
  The connector on the mainboard or on the stepper motor may be loose. It may also happen if one of the pins in a connector has moved or been pushed out.

> Check the stepper motor cables and perform any corrective measure required.

[The extruder's stepper motor is clicking and losing steps](#accordion-item-the-extruder's-stepper-motor-is-clicking-and-losing-steps)

There are many possible causes for this issue to happen:

* **Hotend is jammed**
  Filament cannot pass through the hotend. Most probable cause is heat from the heat block creeped up the hotend causing the material to soften, expand and stick to heat break walls.
  > Use the proper working temperature and check if the cooling fans are working, and add more cooling if required.

  > Check if the fans or heat sinks are covered with dust and clean them if they do.

  > If possible use thermal paste between the heat break and the heat sink to ensure a proper dissipation of heat.
* **Filament is blocked**
  The filament hits the edge of the PTFE tube and gets blocked. It may also happen the PTFE tube is not properly pushed against the heat break (or nozzle) and a clog forms between them.
  > Check the filament tube is in proper condition and has the right length.

  > Clear any clog or jam and re-install the PTFE tube by firmly pushing it against the heat break (or nozzle).
* **Filament is stuck**
  The filament diameter is too large here and there, and gets stuck when is thicker than the filament path. Or, on unloading the filament tip is too thick.
  > Disassemble and push out the stuck filament.
  > Always extrude about 20 mm of filament before unloading.
* **Clogged nozzle**
  A possible explanations for this to happen is that due to wrong temperature settings for the material being used, there was not enough flow to allow the current print speed and the pressure build-up created a blockage inside the hotend.
  > Clear the clog or replace the nozzle.
* **Too much extrusion required**
  The hotend cannot melt all the plastic being pushed.
  > Reduce the print speed/layer height/extrusion width to lower the amount of plastic being pushed.
* **Nozzle too close to the print bed**
  The nozzle is being obstructed by the print bed and plastic cannot flow.
  > Increase Z-offset.

[Extruder is under-extruding](#accordion-item-extruder-is-under-extruding)

These are the main causes for this to happen:

* **E-steps is not properly set.**
  Was the firmware updated?
  E-steps can be set using the recommended firmware upgrade, G-Code commands; or using machine settings. >>[Check this guide](../faq/index.html#tab_e-steps-&-firmware)
* **Secondary drive gear is loose**
  Was the thumbscrew tightened according to recommendations?
  The hinge holding the secondary drive gear may be loose, causing the filament to slip. Try tighten it using the thumbscrew. >> [Check this guide](../faq/index.html#tab_hinge-&-thumbscrew)
* **Filament is not well calibrated (less frequent)**
  The filament thinner than advertised or is not calibrated and its thickness varies while being extruded. This causes unexpected changes in the volume of extruded plastic.
  > Do a calibration procedure and adjust your flow or extrusion multiplier to improve your prints.
* **Wrong filament setting in slicer**
  The filament diameter setting in the slicer is thicker than the filament actually being used.
  > Correct the setting to match the filament diameter.
* **Partially clogged nozzle**
  The nozzle is semi obstructed and constrains the flow of material.
  > Change or clean the nozzle.

[Bowden tube was pushed out](#accordion-item-bowden-tube-was-pushed-out)

There are two main possible causes for this issue to happen, both related to an interruption of the filament flow inside the hotend:

* **Clogged Hotend**
  The hotend gets clogged and the extruder keeps pushing material causing a growing increase of back pressure that snaps the bowden out of the push-fit.;
* **Heat creep jam**
  Similar result can be also be due to a jam inside the hotend created by heat-creep.
  Heat-creep is caused by heat flowing up through the heat-break. This softens the filament and disturbs the extrusion process because material is melting and flooding the interior of the heat-break instead of pushing material out of the nozzle. To avoid the heat-creep check the hotend cooling fan is working, and take the preventive measure of unloading the material after finishing printing.

> In both cases, clear the clog or jam and then reattach the bowden to the push-fit so you can print again.

> As our extruder can generate very high feeding force, to avoid pushing out the bowden when theissues described above occur, we recommend lowering the current of the stepper motor so that it will lose steps before the bowden tube is pushed out.

[Filament is stuck inside the extruder](#accordion-item-filament-is-stuck-inside-the-extruder)

Due to small differences in thickness between sections of the filament path inside the hotends, and the fact that molten plastic is shaped to the extrusion channel, it can occur that filament gets stuck in thinner sections when unloading.

> Disassemble and push out the stuck filament.

> It is a good practice to always **extrude some material (about 20 mm) before unloading the filament.** This procedure will soften the blocking tip that will be able to be pushed back during unloading.

[Stepper motor is too hot](#accordion-item-stepper-motor-is-too-hot)

If the extrusion stepper motor is getting too hot, this means **the electrical current being fed to the motor is too high**. Lower the current step by step until you reach a good compromise between torque and temperature.

If you are using one of our stepper motors consider the following current limits:

* [Nema17 Pancake stepper 25mm](../../product/nema17-pancake-stepper-25mm/index.html "Nema17 Pancake stepper 25mm") : 700 mA.
* [Nema17 Pancake stepper 22mm](../../product/nema17-pancake-stepper-22mm/index.html "Nema17 Pancake stepper 22mm") : 800 mA.
* [Nema17 Geared stepper](../../product/nema17-geared-stepper/index.html "Nema17 Geared stepper") : 1200 mA.
* [Nema 17 Motor Slim Power 0.9 degree](../../product/nema-17-motor-slim-power-ldo-42sth25-1404mac-0-9-degree/index.html "Nema 17 Motor Slim Power 0.9 degree") : 1400 mA.

> Check the User Guide of your printer on how to adjust the current. You can also search inside tab *7 Install Upgrade* for guides available to your Bondtech Upgrade Kit that may have info on Current Adjustment

[Filament is slipping and is not properly fed](#accordion-item-filament-is-slipping-and-is-not-properly-fed)

This issue can be identified on sight or by evident signs of under extrusion. There are two main causes for the filament to slip inside the extruder:

1. **Loosen thumbscrew** (more frequent)
   The [hinge assembly](../../../knowledge-base/bondtech-terms-and-names/index.html#tab_bondtech-drive-gears "Visit Hinge @ Bondtech Lexikon") is not tighten and the secondary drive gear cannot make enough pressure on the filament to push it.
   > Use the [thumbscrew](../../../knowledge-base/bondtech-terms-and-names/index.html#tab_thumbscrew-assembly "Visit Thumb Screw Assembly @ Bondtech Lexikon") to properly tighten the filament as [indicated here](../../../customer-service/faq/index.html#tab_hinge-&-thumbscrew "How much to tighten the thumbscrew")
2. **Missing ball bearing** (less frequent)
   A [ball bearing](../../../knowledge-base/bondtech-terms-and-names/index.html#tab_ball-bearings "Visit Ball Bearing @ Bondtech Lexikon") may be missing on either side of the [main shaft assembly](../../../knowledge-base/bondtech-terms-and-names/index.html#tab_main-shaft-assembly "Visit Main Shaft Assembly @ Bondtech Lexikon"). This will cause the main shaft to wobble and the primary gear will not make enough pressure on the filament to push it.
   This may happen when a user opens the extruder housing and without notice the bearing may fall and get lost.
   > You will need to buy a [ball bearing replacement](../../../product/ballbearing-5x8x2-5/index.html)

[My PRUSA is under-extruding or extruding slowly after upgrade](#accordion-item-my-prusa-is-under-extruding-or-extruding-slowly-after-upgrade)

This issue may occur even if the Prusa is updated with our Bondtech firmware.
The most common cause for this to happen is by missing the last step of the guide.

1. **Factory Reset**
   When we update the firmware we change the microstepping from 32 to 16 bit. We do this because the increase of resolution of our extruder, if working at 32bit, would require the E-steps to be set at 830. It’s too many steps to be generated by the 8 bit processor in the mainboard. That change in microstepping requires a Factory Reset.
   > Perform a Factory Reset in your Prusa (after updating the Prusa with our firmware).

[Z-calibration fails in PRUSA](#accordion-item-z-calibration-fails-in-prusa)

This issue will occur if the firmware was not updated.

1. **Firmware update**
   Because our Upgrade Kits for Prusa change the z position of the tip of the nozzle, there is a need to correct that setting.
   > [Verify here](../../knowledge-base/firmware-updates-for-prusa-i3/index.html "Visit Firmware Updates For Prusa") what is the version you should use on your setup, download the file and find [here](https://support.bondtech.se/c/Prusa) a guide for your printer to perform the firmware update.

[My DDS is grinding the filament and the motor is getting too hot](#accordion-item-my-dds-is-grinding-the-filament-and-the-motor-is-getting-too-hot)

This issue may occur if the default Retraction Settings are kept after install.
The CR-10S has a 5mm retraction distance and 45mm/s retraction speed default. This works well on a Bowden setup.
When changing to Direct Drive the same setting should be much lower and slower.

1. **Lower Retraction Distance and Speed**
   On Direct drive systems the extruder sits very close to the nozzle and it requires much less effort on retractions. Fine tune the values below to your preference.
   > Change Retraction Distance to 1mm and Retraction Speed to 35mm/s.

[Filament stops extruding during print](#accordion-item-filament-stops-extruding-during-print)

There are many causes for this issue to happen. Here are some of the most frequent:

1. **Heat Creep**
   Due to heat creep the material slowly melted and expanded inside the heat break up until it became a heat insulator, solidified and created a jam.
   > Clear the jam and verify if your hotend cooling fan is working properly.
2. **Clogged nozzle**
   A possible explanations for this to happen is that due to wrong temperature settings for the material being used, there was not enough flow to allow the current print speed and the pressure build-up created a blockage inside the hotend.
   > Clear the clog or replace the nozzle.
3. **Stepper motor stops**
   Stepper motor are very resilient and rarely stop working. The most probable cause is a shut down of data or power.
   > Check the wires and connectors to the stepper motor.

[My hotend is leaking](#accordion-item-my-hotend-is-leaking)

The most probable cause of a leaking hotend is the nozzle is not properly tighten.

1. **Nozzle not properly tighten**
   Under pressure the molten material will follow the path of less resistance. Sometimes happens that path is between the heat break and the nozzle because they are not well tighten together.
   > Properly tighten your nozzle by following [these instructions](https://www.bondtech.se/en/knowledge-base/simple-measures-to-prevent-3d-printing-issues/#tab_properly-tight-your-nozzle).

[My POM main gear is worn out](#accordion-item-my-pom-main-gear-is-worn-out)

The most probable cause of a worn main gear is the wrong assembly of the motor gear.

1. **Correct motor gear position**
   There is a proper orientation and distance to be set while attaching the motor gear to the motor shaft with the set-screw. Check the right Upgrade Kit Step By Step Guide ( see tab 7. Install Upgrade ) to learn how it’s done.
   > Disassemble your Upgrade Kit and follow the Guide instructions to properly set the motor gear in place.

> The incorrect assembly of the motor gear can also have the following adverse effects: **under-extrusion**; **noise**; **feeding failure**.

[Homing fails on my CR-10 S4 or S5](#accordion-item-homing-fails-on-my-cr-10-s4-or-s5)

When Homing fails the CR-10S, S4 or S5 will show the following error message:
Homing Failed; PRINTER HALTED; Please reset.

With implementation of Marlin 1.1.9, some CR-10S users experience problems when trying to home the printer. This is most likely due the new more sensitive way Marlin handles the signals. Most printer manufacturers use mechanical switches with a capacitor to filter the noise from the signal. Unfortunately Creality does not. Which means if your signal suffers from noise you might have this problem.

---

**Mechanical solutions to solve this issue:**

1. If you are using an extension cable on your Z switch, remove it and check if it makes a difference.
2. Separate the Z-switch cable from the bundle of other cables, they may disturb the signal.
3. Twist the cables.
4. > **ADVANCED**: Solder a 100nF capacitor in parallel with the switch. This would make the signal “noise-proof” without sacrificing accuracy, but we do not recommend this option unless you have experience with electronics and soldering. This is not guaranteed to work!

---

**Enabling Noise filtering in Marlin** could possibly solve this issue but at the cost of accuracy.

We have compiled a firmware with Noise filtering enabled. We only use 2 iterations so this should be similar to the accuracy of Creality’s stock 1.1.6 firmware.

You can download the firmware below.

* **CR-10S** : [bondtech\_fw\_CR10s\_1.1.9\_noise\_filter.hex.zip](../../../downloads/bondtech_fw_CR10s_1.1.9_noise_filter.hex.zip "Download https://www.bondtech.se/downloads/bondtech_fw_CR10s_1.1.9_noise_filter.hex.zip")
* **CR-10 S4** : [bondtech\_fw\_CR10s4\_1.1.9\_noise\_filter.hex.zip](../../../downloads/bondtech_fw_CR10s4_1.1.9_noise_filter.hex.zip "Download bondtech_fw_CR10s4_1.1.9_noise_filter.hex.zip")
* **CR-10 S5** : [bondtech\_fw\_CR10s5\_1.1.9\_noise\_filter.hex.zip](../../../downloads/bondtech_fw_CR10s5_1.1.9_noise_filter.hex.zip "Download bondtech_fw_CR10s5_1.1.9_noise_filter.hex.zip")

---

If the mentioned solutions do not work, unfortunately you might not be able to use Marlin 1.1.9 in its current state.

We have compiled a **Bondtech specific firmware based on the original firmware** Creality is providing with the printers (Marlin 1.1.6)

You can find the firmware below.

* **CR-10S** : [bondtech\_fw\_CR10s\_1.1.6.hex.zip](../../../downloads/bondtech_fw_CR10s_1.1.6.hex.zip "Download bondtech_fw_CR10s_1.1.6.hex.zip")
* **CR-10 S4** : [bondtech\_fw\_CR10s4\_1.1.6.hex.zip](../../../downloads/bondtech_fw_CR10s4_1.1.6.hex.zip "Download bondtech_fw_CR10s4_1.1.6.hex.zip")
* **CR-10 S5** : [bondtech\_fw\_CR10s5\_1.1.6.hex.zip](../../../downloads/bondtech_fw_CR10s5_1.1.6.hex.zip "Download bondtech_fw_CR10s5_1.1.6.hex.zip")

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/vectorstock_16479835_1.png)

##### How can I repair my Bondtech?

A missed step during installation or a mistake in the print job preparation can cause errors to happen, prints to fail, and sometimes damage to occur. If you had such issue that damaged your Bondtech unit, use the resources below, available 24/7, to diagnose and perform the repair.

[Bondtech FAQ](../faq/index.html)

[How To Prevent Issues](https://www.bondtech.se/en/knowledge-base/simple-measures-to-prevent-3d-printing-issues/)

[Bondtech Troubleshooting](index.html)

[Knowledge Base](https://www.bondtech.se/en/knowledge-base/)

### What Best Describes Your Problem?

[My extruder is blocked and PTFE tube doesn't come out](#accordion-item-my-extruder-is-blocked-and-ptfe-tube-doesn't-come-out)

> In order to disconnect the PTFE tube, the black ring of the push-fit needs to be pressed down. If it’s not possible to press it down, most likely there has been a build up of filament that blocks the black piece from being pressed.
>
> The reason for why the filament has built up is that the PTFE tube has not been pushed all the way into the housing. If it is not pressed in all the way, there is a free space between tube and nozzle, where the filament can jam, because the extruder has a super strong grip on the material. This can also happen if you have a clogged hotend.

The easiest way to solve the issue is:

1. use a scalpel to cut the tube flush to the top of the black push-fit collar;
2. use the same scalpel to cut the tube from the center and outwards so you split it in two pieces;
3. remove the PTFE tube from inside to allow the removal of the jammed filament that is below the coupler.

[My push-fit collar broke after a jamm](#accordion-item-my-push-fit-collar-broke-after-a-jamm)

> When a jam occur, the Bondtech extruder keeps on pushing filament and may happen that the pressure build-up inside the hotend is enough to pop the bowden tube out of the push-fit.

The push-fit collar replacement is easy to do. You just need to buy a replacement.

* You can buy a [collar replacement](../../../product/push-fit-collar/index.html "Visit Push-Fit Collar") at our webshop, or in a [Bondtech Sales Partner](https://www.bondtech.se/resellers/ "Visit Bondtech Sales Partners List") near you. This is a very common and affordable component that can be purchased from many other vendors as well. Choose the one closer to you to lower the shipping costs.

#### Here is a more detailed explanation on the causes

> The Bondtech extruders multiply the torque of the stepper motors 3 fold or more, depending on the extruder. This creates a very powerful extrusion system that provides very high pressure, and that’s why it works so well : )
>
> When the nozzle is clogged there is no place for the filament to escape, and since the extruder continues to feed, the force will be high enough to push the tube out and create space for the filament to jam up.
>
> We recommend to use our 25 mm stepper motor that has 18 Ncm of torque that gives the extruding force needed.
>
> When using original stepper motors with torque up to 40 Ncm and more, the extruder will be too strong, due to the 3:1 gearing ratio. In order to avoid having problems when a clog is formed, the best way is to reduce the current to the stepper motor so it will loose steps, before the force gets too high, and cause no damages

[My extruder is blocked with material inside](#accordion-item-my-extruder-is-blocked-with-material-inside)

> Sometimes the extruders can get jammed when filament gets stuck inside and cannot be easily removed. Melted material can be deposited in hard to access areas of the extruder housing.

Here is how to solve this issue without damaging the extruder:

* remove the housing from your printer so you will be able to push it out from the bottom;
* if you still can’t get it out, please contact support using our [“Technical Support Request”](../../../contact/index.html#tab_technical-support-requests "Technical Support Request form") form.

[My DDS heater cartridge cable broke](#accordion-item-my-dds-heater-cartridge-cable-broke)

There are two ways of solving this issue depending on what DDS for CR-10S generation you have:

1. **On DDS Gen I**
   The heater cartridge has a long lead that goes from the cartridge to the controller box.
   > To perform this repair, please follow this [step by step guide](https://support.bondtech.se/Guide/05.%20How%20To%20Replace%20The%20Heater%20Cartridge%20On%20DDS%20for%20CR-10S/50.html "Visit 05. How To Replace The Heater Cartridge On DDS for CR-10S").
2. **On DDS Gen II**
   The heater cartridge has a short lead and connector that is much easier to replace.
   > Remove the extruder from the printer;
   > Take out the connector cover on the back;
   > Replace the heater cartridge;
   > Re-attach the DDS to the printer.

[The ECAS push-fit can't hold the bowden tube](#accordion-item-the-ecas-push-fit-can't-hold-the-bowden-tube)

If you are experiencing problems with your ECAS PTFE-tube Push-fit Connector, please go through the steps listed below.

![](../../../wp-content/uploads/2020/04/ECAS-push-fit-metal-pins.jpg)

1. **Check Metal pins**
   Check that all the 10 metal pins that grab the tube are whole and look ok. See picture for clarification.
   You may need to use a flashlight in a certain angle to see them correctly.
   If All pins are OK, go to step 2.
   If the metal pins are missing or damaged, go to step 3.
2. **Check bowden tube**
   If your push-fit is fine and should work then the problem most likely comes from the tube. You need to make sure your tube is whole and not damaged. Try change the tube to a new.
3. **Replace push-fit**
   If the connector is damaged and needs to be replaced follow one of the solutions presented below.

We have 3 solutions available for you to choose from:

* (Do it yourself) Replace the push-fit with a new ECAS, there is a guide further below in the [webshop page](../../../product/push-fit-ecas-4mm/index.html "Open ECAS push-fit 4mm product page") on how to replace it.
* (Do it yourself) Replace it with the threaded [Metal push-fit connector](../../../product/metal-push-fit-connector/index.html "Metal push-fit connector product page"). You will need to drill the push-fit hole with a 8.4mm drill and thread it with a G1/8” tap, to make it fit.
* Use our Customer Service > Contact Forms > Technical Support Requests to ask for a replacement of the front housing part (part cost is $16 USD) and a threaded metal push-fit (part cost $2.63USD).

> Known reasons for Push-fit Connector failure:

**Too much back-pressure from the Nozzle, it can occur from:**

1. Heat-creep, hotend doesn’t cools enough from fan or other cooling source.
2. Clogged nozzle, plastics in nozzle that caused a stop, see [THIS LINK](https://www.antonmansson.com/how-to-cold-pull-clogged-nozzle/ "Visit how to cold pull a clogged nozzle") how to fix a clogged nozzle.
3. Too low hotend temperature, the plastic can’t melt fast enough. **Possible solution:** Raise your nozzle temperature 5-15 degree Celsius.
4. The nozzle is too close to the print surface and prevents plastic from coming out. **Possible Solution:**Level the bed properly.
5. The plastic can’t be pushed through the nozzle fast enough, maximum flow is exceeded. **Possible Solution:** print slower or raise temperature on nozzle 5-15 degree Celsius.

> To avoid damage your push-fit again, lower the stepper motor Current on your 3D printer.
> The stepper motor will lose steps before the back-pressure from the hotend gets too high.

[^ Back to 0 Start](../../../customer-service/index.html#tab_0-start)

![](../../../wp-content/uploads/2020/02/vectorstock_21138301_1.png)

##### Where can I ask for technical support?

To ask us for Technical Support on a Bondtech product please use the Technical Support Request form and fill-in the necessary information.

> **This is a form for Bondtech users to request technical support.**
> Accurate information will ensure the support process is performed in an expedite way. In case of Under Warranty support requests we may ask you later for proof of purchase.
> Thank you.

|  |  |
| --- | --- |
| Your Name \*  User level    * —Please choose an option— * Beginner * Intermediate * Advanced  Your Email \*  Subject \*  Message \* | Your Bondtech Product SKU  Year of Purchase  Month of Purchase  Purchased From \*    * —Please choose an option— * Physical Store * Online Shop * Online Marketplace * Catalog Order * It was a gift * other  Who was the Vendor? \*  Where is the Vendor from?    * —Please choose an option— * Australia * Austria * Belgium * Canada * Denmark * Ecuador * Estonia * Finland * France * Germany * Greece * Indonesia * Israel * Italy * Netherlands * Norway * Poland * Portugal * Romania * Slovakia * Spain * Spain * Sweden * Switzerland * Thailand * Ukraine * UK * USA * other   --- |

Δ

### Couldn’t find an answer above?

Expand the section below for more questions and answers.

[Additional Questions and Answers](#accordion-item-additional-questions-and-answers)

* [Orders and Shipping](#tab_orders-and-shipping)
* [Product Settings & Setup](#tab_product-settings-&-setup)
* [Bondtech Compatibility](#tab_bondtech-compatibility)
* [E-steps & Firmware](#tab_e-steps-&-firmware)
* [Hinge & Thumbscrew](#tab_hinge-&-thumbscrew)
* [STL Models](#tab_stl-models)
* [STEP Models](#tab_step-models)
* [Print Profiles](#tab_print-profiles)

[Where can I find my Tracking Number?](#accordion-item-where-can-i-find-my-tracking-number?)

When an order is ready to ship, we send the "Your Bondtech order is now complete" email with the confirmation. This note includes all detailed data regarding the order.

If the Order includes a shipping method that is traceable, **a new email will be send with a tracking number**, as soon as the carrier picks the related package(s) at our facilities or when we deliver them to the carrier's counter.

[How long does it take to receive my order?](#accordion-item-how-long-does-it-take-to-receive-my-order?)

Normally we ship the same day or the day after if the products that you have purchased is in stock.
The stock situation can vary depending of incoming orders and lead-times can be present.
**Expected** FedEx shipping times is as follows.

* Europe – 1 day \*
* USA – 3 days\*
* Australia – 4 days\*
* Rest of the world – 3-5 days\*

**For exact times please use FedEx Get Transit times web page since the time can vary depending on your address, use Sweden, 331 53 Värnamo as the From to address and enter your own address as To address.**

[How can I reverse the direction of the stepper motor in the Prusa upgrade?](#accordion-item-how-can-i-reverse-the-direction-of-the-stepper-motor-in-the-prusa-upgrade?)

To use our Prusa Upgrade Kit there is the need to swap wires between pin 1 and 3, blue and red. This motor have the first coil between PIN1 and PIN3 and the second coil between PIN4 and PIN6

PIN2 and PIN5 are not used.

This all refers to the connector at the motor.

[Missing items in my delivery, what should I do?](#accordion-item-missing-items-in-my-delivery,-what-should-i-do?)

If something is wrong with your delivery please contact us as soon as possible and we will get it sorted out.

You can talk with us using the online chat and selecting the **After-Sales** department.
Click on the chat icon at the right hand bottom of the page to initiate chat. If we are offline, you can still send us a message that will be taken care as soon as we get back online.

You can also use the Order Related Form to submit to us a description of what is missing in your order.

[Take me to Order Related Form](../../../contact/index.html#tab_questions-about-an-order)

[Where does my order ships from?](#accordion-item-where-does-my-order-ships-from?)

Currently all orders are shipped from our warehouse located in [Värnamo, Sweden](https://www.google.com/maps/place/V%C3%A4rnamo/@57.189439,13.9735336,12z/ "Värnamo, Sweden in Google Maps"). We use FedEx for shipping worldwide and postal services for shipping inside Sweden.

[Why do I need to reverse the direction of my stepper motor?](#accordion-item-why-do-i-need-to-reverse-the-direction-of-my-stepper-motor?)

The high resolution and push force of our BMG and BMG based extruders is achieved with a gearing reduction of 3:1. The main gear that engages with the motor gear, does that resolution and torque upscale but, it also reverts the direction of rotation.

In many of the Bondtech upgrade kits we don't supply the wiring and stepper motors. The originals are used. Because our extruders are connected where the original extruders were, there is a need to swap wires in the connection pins.

You can find information on how to reverse the direction of the stepper motors here:
<https://www.bondtech.se/customer-service/troubleshooting/#tab_extrusion>

If you are using an Upgrade Kit supplied by Bondtech, that includes the stepper motor and wiring, this reversing will not be necessary.

[What is the recommended retraction setting to use with DDS for CR-10S?](#accordion-item-what-is-the-recommended-retraction-setting-to-use-with-dds-for-cr-10s?)

To use the DDS for CR-10S we recommend to use a maximum retraction length of 4 mm, but normally with regular PLA 1.1mm is sufficient. As for the retraction speed we recommend to use max 40 mm/sec, normally using 30 mm/sec is sufficient.

If some problems still persist, isolate the source by doing, one at a time, the following checks:

* test with another filament spool;
* check if the nozzle is ok
* check if the PTFE guide tube that goes into the hotend is in the right position and secure.

[Do I need to update the firmware to install a Mosquito heater and thermistor?](#accordion-item-do-i-need-to-update-the-firmware-to-install-a-mosquito-heater-and-thermistor?)

Before doing the purchase, be sure your printer can supply enough power. The Mosquito High Temperature Thermistor will require up to 50W.

This thermistor is not linear in its relation between current and temperature, so adjustments have to be made to the firmware, namely an update of the ADC conversion lookup table.

Now, updating the firmware or not will also depend on the firmware your printer is using.

If it is a Duet3D, native support is already enabled. Choose Slice High Temperature Thermistor.

If your 3D printer is using Marlin, the Slice High Temperature Thermistor also has native support. Choose Thermistor #67 in settings.

If you are using firmware that has no native support for this thermistor, you will need to use a different Lookup Table otherwise the printer will show the wrong temperature. Click the button below to open a spreadsheet with the right RC table with ADC for the Slice HT thermistor.

[Open RC table with ADC spreadsheet](https://docs.google.com/spreadsheets/d/1904x5JK-Sup-cX5DqHiiZWaFVTK6_PQBFxgi_6yXEJw)

[How to install a Bondtech upgrade kit for Prusa MK2.5S and MK3S?](#accordion-item-how-to-install-a-bondtech-upgrade-kit-for-prusa-mk2.5s-and-mk3s?)

To install a Bondtech upgrade kit for the Prusa MK2.5S or MK3S you need to:

1. **Strip reusable parts** from your Prusa
   Step by step guide :
    [02. Prusa i3 MK2.5S - MK3S Upgrade Kit - Strip Reusable Parts/40.html](https://support.bondtech.se/Guide/02.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20Upgrade%20Kit%20-%20Strip%20Reusable%20Parts/40.html)
2. **Install the upgrade kit.**
   Step by step guide (standard):
    [03. Prusa i3 MK2.5S - MK3S Upgrade Kit - Installation/43.html](https://support.bondtech.se/Guide/03.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20Upgrade%20Kit%20-%20Installation/43.html)

   OR

   Step by step guide (Mosquito):
    [02. Prusa i3 MK2.5S - MK3S - Mosquito Upgrade Kit - Installation/49.html](https://support.bondtech.se/Guide/02.%20Prusa%20i3%20MK2.5S%20-%20MK3S%20-%20Mosquito%20Upgrade%20Kit%20-%20Installation/49.html)
3. **Update the firmware.**
   Step by step guide :
    [00. Bondtech Prusa i3 - Firmware Update/44.html](https://support.bondtech.se/Guide/00.%20Bondtech%20Prusa%20i3%20-%20Firmware%20Update/44.html)

[How to install a Bondtech DDS upgrade kit for Creality CR-10S?](#accordion-item-how-to-install-a-bondtech-dds-upgrade-kit-for-creality-cr-10s?)

To install a Bondtech upgrade kit for the Prusa MK2.5S or MK3S you need to:

1. **Strip down** your CR-10S
   Step by step guide :
    [02. Stripping Down Your Creality CR-10S/8.html](https://support.bondtech.se/Guide/02.%20Stripping%20Down%20Your%20Creality%20CR-10S/8.html)
2. **Install the DDS upgrade kit.**
   Step by step guide (Gen I):
    [02b. Direct Drive for CR-10S Gen I - Installation/51.html](https://support.bondtech.se/Guide/02b.%20Direct%20Drive%20for%20CR-10S%20Gen%20I%20-%20Installation/51.html)

   OR

   Step by step guide (Gen II):
    [02c. Direct Drive for CR-10S Gen II - Installation/52.html](https://support.bondtech.se/Guide/02c.%20Direct%20Drive%20for%20CR-10S%20Gen%20II%20-%20Installation/52.html)
3. **Update the firmware.**
   Step by step guide :
    [03. Direct Drive for CR-10S - Firmware Update/10.html](https://support.bondtech.se/Guide/03.%20Direct%20Drive%20for%20CR-10S%20-%20Firmware%20Update/10.html)
4. If you want to **add a BL Touch**
   Step by step guide :
    [04. Direct Drive for CR-10S - BL Touch/31.html](https://support.bondtech.se/Guide/04.%20Direct%20Drive%20for%20CR-10S%20-%20BL%20Touch/31.html)

[How to check Bondtech extruders compatibility?](#accordion-item-how-to-check-bondtech-extruders-compatibility?)

> Our extruders are open use units that may be compatible with many more 3D printer models that the ones we may advertise for. If your printer has enough clearance; if you have, or can make, a customized mount; and if you can adjust the firmware, especially the E-steps value, then you can use Bondtech extruders on many, many 3D printer models out there.

#### The main features that will limit compatibility of our extruders with 3D printers are:

* **Thickness of the filament: 1.75 or 2.85mm;**
* **Type of setup: bowden or direct drive;**
* **Possibility of updating the firmware** - E-steps and other parameters;

#### Compatibility Table

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| **Extruder** | **1.75mm?** | **2.85mm?** | **Bowden setup?** | **Direct Drive?** | **E-steps value?** |
| BMG | yes | -- | yes | yes | 415 |
| BMG-M | yes | -- | -- | yes | 415 |
| BMG-X2 | yes | -- | -- | yes | 415 |
| BMG-X2-M | yes | -- | -- | yes | 415 |
| QR 1.75 | yes | -- | yes | yes but... | 476.5 |
| QR 2.85 | -- | yes | yes | yes but... | 492.45 |
| DDG | -- | yes | yes | -- | 311 |
| DualDirect (for Raise3D) | yes | -- | -- | yes | 415 |
| SingleDirect (for Raise3D) | yes | -- | -- | yes | 415 |

[What Drive Gear Kits and compatible with what Extruders?](#accordion-item-what-drive-gear-kits-and-compatible-with-what-extruders?)

#### The 1.75/5.0 Drive Gear Kit can be ONLY used with the following extruders:

* Bondtech BMG (Bondtech Mini Geared) - standard and mirrored;
* Bondtech BMG-M (for Mosquito) - standard and mirrored;
* Bondtech BMG-X2 (dual extrusion) - CC 10.00 and CC 20.00 ;
* Bondtech BMG-X2-M (dual extrusion for Mosquito);

#### The 1.75/8.0 Drive Gear Kit can be ONLY used with the following extruders:

* Bondtech QR (Quick Release) 1.75mm - standard and mirrored;
* Bondtech V2 (Quick Release) 1.75mm ;

#### The 3.0/8.0 Drive Gear Kit can be ONLY used with the following extruders:

* Bondtech QR (Quick Release) 2.85mm - standard and mirrored;
* Bondtech V2 2.85mm ;
* Bondtech DDG for Ultimaker.

[What Drive Gear Kits and compatible with what Upgrade Kits?](#accordion-item-what-drive-gear-kits-and-compatible-with-what-upgrade-kits?)

> Drive gear compatibility with upgrade kits follows the compatibility with the upgrade kit's base extruder. In case the upgrade kit you are searching compatibility for, is not in the list below, identify its base extruder and check the compatibility with the extruder itself using the question above.

#### The 1.75/5.0 Drive Gear Kit can be ONLY used with the following upgrade kits:

* All Bondtech upgrade kits for Prusa;
* All Bondtech upgrade kits for Creality (BMG based);
* All Bondtech upgrade kits for Wanhao (BMG based and custom);
* Bondtech for Flashforge Creator Pro 2016;
* Bondtech for Makerbot Replicator 2X;
* Bondtech for Makerbot Replicator 2 Single;
* Bondtech for Raise3D SingleDirect;
* Bondtech for Raise3D DualDirect;
* Bondtech for Tevo Tornado (BMG based);

#### The 1.75/8.0 Drive Gear Kit can be ONLY used with the following upgrade kits:

* at the moment no upgrade kits use these gears.

#### The 3.0/8.0 Drive Gear Kit can be ONLY used with the following upgrade kits:

* All upgrade kits for Ultimaker (DDG and QR 2.85 based);
* All upgrade kits for BCN3D (QR 2.85 based) ;

[Is the DDS compatible with Volcano and Super Volcano nozzles?](#accordion-item-is-the-dds-compatible-with-volcano-and-super-volcano-nozzles?)

Yes, the DDS is compatible with Volcano and Super Volcano.

Our DDS is supplied with a genuine E3D V6 All-metal Hotend. The hotend comes with a 0.4mm V6 brass nozzle.

The hotend in the DDS can be upgraded to use the Volcano.
To do so, you need to be able to move the Z-height of the end stop or lower the build-plate the extra height differences from the standard E3D heat block and the volcano.

You also need to use another fan shroud for the part cooling fan that you need to 3D print.

We have the STL file available here:
[10067-3V CR10 Direct Fan Shroud Volcano.STL](https://github.com/BondtechAB/Bondtech-CR10s/raw/master/CAD-Files/10067-3V%20CR10%20Direct%20Fan%20Shroud%20Volcano.STL)

You will use the same heat-break and heat-sink supplied with the DDS. You will need Volcano nozzles and heat block.

The same goes for the Super Volcano, although lowering the build plate will not be enough to cover the difference in height. Remember the more you raise the Z end-stop, the less Z-height you will have available.

> If you raise the Z end-stop, remember to update your machine settings and lower the Maximum Height the same amount you raised it.

[What E-steps should be used for each Bondtech Extruder?](#accordion-item-what-e-steps-should-be-used-for-each-bondtech-extruder?)

> As the slicer tells how much filament should be extruded for each move the controller board uses the e-step value to determine how many steps it needs to send to the motor in order to feed the correct length of filament. Since drive-gear diameter and gearing ratio affects the number of e-steps needed it must be adjusted in order to get the correct extrusion length.
>
> The E-step values for our extruders are:

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
|  | **Extruder** | **E-steps value?** | step angle @ micro-stepping |  |
|  | BMG | 415 | 1.8° @ 16bit |  |
|  | BMG-M | 415 | 1.8° @ 16bit |  |
|  | BMG-X2 | 415 | 1.8° @ 16bit |  |
|  | BMG-X2-M | 415 | 1.8° @ 16bit |  |
|  | DDX (BMG based) | 415 | 1.8° @ 16bit |  |
|  | IFS (BMG based) | 415 | 1.8° @ 16bit |  |
|  | QR 1.75 | 476.5 | 1.8° @ 16bit |  |
|  | QR 2.85 | 492.45 | 1.8° @ 16bit |  |
|  | LGX 1.75 | 400 | 1.8° @ 16bit |  |
|  | LGX Lite | 562 | 1.8° @ 16bit |  |
|  | DDG | 311 | 1.8° @ 16bit |  |
|  | DualDirect (for Raise3D) | 415 | 1.8° @ 16bit |  |
|  | SingleDirect (for Raise3D) | 415 | 1.8° @ 16bit |  |

---

To adjust the e-steps presented above to your printer, that into consideration the following:

* If the stepper motor you are using is a 0.9° per step, double the e-steps.
* If the board is set @ 32bit microstepping, double the e-steps.

[How do I update the firmware?](#accordion-item-how-do-i-update-the-firmware?)

> To update the firmware of your specific system, select below by clicking the link that best fits your setup:

* [I have a Bondtech Upgrade Kit installed on a Creality 3D printer;](../../../knowledge-base/firmware-updates-for-creality3d/index.html)
* [I have a Bondtech Upgrade Kit installed on a Prusa 3D printer;](../../../knowledge-base/firmware-updates-for-prusa-i3/index.html)
* [I have a Bondtech Upgrade Kit installed on a Ultimaker 3D printer;](../../../knowledge-base/firmware-updates-for-ultimaker/index.html)
* [I have a Bondtech Upgrade Kit installed on a Wanhao 3D printer;](../../../knowledge-base/firmware-updates-for-wanhao/index.html)
* [I have a Bondtech Extruder installed on a printer not listed above.](../../../knowledge-base/firmware-updates-for-bondtech-extruders/index.html)

[How much should I tighten the hinge's thumbscrew?](#accordion-item-how-much-should-i-tighten-the-hinge's-thumbscrew?)

We recommend the following regarding the thumbscrew setup:

**When tightening the thumbscrew onto the metal threaded insert use at most 0.4Nm torque (don't force it too much).** Using excessive torque will damage the laser sintered nylon that holds the metal insert in place.

> Considering the above, tighten it all the way in and then loosen it:
>
> * 1 to 2 full turns to use hard filament;
> * 3 to 4 full turns to use soft filament (flexible).

It is recommended to perform this procedure with the filament loaded into the extruder.

[Can you send me STL models?](#accordion-item-can-you-send-me-stl-models?)

### STL files > Download 3D printable parts

---

---

|  | Name of part | For |  | STL |  |
| --- | --- | --- | --- | --- | --- |
|  | Filament Guide 1.75 | Bondtech BMG and QR |  | [Download](../../../downloads/STL/BMGandQR/10201_Filamentguide_1.75.stl "Download Filament Guide 1.75 STL") |  |
|  | Filament Guide 3.00 | Bondtech QR |  | [Download](../../../downloads/STL/BMGandQR/10202_Filamentguide_3.0.stl "Download FIlament Guide 3.00 STL") |  |  |
|  | | | | | |
|  | Bowden Clip 1.75 | Bondtech BMG and QR |  | [Download](../../../downloads/STL/BMGandQR/Bowden-clip1.75-BMG-QR.STL "Download Bowden Clip 1.75 STL") |  |
|  | Bowden Clip 3.00 | Bondtech BMG and QR |  | [Download](../../../downloads/STL/QR/Bowden-clip3.0-QR.STL "Download Bowden Clip 3.00 STL") |  |
|  | | | | | |
|  | Standard Mount | Bondtech BMG |  | [Download](../../../downloads/STL/BMG/standard-mount-BMG.STL "Download Standard Mount BMG STL") |  |
|  | CR-10 Mount | Bondtech BMG |  | [Download](../../../downloads/STL/BMG/Mount-BMG-CrealityCR-10.stl "Download CR-10 Mount for BMG STL") |  |
|  | CR-10S Mount Complete | Bondtech BMG |  | [Download](../../../downloads/STL/BMG/MountingBracket_Hexnuts_Complete-BMG-CR-10S.stl "Download CR-10S Complete Mounting bracket with Hexnuts for BMG STL") |  |
|  | | | | | |
|  | Standard Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-Standard.STL "Download Standard Mount for QR STL") |  |
|  | BCN3D Sigma Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-BCN3D.STL "Download BCN3D Sigma Mount for QR STL") |  |
|  | Kossel Pro Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-KosselPro.STL "Download Kossel Pro Mount for QR STL") |  |
|  | Mankati Righthand Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/rigthand-mount-QR-Mankati.STL "Download Mankati Righthand Mount for QR STL") |  |
|  | Mankati Lefthand Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/lefthand-mount-QR-Mankati.STL "Download Mankati Lefthand Mount for QR STL") |  |
|  | RepRap Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-Reprap.STL "Download RepRap Mount for QR STL") |  |
|  | Rostock Max Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-RostockMax.STL "Download Rostock Max Mount for QR STL") |  |
|  | Rostock Max v3 Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-RostockMAXv3.stl "Download Rostock Max Mount v3 for QR STL") |  |
|  | Ultimaker 3 Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/Ultimaker3-Mount-cmpl.stl "Download Ultimaker 3 Mount for QR STL") |  |
|  | Ultimaker 2 Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-Ultimaker2.STL "Download Ultimaker 2 Mount for QR STL") |  |
|  | Ultimaker Original Mount | Bondtech QR |  | [Download](../../../downloads/STL/QR/mount-QR-UltimakerOriginal.STL "Download Ultimaker Original Mount for QR STL") |  |
|  | | | | | |
|  | Sensor Bracket Plastic Fitting | Bondtech DDS for Creality CR-10S |  | [Download](../../../downloads/STL/Creality/15041_DDS_Sensor_Bracket_plastic_fitting.STL "Download Sensor Bracket Plastic Fitting for DDS STL") |  |
|  | Sensor Bracket Dual Fitting | Bondtech DDS for Creality CR-10S |  | [Download](../../../downloads/STL/Creality/15041_DDS_Sensor_Bracket_Dual_Fitting_V1.1.stl "Download Sensor Bracket Dual Fitting for DDS STL") |  |
|  | Fan Shroud for Volcano | Bondtech DDS for Creality CR-10S |  | [Download](../../../downloads/STL/Creality/10067-3V_CR10_Direct_Fan_Shroud_Volcano.STL "Download Fan Shroud for Volcano for DDS STL") |  |
|  | BLtouch Bracket v1.1 | Bondtech DDS for Creality CR-10S |  | [Download](../../../downloads/STL/Creality/CR10_Direct_BLTouch_bracket_V1.1.STL "Download BLtouch Bracket v1.1 for DDS STL") |  |
|  | BLtouch bracket for Volcano | Bondtech DDS for Creality CR-10S |  | [Download](../../../downloads/STL/Creality/CR10_Direct_BLTouch_bracket_Volcano.STL "Download BLtouch bracket for Volcano for DDS STL") |  |
|  | | | | | |
|  | Cabel Clip | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/15039CabelClip.stl "Download Cable Clip for Creality with DDX") |  |
|  | DDX Universal BL Touch Mount | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/10079-60_DDX_BL_Touch_Mount_Universal.STL "Download DDX Universal BL Touch Mount STL file") |  |
|  | DDX Universal BL Touch Mount For Ender-6 | **Bondtech DDX v3 for Creality** |  | [Download](../../../downloads/STL/Creality/10079-60%20DDX-BL-Touch-Mount-for-Ender-6.STL "Download DDX Universal BL Touch Mount For Ender-6 STL file") |  |
|  | DDX EZABL 18mm Mount For Ender-6 | **Bondtech DDX v3 for Creality** |  | [Download](../../../downloads/STL/Creality/10079-64-DDX-EZABL-18mm-Mount-Ender-6.STL "Download DDX EZABL 18mm Mount For Ender-6 STL file") |  |
|  | DDX BLTouch Mount CR-10S Pro/V2/Max & Mosquito | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/10079-61_DDX_BLTouch_Mount_for_ProMosquito.STL "Download DDX BLTouch Mount CR-10S Pro/V2/Max & Mosquito STL file") |  |
|  | DDX BLTouch Mount Copperhead | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/10079-62_DDX_BLTouch_Mount_for_Copperhead.STL "Download DDX BLTouch Mount Copperhead STL file") |  |
|  | DDX 18mm EZABL Mount | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/10079-64_DDX_EZABL_18mm_Mount.STL "Download DDX 18mm EZABL Mount STL file") |  |
|  | DDX 12mm EZABL Mount | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/10079-63_DDX_EZABL_12mm_Mount.STL "Download DDX 12mm EZABL Mount STL file") |  |
|  | Community share - AutoLev Mount | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/AutoLev-mount.STL "Download Autolev mount STL model") |  |
|  | DDX 5015 Fan Holder | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/DDX_FDM_Fan_Holder_505015.STL "Download 5015 fan holder for Creality with DDX") |  |
|  | DDX 5015 Fan Shroud | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/DDX_Fan_Shroud_505015.STL "Download 5015 fan shroud for Creality with DDX STL model") |  |
|  | DDX **V3** 5015 Fan Shroud (for FDM) | **Bondtech DDX v3 for Creality** |  | [Download](../../../downloads/STL/Creality/DDX-V3_Fan_Shroud_5015_FDM.STL "Download DDX V3 5015 Fan Shroud") |  |
|  | Ender-5 Plus Bed Rod Holder | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/Bed_rod_holder_for_Ender-5-Plus.STL "Download bed rod holder for Creality Ender-5 Plus STL model") |  |
|  | PTFE/Capricorn Cutting Fixture | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/fixture-to-cut-DDX-PTFE-tube.stl "Download PTFE Cutting Fixture for DDX STL model") |  |
|  | CR-10S Pro Hotend Spacer for Capricorn tube | **Bondtech DDX for Creality** |  | [Download](../../../downloads/STL/Creality/CR-10_Pro_Max_Spacer.stl "Download Creality Pro Hotend Spacer for Capricorn Tube STL model") |  |
|  | Z-stop Adjuster For Ender-6 and Copperhead | **Bondtech DDX v3 for Creality** |  | [Download](../../../downloads/STL/Creality/Ender-6-z-end-stop-adjuster.STL "Download Z-stop Adjuster For Ender-6 and Copperhead STL model") |  |
|  | | | | | |
|  | Sensor add-on - Lever | Bondtech Upgrade Kit for Prusa i3 MK3 |  | [Download](../../../downloads/STL/Prusa/MK3sensoraddon/Lever.STL "Download Lever for Upgrade Kit for Prusa MK3 STL") |  |
|  | Sensor add-on - Sensor Cover | Bondtech Upgrade Kit for Prusa i3 MK3 |  | [Download](../../../downloads/STL/Prusa/MK3sensoraddon/SensorCover.STL "Download Sensor Cover for Upgrade Kit for Prusa MK3 STL") |  |
|  | Sensor add-on - Sensor Housing | Bondtech Upgrade Kit for Prusa i3 MK3 |  | [Download](../../../downloads/STL/Prusa/MK3sensoraddon/SensorHousing.STL "Download Sensor Housing for Upgrade Kit for Prusa MK3 STL") |  |
|  | | | | | |
|  | X-Carriage MK3 MK3S Bear | Bondtech Upgrade Kit for Prusa i3 |  | [Download](../../../downloads/STL/Prusa/bondtech_x_carriage_mk3_mk3s_bear.stl "Download X-Carriage MK3 MK3S Bear for Upgrade Kit for Prusa STL") |  |
|  | X-Carriage R2 MK2.5S | Bondtech Upgrade Kit for Prusa i3 |  | [Download](../../../downloads/STL/Prusa/X-carriage%28R2%29_Bondtech_MK2.5s.STL "Download X-Carriage R2 MK2.5S for Upgrade Kit for Prusa STL") |  |
|  | X-Carriage R2 MK3S | Bondtech Upgrade Kit for Prusa i3 |  | [Download](../../../downloads/STL/Prusa/X-Carriage%28R2%29_bondtech_MK3s.stl "Download X-Carriage R2 MK3S for Upgrade Kit for Prusa STL") |  |
|  | X-Carriage R2 Rear | Bondtech Upgrade Kit for Prusa i3 |  | [Download](../../../downloads/STL/Prusa/X-Carriage_Rear%28R2%29.stl "Download X-Carriage R2 Rear for Upgrade Kit for Prusa STL") |  |
|  | | | | | |
|  | Filament Sensor - Lever | Bondtech Upgrade Kit for Prusa i3 MK3S |  | [Download](../../../downloads/STL/Prusa/MK3sSensorParts/Lever.STL "Download Lever for Upgrade Kit for Prusa MK3S STL") |  |
|  | Filament Sensor - Filament Sensor Cover | Bondtech Upgrade Kit for Prusa i3 MK3S |  | [Download](../../../downloads/STL/Prusa/MK3sSensorParts/FilamentSensorCover.STL "Download Filament Sensor Cover for Upgrade Kit for Prusa MK3S STL") |  |
|  | Filament Sensor - Steel Ball Holder | Bondtech Upgrade Kit for Prusa i3 MK3S |  | [Download](../../../downloads/STL/Prusa/MK3sSensorParts/SteelBallHolder.STL "Download Steel Ball Holder for Upgrade Kit for Prusa MK3S STL") |  |
|  | | | | | |
|  | Shim Rev1 | Bondtech Dual Direct Upgrade Kit for Raise3D |  | [Download](../../../downloads/STL/Raise3D/15061_Shim_Raise3D_Rev1.STL "Download Shim STL for DualDirect Upgrade Kit for Raise3D") |  |
|  | Shim Rev2 | Bondtech Dual Direct Upgrade Kit for Raise3D |  | [Download](../../../downloads/STL/Raise3D/15062_Shim_Raise3D_Rev2.STL "Download Shim STL for DualDirect Upgrade Kit for Raise3D") |  |
|  | | | | | |
|  | BLtouch Holder | Bondtech Upgrade Kit for Wanhao D9 |  | [Download](../../../downloads/STL/Wanhao/Wanhao_D9_BLtouch_holder_MK2.stl "Download BLtouch Holder for Bondtech Upgrade Kit for Wanhao D9 STL") |  |
|  | Cooling Fan Adapter | Bondtech Upgrade Kit for Wanhao i3+ |  | [Download](../../../downloads/STL/Wanhao/Wanhao_I3plus_Cooling_fan_Adapter.stl "Download Cooling Fan Adapter for Bondtech Upgrade Kit for Wanhao i3+ STL") |  |

[Can you send me STEP models?](#accordion-item-can-you-send-me-step-models?)

### STEP files > Download dummy geometries inside ZIP archives

---

---

|  | Bondtech Product | Variation | AddOns |  | STEP |  |
| --- | --- | --- | --- | --- | --- | --- |
|  | LGX Extruder | Direct Drive | Copperhead screw mount |  | [Download](../../../wp-content/uploads/2021/01/LGX-DD-Copperhead-ScrewMount.zip "Download LGX Direct Drive with Copperhead screw mount hotend STEP") |  |
|  | LGX Extruder | For Flexibles | Right Hand side heatsink and fan |  | [Download](../../../wp-content/uploads/2021/01/LGX-FF-RH-heatsink.zip "Download LGX For Flexibles with Left-hand side heatsink and fan STEP") |  |
|  | LGX Extruder | For Flexibles | Left Hand side heatsink and fan |  | [Download](../../../wp-content/uploads/2021/01/LGX-FF-LH-heatsink.zip "Download LGX For Flexibles with Right Hand side heatsink and fan STEP") |  |
|  | | | | | | |
|  | Drive Gears | 1.75 / 5.00 mm | -- |  | [Download](../../../downloads/STEP/Drivegear_1.75-5.0.zip "Download Drive Gear 1.75/5.0 mm STEP") |  |
|  | Drive Gears | 1.75 / 8.00 mm | -- |  | [Download](../../../downloads/STEP/Drivegear_1.75-8.0.zip "Download Drive Gear 1.75/8.0 mm STEP") |  |
|  | Drive Gears | 2.85 / 8.00 mm | -- |  | [Download](../../../downloads/STEP/Drivegear_3.0-8.0.zip "Download Drive Gear 2.85/8.0 mm STEP") |  |
|  | | | | | | |
|  | BMG Extruder | Standard (RH) | -- |  | [Download](../../../downloads/STEP/BMG_Extruder_RH_STEP.zip "Download BMG Standard STEP") |  |
|  | BMG Extruder | Mirrored (LH) | -- |  | [Download](../../../downloads/STEP/BMG_Extruder_LH_STEP.zip "Download BMG Mirrored STEP") |  |
|  | BMG Extruder | Standard (RH) | with ALU Mount |  | [Download](../../../downloads/STEP/BMG_RH_With_ALUMount.zip "Download BMG Standard With ALU Mount STEP") |  |
|  | BMG Extruder | Mosquito (BMG-M) | with Mosquito hotend |  | [Download](../../../downloads/STEP/BMG-M_Extruder.zip "Download BMG-M STEP") |  |
|  | | | | | | |
|  | BMG-X2 Dual Extruder | CC18 | -- |  | [Download](../../../downloads/STEP/BMG-X2_CC18_STEP.zip "Download BMG-X2 CC18 STEP") |  |
|  | BMG-X2 Dual Extruder | CC20 | -- |  | [Download](../../../downloads/STEP/BMG-X2_CC20_STEP.zip "Download BMG-X2 CC20 STEP") |  |
|  | BMG-X2 Dual Extruder | CC20 | with Cyclops Aqua |  | [Download](../../../downloads/STEP/BMG-X2-CC20_CyclopsAqua.zip "Download BMG-X2 CC20 with Cyclops Aqua STEP") |  |
|  | BMG-X2 Dual Extruder | Mosquito (BMG-X2-M) | -- |  | [Download](../../../downloads/STEP/BMG-X2-M.zip "Download BMG-X2-M STEP") |  |
|  | BMG-X2 Dual Extruder | Mosquito (BMG-X2-M) | with Hotends |  | [Download](../../../downloads/STEP/BMG-X2-M_WithHotends.zip "Download BMG-X2-M with hotends STEP") |  |
|  | | | | | | |
|  | QR Extruder | 1.75mm Standard (RH) | -- |  | [Download](../../../downloads/STEP/Bondtech_QR_1.75-RH.zip "Download QR 1.75mm Standard STEP") |  |
|  | QR Extruder | 1.75mm Mirrored (LH) | -- |  | [Download](../../../downloads/STEP/Bondtech_QR_1.75-LH.zip "Download QR 1.75mm Mirrored STEP") |  |
|  | QR Extruder | 3.00mm Standard (RH) | -- |  | [Download](../../../downloads/STEP/Bondtech_QR_3.0-RH.zip "Download QR 3.00mm Standard STEP") |  |
|  | QR Extruder | 3.00mm Mirrored (LH) | -- |  | [Download](../../../downloads/STEP/Bondtech_QR_3.0_LH.zip "Download QR 3.00mm Mirrored STEP") |  |
|  | | | | | | |
|  | QR-M Extruder | 1.75mm Standard (RH) | -- |  | [Download](../../../downloads/STEP/QRM_1.75_STD.zip "Download QR-M 1.75mm Standard STEP") |  |
|  | QR-M Extruder | 1.75mm Mirrored (LH) | -- |  | [Download](../../../downloads/STEP/QRM_1.75_MIRRORED.zip "Download QR-M 1.75mm Mirrored STEP") |  |
|  | QR-M Extruder | 3.00mm Standard (RH) | -- |  | [Download](../../../downloads/STEP/QRM_3.0_STD.zip "Download QR-M 3.00mm Standard STEP") |  |
|  | QR-M Extruder | 3.00mm Mirrored (LH) | -- |  | [Download](../../../downloads/STEP/QRM_3.0_MIRRORED.zip "Download QR-M 3.00mm Mirrored STEP") |  |
|  | | | | | | |
|  | Sensor Housing for Upgrade Kit | Prusa i3 MK2.5 / MK3 | -- |  | [Download](../../../downloads/STEP/MK3s_Sensor_Add-On.zip "Download Sensor Add-On housing STEP") |  |
|  | | | | | | |
|  | DDX Direct Drive eXtruder | no adapters included | -- |  | [Download](../../../downloads/STEP/Bondtech_DDX.zip "Download DDX STEP") |  |
|  | DDX Direct Drive eXtruder V3 | no adapters included | -- |  | [Download](../../../downloads/STEP/EXT-KIT-77-V3%20DDX.zip "Download DDX V3 STEP") |  |

[Can you send me Print Profiles?](#accordion-item-can-you-send-me-print-profiles?)

### Print Profiles > Download Print Profiles inside ZIP archives

---

---

|  | Bondtech Product | Extruder Type |  | Slicer | Printer | Material |  | Profile |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | **DDX Extruder** | Direct |  | **Cura** | Creality CR-10S Pro | PLA |  | [Download](https://bondtechab-my.sharepoint.com/:u:/g/personal/martin_bondtech_se/EUh3c6ASDAtCjcLMtm7UWKMBN-AHW9vbZAiKb_2SAPe0IQ?e=uCShtz "Download a Print Profile for the DDX") |  |
|  | | | | | | | | | |
|  | **DDX Extruder** | Direct |  | **Prusa** | Creality CR-10S Pro | PLA |  | [Download](https://bondtechab-my.sharepoint.com/:u:/g/personal/martin_bondtech_se/EeB9oAn0lLlNtkTDLVoHikQBKFhU6RgmDg-dhWybOcIwYA?e=1KwEO3 "Download a Print Profile for the DDX") |  |

### You still have unanswered questions?

[Click here](../../../contact/index.html "Contact Forms") to access the contact forms to contact us.
