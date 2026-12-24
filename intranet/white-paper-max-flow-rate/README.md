<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://www.bondtech.se/intranet/white-paper-max-flow-rate/ from 2026-12-24. Text and pictures belong to Bondtech AB.

# How to increase hotends' melt capacity using 3 key nozzle features

![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDIwIiBoZWlnaHQ9IjU3NCIgdmlld0JveD0iMCAwIDEwMjAgNTc0Ij48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBzdHlsZT0iZmlsbDojY2ZkNGRiO2ZpbGwtb3BhY2l0eTogMC4xOyIvPjwvc3ZnPg==)

## White Paper

# **Increasing Melt Capacity with 3 key nozzle features**

*Published on* **24th September 2021**

**Abstract**
Discover how to raise the limits of filament 3D printing speed dependent on thermodynamics and hotends maximal melt capacity based on tests and analysis that evaluate the influence of nozzle size, temperature and inlet geometry on the volumetric Flow Rate.

[Jump to Introduction](#introduction)[Jump to Test Results](#results)[Jump to Conclusion](#conclusions)

### Introduction

> ##### Background
>
> Desktop 3D printers are getting big and bigger. 3D prints follow up. But big usually comes with slow. While there is a rush to find new ways to print faster, there are also many limitations imposed by mechanics, data processing and thermodynamics. Better kinematics, faster mainboards, and higher melt capacity hotends have been at the core of latest improvements.
>
> An acknowledgement of Carl Beck and his 2016’s 3DSolex’s Core Heating nozzles impact on melt capacity led to an improvement and optimization of this technology and the development of the Bondtech CHT® Core Heating Technology that is a main subject of this study in what regards to an alternative inlet geometry of the nozzles.
>
> ##### Problem Description
>
> How to raise the limits imposed by thermodynamics on the hotend’s melt capacity?
>
> This study turns to a specific element of the equation, the nozzle, to find out what is the amount of its influence on the melt capacity of a hotend, and focus especially on the size, the temperature and the inlet geometry of the nozzle.
>
> ##### Purpose
>
> To find out how much the orifice diameter, the temperature and the optimized inlet geometry of the nozzle impact the limits imposed by thermodynamics on the melt capacity of a hotend.

### DESCRIBING THE TEST PROTOCOL

###### What are we testing?

The test protocol is used to measure the impact of the nozzle size, temperature, and inlet geometry on the hotend melt capacity by measuring the achieved max Volumetric Flow Rates of each nozzle temperature / size / type combination.

###### Who produced prior useful information?

This test protocol was inspired by Slice Engineering’s “Mosquito Magnum+ 1.75 Maximum Practical Flow Rate Test” White Paper; calculates Volumetric Flow rate according to Slic3r’s Advanced Flow Math to match with Prusa’s Slicer; and uses as starting points for testing, the nozzle and bed temperatures recommended by the materials’ manufacturer.

###### How is the protocol implemented?

1. The protocol starts on an Excel spreadsheet. This document has different pages each devoted to a specific nozzle orifice diameter. In each page, snippets of G-code – grouping 10 consecutive target Volumetric Flow Rates paced at 0.5mm3/s – are calculated from a target layer height, extrusion width and starting Flow Rate.- The G-code is pasted on the Slicer’s “Before layer change G-code” Custom G-code section.- This calculated code inserted in the slicing process creates the growing percental jumps in “Speed For Print Moves” that correspond to 0.5mm3/s Flow Rate marginal increase for each 2mm of part height.- A specific solid geometry with 20mm in height is sliced in vase mode using the same base print profile.- For each print, the only profile’s parameters that are subject to change are the layer height, extrusion width, nozzle orifice diameter and temperature.- The part is 3d printed using the selected material for each combination of nozzle temperature (T; T+20; or T+40); nozzle diameter (0.6; 0.8; 1.0; 1.4; or 1.8 mm); and nozzle inlet geometry (standard or CHT inlet).

These 3 nozzle temperature settings to test are indexed to T, where T is the Nozzle Temperature recommended by the materials’ manufacturer

The printed parts are inspected using 2 different criteria to identify a failure:

1. Was there any layer that showed poor layer adhesion or warping? Answering Yes identifies a failure.- Is there any layer showing visible signs of under extrusion? Answering Yes identifies a failure.

If a part is successfully printed – no failure is identified – a new part follows using the next Flow Rate interval. The occurrence of a failure ends the test series. The max Volumetric Flow Rate achieved is determined by identifying at which layer the first failure occurred. That layer is associated to a specific Flow Rate that becomes the max Volumetric Flow Rate of the (nozzle size / type / temperature and material) combination.

The results are stored in data tables that are used to create the comparison charts and support the conclusions.

[Equipment / Setup](#accordion-item-equipment-/-setup)

|  |  |
| --- | --- |
| Printer: | Prusa i3 MK3s |
| Printhead: | LGX® Shortcut Copperhead™  (a.k.a. LGX® FF or LGX® For Flexibles) |
| Nozzles: | 0.6, 0.8, 1.0, 1.4, 1.8 Brass / CHT |
||  |  |
| --- | --- |
| Slicer: | PrusaSlicer 2.3.1 |
| Heater: | Bondtech® 50W |
| Ambient temperature: | 23°C |
| Flow Rate Calculus: | [Slic3r’s FlowMath](https://manual.slic3r.org/advanced/flow-math "Slic3r's FlowMath") |

#### **Why** Was This Setup Chosen

The Prusa i3 MK3S was chosen for being within the top sold models and for belonging to such a reliable and well supported ecosystem of hardware, firmware and slicer software.

The LGX® extruder was a choice decided by its balance between grip power and push force and capacity for repeatability, both contributing for the reliability of the max Volumetric Flow Rate analysis.

The Copperhead™ hot block was selected for its known melt capacity and good performance, at the low end of blocks capable to support high flow applications.

The Bondtech 50W was selected to improve on the stock setup heating capacity in order to avoid the heater being a limitation.

![](../../wp-content/uploads/2021/09/BondtechCHT-TestSetup-6456-2500px.jpg)

[Test Material](#accordion-item-test-material)

![](../../wp-content/uploads/2021/09/BondtechCHT-MeltCapacityWhitePaperTestProtocol-6460-2500px.jpg)

|  |  |
| --- | --- |
| Material: | X-PLA |
| Diameter: | 1.75 mm |
| Color: | Black |
| Manufacturer: | add:north |
| Features: | X-PLA is a unique PLA-mix developed by **add:north**. It’s produced using 100% biodegradable material and has a high impact resistance, zero brittleness and an unbeatable surface finish. |

#### **Why** Was This Material Chosen

PLA is one of the most popular non-abrasive materials. It was selected for the study to be relevant to as much people as possible, and apply to the most frequent applications.

[Print / Slicer Settings](#accordion-item-print-/-slicer-settings)

Starting print temperature (T), set according to manufacturer recommended print settings for the specific filament.
205°C for X-PLA.

|  |  |
| --- | --- |
| Temperature: | T; T+20; T+40 |
| Fan speed: | 100% |
| Spiral vase: | Yes |
| Extrusion width: | 0.9; 1.4; 1.5; 1.68; and 2.16mm |
| Layer height: | 0.48; 0.68; 0.80; 0.70; and 0.90mm |
||  |  |
| --- | --- |
| Layer change .gcode: | used to increase flow rate every 2 mm on a 20mm high object. |

#### **Why** Was This Setup Chosen

The extrusion width and layer height are chosen to optimize the relation between print speed and part cooling to reduce their impact in the equation.

Small nozzles require higher print speed to achieve target volumetric flow rate and therefore increased extrusion width and layer height help to reduce the printer kinematics impact on the test results.

The layer changing G-code was used to minimize the tests time consumption, allowing to sample multiple Volumetric Flow Rates in each test object.

[![](../../wp-content/uploads/2021/09/Excel-CodeGenerator.jpg)

Example Excel G-code Generator Page](../../wp-content/uploads/2021/09/Excel-CodeGenerator.jpg "Example Excel G-code Generator Page")

[![](../../wp-content/uploads/2021/09/PrusaSlicer-plater.jpg)

Prusa Slicer - plater](../../wp-content/uploads/2021/09/PrusaSlicer-plater.jpg "Prusa Slicer - plater")

[![](../../wp-content/uploads/2021/09/PrusaSlicer-printsettings.jpg)

Prusa Slicer - print settings](../../wp-content/uploads/2021/09/PrusaSlicer-printsettings.jpg "Prusa Slicer - print settings")

[![](../../wp-content/uploads/2021/09/PrusaSlicer-filamentsettings.jpg)

Prusa Slicer - filament settings](../../wp-content/uploads/2021/09/PrusaSlicer-filamentsettings.jpg "Prusa Slicer - filament settings")

[![](../../wp-content/uploads/2021/09/PrusaSlicer-printersettings.jpg)

Prusa Slicer - printer settings](../../wp-content/uploads/2021/09/PrusaSlicer-printersettings.jpg "Prusa Slicer - printer settings")

[Test Objects](#accordion-item-test-objects)

[![](../../wp-content/uploads/2021/09/TestObjectJPG.jpg)

Melt Capacity White Paper - Test Object](../../wp-content/uploads/2021/09/TestObjectJPG.jpg "Melt Capacity White Paper - Test Object")

[![](../../wp-content/uploads/2021/09/Bondtech-CHT%E2%84%A2-test-opject-printed-6467-2500px.jpg)

Bondtech CHT™ Melt Capacity White Paper - Test Object](../../wp-content/uploads/2021/09/Bondtech-CHT%E2%84%A2-test-opject-printed-6467-2500px.jpg "Bondtech CHT™ Melt Capacity White Paper - Test Object")

The test objects, printed using all different nozzle orifice diameters, are single wall perimeters made from printing in vase mode a model created as a flat solid body with 20mm in height, featuring multiple curves at different distances from each other.

#### **Why** Was This Model Chosen

The test object model was designed to put layer adhesion – with the curved sections – and max print speed – with the long straight path – under stress and test. Because it is printed using vase mode, its perimeter length was designed long enough to allow the necessary time for the material to cool down before a new layer is deposited, even when pushing a lot of material.

### VOLUMETRIC FLOW RATE TEST RESULTS

[![](../../wp-content/uploads/2021/09/Standard-vs-CHT-205C-gain.jpg)

Volumetric Flow Rate achieved using a Copperhead™ Hot Block and temperature set to 205°C](../../wp-content/uploads/2021/09/Standard-vs-CHT-205C-gain.jpg "Volumetric Flow Rate achieved using a Copperhead™ Hot Block and temperature set to 205°C")

[![](../../wp-content/uploads/2021/09/Standard-vs-CHT-225C-gain.jpg)

Volumetric Flow Rate achieved using a Copperhead™ Hot Block and temperature set to 225°C](../../wp-content/uploads/2021/09/Standard-vs-CHT-225C-gain.jpg "Volumetric Flow Rate achieved using a Copperhead™ Hot Block and temperature set to 225°C")

[![](../../wp-content/uploads/2021/09/Standard-vs-CHT-245C-gain.JPG.jpg)

Volumetric Flow Rate achieved using a Copperhead™ Hot Block and temperature set to 245°C](../../wp-content/uploads/2021/09/Standard-vs-CHT-245C-gain.JPG.jpg "Volumetric Flow Rate achieved using a Copperhead™ Hot Block and temperature set to 245°C")

Above are the summary charts, divided by nozzle temperature, with the results achieved with our “Max Volumetric Flow Rate Before Failure” tests showing the combined effect of nozzle orifice diameter and inlet geometry.

Below you can navigate all the result details of each test and check pictures of all samples created along the process. This information also provides useful intel on how to use the nozzle variables to improve build throughput.

Test Details : X-PLA @ 205°C

|  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nozzle : | | Bondtech® Brass | | | | | | | | |
| Nozzle Size Extrusion Width (mm) Layer Height (mm) Speed (mm/s) Volumetric Flow Rate (mm3/s) | | | | |
| **0.6** | 0.90 | 0.48 | 51 | **19.5** |
| **0.8** | 1.40 | 0.68 | 29.3 | **25** |
| **1.0** | 1.50 | 0.80 | 19.8 | **21** |
| **1.4** | 1.68 | 0.70 | 19.6 | **21** |
| **1.8** | 2.16 | 0.90 | 11.9 | **21** |

|  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nozzle : | | Bondtech CHT® Brass | | | | | | | | |
| Nozzle Size Extrusion Width (mm) Layer Height (mm) Speed (mm/s) Volumetric Flow Rate (mm3/s) | | | | |
| **0.6** | 0.90 | 0.48 | 79.7 | **30.5** |
| **0.8** | 1.40 | 0.68 | 38.1 | **32.5** |
| **1.0** | 1.50 | 0.80 | 34.3 | **36.5** |
| **1.4** | 1.68 | 0.70 | 36 | **38.5** |
| **1.8** | 2.16 | 0.90 | 22.9 | **40.5** |

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-060-6507-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-060-6507-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-080-6504-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-080-6504-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-100-6489-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-100-6489-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-140-6485-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-140-6485-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-180-6508-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-180-6508-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-060-6477-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-060-6477-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-080-6491-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-080-6491-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-100-6490-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-100-6490-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-140-6484-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-140-6484-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-180-6509-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-B-CHT-FF-XPLA-180-6509-2500px-scaled.jpg)

Test Details : X-PLA @ 225°C

|  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nozzle : | | Bondtech® Brass | | | | | | | | |
| Nozzle Size Extrusion Width (mm) Layer Height (mm) Speed (mm/s) Volumetric Flow Rate (mm3/s) | | | | |
| **0.6** | 0.90 | 0.48 | 52.3 | **20** |
| **0.8** | 1.40 | 0.68 | 30.5 | **26** |
| **1.0** | 1.50 | 0.80 | 23.1 | **24.5** |
| **1.4** | 1.68 | 0.70 | 22.9 | **24.5** |
| **1.8** | 2.16 | 0.90 | 13 | **23** |

|  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nozzle : | | Bondtech CHT® Brass | | | | | | | | |
| Nozzle Size Extrusion Width (mm) Layer Height (mm) Speed (mm/s) Volumetric Flow Rate (mm3/s) | | | | |
| **0.6** | 0.90 | 0.48 | 86.3 | **33** |
| **0.8** | 1.40 | 0.68 | 44.6 | **38** |
| **1.0** | 1.50 | 0.80 | 36.2 | **38.5** |
| **1.4** | 1.68 | 0.70 | 36.4 | **39** |
| **1.8** | 2.16 | 0.90 | 23.4 | **41.5** |

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-060-6501-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-060-6501-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-080-6519-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-080-6519-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-100-6520-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-100-6520-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-140-6479-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-140-6479-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-180-6505-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-180-6505-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-060-6502-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-060-6502-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-080-6496-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-080-6496-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-100-6487-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-100-6487-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-140-6510-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-140-6510-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-180-6506-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-B-CHT-FF-XPLA-180-6506-2500px-scaled.jpg)

Test Details : X-PLA @ 245°C

|  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nozzle : | | Bondtech® Brass | | | | | | | | |
| Nozzle Size Extrusion Width (mm) Layer Height (mm) Speed (mm/s) Volumetric Flow Rate (mm3/s) | | | | |
| **0.6** | 0.90 | 0.48 | 56.2 | **21.5** |
| **0.8** | 1.40 | 0.68 | 34.6 | **29.5** |
| **1.0** | 1.50 | 0.80 | 24 | **25.5** |
| **1.4** | 1.68 | 0.70 | 23.3 | **25** |
| **1.8** | 2.16 | 0.90 | 13.3 | **23.5** |

|  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nozzle : | | Bondtech CHT® Brass | | | | | | | | |
| Nozzle Size Extrusion Width (mm) Layer Height (mm) Speed (mm/s) Volumetric Flow Rate (mm3/s) | | | | |
| **0.6** | 0.90 | 0.48 | 92.8 | **35.5** |
| **0.8** | 1.40 | 0.68 | 44.6 | **38** |
| **1.0** | 1.50 | 0.80 | 35.8 | **38** |
| **1.4** | 1.68 | 0.70 | 40.2 | **43** |
| **1.8** | 2.16 | 0.90 | 24.9 | **44** |

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-060-6499-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-060-6499-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-080-6497-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-080-6497-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-100-6515-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-100-6515-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-140-6481-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-140-6481-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-180-6513-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-Brass-FF-XPLA-180-6513-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-060-6500-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-060-6500-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-080-6498-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-080-6498-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-100-6483-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-100-6483-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-140-6480-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-140-6480-2500px-scaled.jpg)

[![](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-180-6514-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N245-B-CHT-FF-XPLA-180-6514-2500px-scaled.jpg)

### Differential Analysis

This is another way to look at the same results using the same data to find answers to the question:
What is the impact each variable brings on its own to the increase of “Max Volumetric Flow Rate Before Failure”?

#### Orifice Diameter Volumetric Flow Rate Gain (%)

(using +0.4mm steps)

Average increase : **+6.2%**

[![](../../wp-content/uploads/2021/09/Incremental-NozzleSize.jpg)

Orifice Diameter related Volumetric Flow Rate gain (%)](../../wp-content/uploads/2021/09/Incremental-NozzleSize.jpg "Orifice Diameter related Volumetric Flow Rate gain (%)")

When using the same nozzle temperature and inlet geometry what happens to the maximum Volumetric Flow Rate when we raise nozzle orifice diameter from 0.6 to 1.0; from 1.0 to 1.4; and from 1.4 to 1.8mm. Values presented are the marginal percentual variations.

|  | 205°C | 225°C | 245°C |
| --- | --- | --- | --- |
| standard   **0.6 to 1.0 mm** | +7.7% | +22.5% | +18.6% |
| standard   **1.0 to 1.4 mm** | +0.0% | +0.0% | -2.0% |
| standard   **1.4 to 1.8 mm** | +0.0% | -6.1% | -6.0% |
| CHT   **0.6 to 1.0 mm** | +19.7% | +16.7% | +7.0% |
| CHT   **1.0 to 1.4 mm** | +5.5% | +1.3% | +13.2% |
| CHT   **1.4 to 1.8 mm** | +5.2% | +6.4% | +2.3% |

#### Temperature Volumetric Flow Rate Gain (%)

(using +20°C steps)

Average increase : **+6.8%**

[![](../../wp-content/uploads/2021/09/Incremental-NozzleTemperature.jpg)

Temperature related Volumetric Flow Rate gain (%)](../../wp-content/uploads/2021/09/Incremental-NozzleTemperature.jpg "Temperature related Volumetric Flow Rate gain (%)")

When using the same nozzle orifice diameter and inlet geometry what happens to the maximum Volumetric Flow Rate when we raise nozzle temperature from 205 to 225; and from 225 to 245°C. Values presented are the marginal percentual variations.

|  | 0.6mm | 0.8mm | 1.2mm | 1.4mm | 1.8mm |
| --- | --- | --- | --- | --- | --- |
| standard   **205 to 225°C** | +2.6% | +4.0% | +16.7% | +16.7% | +9.5% |
| standard   **225 to 245°C** | +7.5% | +13.5% | +4.1% | +2.0% | +2.2% |
| CHT   **205 to 225°C** | +8.2% | +16.9% | +5.5% | +1.3% | +2.5% |
| CHT   **225 to 245°C** | +7.6% | +0.0% | -1.3% | +10.3% | +6.0% |

#### Inlet Geometry Volumetric Flow Rate Gain (%)

(changing from standard to CHT)

Average increase : **+63.1%**

[![](../../wp-content/uploads/2021/09/Incremental-NozzleInletGeometry.jpg)

Inlet geometry related Volumetric Flow Rate gain (%) compared to standard nozzle.](../../wp-content/uploads/2021/09/Incremental-NozzleInletGeometry.jpg "Inlet geometry related Volumetric Flow Rate gain (%) compared to standard nozzle.")

When using the same nozzle temperature and nozzle orifice diameter what happens to the maximum Volumetric Flow Rate when we change the inlet geometry from standard to the new CHT. Values presented are the marginal percentual variations.

|  | 205°C | 225°C | 245°C |
| --- | --- | --- | --- |
| 0.6mm   **Standard to CHT** | +56.4% | +65.0% | +65.1% |
| 0.8mm   **Standard to CHT** | +30.0% | +46.2% | +28.8% |
| 1.0mm   **Standard to CHT** | +73.8% | +57.1% | +49.0% |
| 1.4mm   **Standard to CHT** | +83.3% | +59.2% | +72.0% |
| 1.8mm   **Standard to CHT** | +92.9% | +80.4% | +87.2% |

### VOLUMETRIC FLOW RATE TESTS DISCUSSION

[Accuracy / Repeatability](#accordion-item-accuracy-/-repeatability)

To pursue a good level of accuracy and repeatability several test parameters were stabilized.

* Fixed variables;* Quality filament used;* Same setup, swap one parameter makes clear improvement;* All tests done with the same MK3S unit.

Every printer has a different fingerprint. Tests with two different units were made and when compared showed slightly different results even though they are seemingly the same. This may be due to tolerances of components, quality of materials, and/or assembly processes. For this reason a single printer was selected and the same hardware was used on all tests, only changing nozzles.

[“Acceptable quality”](#accordion-item-“acceptable-quality”)

There is currently no industry standard for determining good / acceptable quality of a print. Together with the results above, we present 2 or 3 printed test objects showing the results from the progressive increase of Flow Rate until quality degrades from “good” to failure.

The results presented in the tables and charts are measured and registered at the point when **any** abnormalities occur, such as signs of under extrusion or insufficient interlayer adhesion resulting in part warping.

Some test sets that presented results seemingly abnormal were repeated for confirmation.

[“Cool Center Effect”](#accordion-item-“cool-center-effect”)

Filament pushed out too fast through larger nozzles tends to not properly get its core heated up and is extruded “cold”. Slice Engineering refers to this as “The cool center effect” in their “Mosquito Magnum+ 1.75 Maximum Practical Flow Rate Test ” White Paper. This leads to poor perimeter and layer adhesion.

The results of this study, and the examination of the printed test parts, show that Bondtech CHT® nozzles increase performance with larger nozzles, while standard nozzles suffer from growing “layer bonding issues”.

See example in the following image (click to zoom in) >

This can be explained by the absence of the “cool center effect” on the Bondtech CHT® nozzles as their three inlet channels split the filament and melt it down from the center.

[![](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-180-6505-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N225-Brass-FF-XPLA-180-6505-2500px.jpg)

[“Heated Bed Effect”](#accordion-item-“heated-bed-effect”)

The print tests are performed with filament manufacturer’s recommended print setting as a starting point. For X-PLA, 205°C on the nozzle and 70°C on the bed is **add:north**‘s recommendation.

During visual inspections of the parts it is clear the bed temperature has a big impact on the first layers bonding. Even with the part cooling fan set on max, the lower layers of the print maintain a higher temperature that improves the bonding between them, avoiding failures that may occur further up, away from the bed.

This effect is mostly evident when a series of printed test parts show “good” sections of lower layers in between top and middle layers showing failures.

See example in the following image (click to zoom in) >

[![](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-100-6489-2500px-scaled.jpg)](../../wp-content/uploads/2021/09/PrintTestResults-N205-Brass-FF-XPLA-100-6489-2500px.jpg)

[Limitations](#accordion-item-limitations)

This study does not address any other nozzle related impact source – outlet geometry; material; surface coating, etc. – and its implementation is focused on a specific hardware setup based on the Prusa MK3S 3D printer and the LGX® Shortcut Copperhead™ printhead with a 50W Bondtech® heater.

The test protocol implementation only covers printing using vase mode, in a continuous way, without retractions or non-print moves (travel).
The study findings depend on visual inspection of the parts and do not include any sort of part mechanical or chemical properties analysis.

The results were also constrained by other factors. Check “Part Cooling Capacity” below.

[Part Cooling Capacity](#accordion-item-part-cooling-capacity)

It is noticeable in the study that part cooling capacity becomes a limitation when the Volumetric Flow Rates tested reach values close to 40mm3/s. The evidence is an unexpected decline or reversal of the marginal gains when reaching those top Flow Rate combinations. Failures observed then are consistent with swelling and wobbling caused by too slow cool down of the deposited material.

### Conclusions

**Lessons from the study**

Nozzle orifice diameter and temperature have a positive impact on increasing the melt capacity of a hotend.

For high flow applications using standard inlet geometries with this setup, the 0.8mm orifice diameter is the sweet spot.

The change from standard to CHT inlet geometry has a significant impact on the growth of melt capacity and it is very scalable with no specific sweet spots identified on what regards to nozzle orifice diameter.

The heated bed has a positive impact on the reliability of the extrusion, especially on the lower layers. This effect can be used to push higher the Volumetric Flow Rate on low and flat parts.

> To check out the Bondtech CHT nozzles [click here](https://test.bondtech.se/product-category/nozzles/bondtech-nozzles/bondtech-cht/ "High Flow Bondtech CHT Nozzles").

###

**How to Increasing Melt Capacity with 3 key nozzle features**

Selecting the right nozzle orifice diameter for a specific application and using the CHT inlet geometry is the starting point. On high flow applications, where the limits of the hotend are reached, overshooting the nozzle temperature above the manufacturer’s recommendation is also required to compensate for the additional intake of cold material into the hot block and nozzle.

The right combination of these 3 factors will push up the current limits of the hotend, and the gains can be very relevant and even surprising.

#### APPENDIX

Download documents and other files used to prepare and perform the tests on this **White Paper**.

[Download .stl](../../downloads/FlowRateTestProtocol/Section-Solid_H20.zip)
> STL File

Archive with the mesh of the test object

[Download .xlsx](../../downloads/FlowRateTestProtocol/WhitePaper-IncreasingMeltCapacityWith3KeyNozzleFeatures.zip)
> Excel File

Archive with the spreadsheet with the G-code generator.

[Download .gcode](../../downloads/FlowRateTestProtocol/FlowRate_G-Codes_X-PLA.zip)
> G-code Files

Archive with the collection of the g-code files.

[Download .3MF](../../downloads/FlowRateTestProtocol/PrusaSlicer_Project_files.zip)
> Project Files

Archive with the collection of Prusa Slicer Projects.

##### Want to know more?

Register yourself or login to leave a Question, Reply or Comment in the section below.

If you didn't already, you can also **[subscribe to our newsletter](../../contact/index.html "Subsribe to our newsletter")** to receive the short updates about our new products, updates or technology on your mailbox.

**Thank you : )**

## Latest Bondtech Blog Posts

[![](../../wp-content/uploads/2025/12/bondtech_UPG01PRS41804_Founders_Edition_INDX_For_CORE_One_8-tools_DSC0552_3750x2500-2048x1366.jpg)](../../2026/07/29/indx-hardened-nozzles-update/index.html)

Bondtech INDX NEWS

##### [INDX – Hardened Nozzles Update](../../2026/07/29/indx-hardened-nozzles-update/index.html)

July 29, 2026

Dear customers, You backed the INDX before anyone had one in their hands, and we deeply appreciate you putting your faith in our new product. [...]

[![](../../wp-content/uploads/2026/01/Bondtech_Production_Floor_0104-2048x1024.jpg)](../../2026/01/23/all-duties-included-at-checkout-for-us-customers/index.html)

NEWS

##### [All Duties Included at Checkout for US Customers](../../2026/01/23/all-duties-included-at-checkout-for-us-customers/index.html)

January 23, 2026

A smoother shopping experience for our customers in the US We’re happy to share an update that makes shopping with us even easier. To improve [...]

[![](../../wp-content/uploads/2025/10/NewExchangePolicy_banner-2048x1144.jpg)](../../2025/10/08/new-currency-exchange-policy/index.html)

NEWS

##### [New Currency Exchange Policy](../../2025/10/08/new-currency-exchange-policy/index.html)

October 8, 2025

[![](../../wp-content/uploads/2025/09/Good-Things-Take-Time_Header-2048x1166.jpg)](../../2025/09/26/good-things-take-time/index.html)

Bondtech INDX

##### [Good Things Take Time](../../2025/09/26/good-things-take-time/index.html)

September 26, 2025

[![](../../wp-content/uploads/2025/08/Import-Tariffs-and-VAT-Header_v04.jpg)](../../2025/09/02/why-extra-costs-may-apply-to-your-order/index.html)

LEARN

##### [Why Extra Costs May Apply to Your Order](../../2025/09/02/why-extra-costs-may-apply-to-your-order/index.html)

September 2, 2025

[![](../../wp-content/uploads/2025/04/INDX_IN_Explained_v04_Logo.jpg)](../../2025/04/25/what-in-means-in-bondtech-indx/index.html)

Bondtech INDX LEARN NEWS

##### [What IN means, in Bondtech INDX](../../2025/04/25/what-in-means-in-bondtech-indx/index.html)

April 25, 2025

We unveil more about the Bondtech INDX. What IN means? It relates to a couple of technologies at the core of the INDX's multi-tool capacity.

[![](../../wp-content/uploads/2025/04/INDX_DX_Explained_v09_Logo.jpg)](../../2025/04/04/what-dx-means-in-bondtech-indx/index.html)

Bondtech INDX LEARN NEWS

##### [What DX means, in Bondtech INDX](../../2025/04/04/what-dx-means-in-bondtech-indx/index.html)

April 4, 2025

Today we unveil a bit more about the Bondtech INDX. We explain what the DX means, and what is it all about.

[![](../../wp-content/uploads/2024/03/spinningtop2.jpg)](../../2024/10/01/beat-our-design-and-engineering-skills-the-bondtech-ultimate-3d-printed-spinning-top-challenge/index.html)

LEARN

##### [Beat our Design and Engineering skills – The Bondtech Ultimate 3D Printed Spinning Top Challenge!](../../2024/10/01/beat-our-design-and-engineering-skills-the-bondtech-ultimate-3d-printed-spinning-top-challenge/index.html)

October 1, 2024

![](../../wp-content/uploads/2021/10/5-SECS-newsletter-1200x1200-1.jpg)

##### **Bondtech Newsletter** : trash it or read it. Just never miss what is important to you.

Join this journey by subscribing to our newsletter and get the latest insights right in your mailbox.

Leave this field empty if you're human:

![](../../wp-content/uploads/2021/10/5-SECS-newsletter-1200x1200-1.jpg)

##### **Bondtech Newsletter** : trash it or read it. Just never miss what is important to you.

Join this journey by subscribing to our newsletter and get the latest insights right in your mailbox.

Leave this field empty if you're human:

##### **Bondtech Newsletter** : trash it or read it. Just never miss what is important to you.

Join this journey by subscribing to our newsletter and get the latest insights right in your mailbox.

Leave this field empty if you're human:
