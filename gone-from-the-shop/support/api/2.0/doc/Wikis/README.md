<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200810072758/https://support.bondtech.se/api/2.0/doc/Wikis from 2020-08-10. Text and pictures belong to Bondtech AB.

# API v2.0 - Wikis Documentation - Step By Step Guides

# Wikis

Create, edit, delete and list wikis.

 At their core, wikis are free form blocks of [wiki text](../../../../Help/Wiki_Syntax/README.md) that are rendered into HTML and displayed to the user. There are several wiki namespaces that are used for different purposes and have different sets of features enabled. The namespace and title uniquely defines a wiki. The display\_title, if available, is displayed to the user in place of the wiki's title but does not change the location of the wiki.

### Namespaces

The namespace determines which fields are returned in API responses and also which fields are modifiable at the wiki create and edit endpoints. There are 6 namespaces:

* CATEGORY: The content hierarchy — these wikis can be nested in a tree structure. Guides are associated with a wiki in this namespace.
* ITEM: Parts and tools that can be attached to guides.
* TEAM: About pages for [teams](../Teams/README.md) with the title matching the team's teamid.
* USER: About pages for [users](../Users/README.md) with the title matching the user's userid.* INFO: Site information such as licensing and about.
  * WIKI: Documentation that doesn't belong in the other namespaces.

### GET /wikis/CATEGORY?display=hierarchy

Returns a hierarchical list of categories along with their display titles. Categories with the stub flag can be included with the 'includeStubs' parameter.

#### Query Parameters

requireGuides — Optional — *boolean*
:   Return only categories that contain published guides. Defaults to false.

includeStubs — Optional — *boolean*
:   Include categories with the stub flag in the returned hierachy. Defaults to false.

langid — Optional — *string*
:   Return a hierarchy with all available translated titles of the requested langid in the display\_titles array.

machineTranslateLangid — Optional — *string*
:   langid of the language to machine translate display titles into (one of: en,de,it,fr,...). If not specified, the display titles will not be machine translated.

#### Response

```
Status: 200 OK
```

```
```
{
    "hierarchy": {
        "Apparel": {
            "Clothing": {
                "Bottoms": {
                    "Jeans": null
                },
                "Fasteners": {
                    "Patagonia Snap": null,
                    "Zipper": null
                },
                "Outerwear": {
                    "Patagonia Down Jacket": null,
                    "Patagonia Fleece Jacket": null,
                    "Patagonia Nano Puff Jacket": null
                },
                "Tops": {
                    "Patagonia Shirt": null,
                    "Patagonia Sweater": null
                }
            },
            "Eyeglasses": null,
            "Shoe": null
        },
        "Appliance": {
            "Clothes Iron Repair": {
                "Morphy Richards Iron": null
            },
            "Dehumidifier": {
                "Kelvinator KR2320": null,
                "Keystone KSTAD70A": null,
                "Westpointe MDC 45AE": null
            },
            "Dishwasher": {
                "Bosch Dishwasher SHU5315UC-06": null
            },
            "Fan": {
                "GD Midea FT30-3D": null,
                "Seville Classics MSC10166": null
            },
            "Kitchen Appliance": {
                "Blender": {
                    "Black and Decker BL3000S": null,
                    "Blendtec Total Blender": null,
                    "KitchenAid KHB100OB": null
                },
                "Coffee Maker": {
                    "Breville BKC600XL": null,
                    "Farberware Percolator": null,
                    "Jura Capresso IMPRESSA J5": null,
                    "Keurig B77": null,
                    "Keurig Elite": null,
                    "Keurig K75 Platinum Brewing System": null,
                    "Starbucks Barista": null
                },
                "Microwave": {
                    "GE Microwave Oven": null,
                    "Kenmore Microwave": null,
                    "Quasar Microwave": null
                },
                "Mixer": {
                    "Kenwood Chef A701A": null
                },
                "Popcorn Machine": {
                    "Nostalgia Electrics RHP-310": null,
                    "Presto Hot Air Popcorn Popper": null
                },
                "Rival Mini Chopper MC-67BL": null,
                "Tea Kettle": {
                    "Tesco Value JK07 Kettle": null
                },
                "Toaster": {
                    "Rival 16131 Toaster": null
                },
                "Toaster Oven": {
                    "Black and Decker Toast R Oven": null,
                    "Farberware FSTO100": null
                }
            },
            "Refrigerator": {
                "Vinotemp VT-12TEDi": null
            },
            "Sewing Machine": {
                "Baby Lock Ellegante 2": null
            },
            "Stove": {
                "Vulcan Gas Stove": null
            },
            "Vacuum Cleaner": {
                "Bissell ProHeat 2X Cleanshot": null,
                "Dyson Vacuum": {
                    "Dyson DC08": null,
                    "Dyson DC14": null,
                    "Dyson DC19 Allergy": null
                },
                "Eureka 1660SP": null,
                "Philips Marathon Vacuum FC9202": null,
                "Roomba": {
                    "iRobot Roomba 4100": null,
                    "iRobot Roomba 5xx Series": null,
                    "Roomba 560": null,
                    "Roomba Pro Elite": null
                },
                "Rowenta AC6221": null,
                "Samsung NaviBot SR8855": null,
                "Sanitaire SC684": null
            },
            "Washer and Dryer": {
                "Dryer": {
                    "Kenmore Elite HE3 Dryer": null,
                    "Speed Queen AES17AWF": null
                },
                "Washing Machine": {
                    "Kenmore 110 Series Washing Machine": null,
                    "Kenmore 90 Series Washing Machine": null,
                    "Kenmore Direct Drive Washing Machine": null,
                    "Kenmore Elite HE3 Washing Machine": null,
                    "Samsung B1445A Washing Machine": null,
                    "Whirlpool Washing Machine": null
                }
            },
            "Water Dispenser": {
                "GE Profile Tri Temperature Water dispenser": null
            }
        },
        "Camera": {
            "Agfa Optima I": null,
            "Camera Lens": {
                "Canon EF 35-105mm F4.5-5.6": null,
                "Sigma 24-70mm F2.8 EX DG Macro": null
            },
            "Canon Camera": {
                "Canon DSLR": {
                    "Canon EOS 40D": null,
                    "Canon EOS 5D": null,
                    "Canon EOS 5D Mark II": null,
                    "Canon EOS 60D": null,
                    "Canon EOS 7D": null,
                    "Canon EOS Digital Rebel (300D)": null,
                    "Canon EOS Digital Rebel XT (350D)": null,
                    "Canon EOS Rebel T2i": null
                },
                "Canon Film SLR": {
                    "Canon AE-1": null,
                    "Canon EOS 30": null,
                    "Canon EOS A2": null,
                    "Canon EOS Rebel G": null,
                    "Canon EOS Rebel XS": null,
                    "Canon T70": null
                },
                "Canon PowerShot": {
                    "Canon PowerShot A Series": {
                        "Canon PowerShot A1000 IS": null,
                        "Canon PowerShot A1200": null,
                        "Canon PowerShot A200": null,
                        "Canon PowerShot A2000 IS": null,
                        "Canon PowerShot A4000 IS": null,
                        "Canon PowerShot A460": null,
                        "Canon PowerShot A470": null,
                        "Canon PowerShot A520": null,
                        "Canon PowerShot A540": null,
                        "Canon PowerShot A550": null,
                        "Canon PowerShot A590 IS": null,
                        "Canon PowerShot A610": null,
                        "Canon PowerShot A620": null,
                        "Canon PowerShot A70": null,
                        "Canon PowerShot A75": null,
                        "Canon PowerShot A80": null
                    },
                    "Canon PowerShot G Series": {
                        "Canon PowerShot G3": null,
                        "Canon PowerShot G9": null
                    },
                    "Canon PowerShot S Series": {
                        "Canon PowerShot S2 IS": null,
                        "Canon PowerShot S3 IS": null,
                        "Canon PowerShot S5 IS": null,
                        "Canon PowerShot S50": null,
                        "Canon PowerShot S80": null
                    },
                    "Canon PowerShot SD Series": {
                        "Canon PowerShot S200": null,
                        "Canon PowerShot S230": null,
                        "Canon PowerShot S400": null,
                        "Canon PowerShot S410": null,
                        "Canon PowerShot S500": null,
                        "Canon PowerShot SD 600": null,
                        "Canon PowerShot SD1000": null,
                        "Canon PowerShot SD1100 IS": null,
                        "Canon PowerShot SD200": null,
                        "Canon PowerShot SD400": null,
                        "Canon PowerShot SD450": null,
                        "Canon PowerShot SD550": null,
                        "Canon PowerShot SD700": null,
                        "Canon PowerShot SD750": null,
                        "Canon PowerShot SD780 IS": null,
                        "Canon PowerShot SD790 IS": null,
                        "Canon PowerShot SD800 IS": null,
                        "Canon PowerShot SD850 IS": null,
                        "Canon PowerShot SD870 IS": null,
                        "Canon PowerShot SD880": null
                    },
                    "Canon PowerShot SX Series": {
                        "Canon PowerShot SX1 IS": null,
                        "Canon Powershot SX150": null
                    }
                },
                "Canon Camera Accessory": null
            },
            "Casio Camera": {
                "Casio Exilim EX Z55": null,
                "Casio Exilim EX-Z70": null,
                "Casio Exilim EX-Z850": null
            },
            "Foth-Flex TLR": null,
            "Fujifilm Camera": {
                "Fujifilm Endeavor 100ix": null,
                "Fujifilm FinePix 4700 Zoom": null,
                "Fujifilm FinePix A340": null,
                "Fujifilm Finepix F10 6.3 MP": null,
                "Fujifilm Finepix F810": null,
                "Fujifilm FinePix Z5": null
            },
            "GE Camera": {
                "GE A1050": null
            },
            "HP Camera": {
                "HP Photosmart 935 Digital Camera": null
            },
            "Kodak Camera": {
                "Kodak Advantix F350": null,
                "Kodak EasyShare": {
                    "Kodak EasyShare C142": null,
                    "Kodak EasyShare C1505": null,
                    "Kodak Easyshare C183": null,
                    "Kodak EasyShare C195": null,
                    "Kodak EasyShare C713": null,
                    "Kodak Easyshare C813": null,
                    "Kodak EasyShare C913": null,
                    "Kodak EasyShare CD82": null,
                    "Kodak EasyShare LS743": null,
                    "Kodak EasyShare V603": null,
                    "Kodak EasyShare Z1015 IS": null,
                    "Kodak EasyShare Z1275": null,
                    "Kodak Easyshare z650": null
                },
                "Kodak S100 EF": null
            },
            "Leica Camera": {
                "Leica Z2X": null
            },
            "Logitech WiLife and LukWerks Outdoor Security Camera": null,
            "Minolta Camera": {
                "Minolta Dimage Xt": null,
                "Minolta X-370": null
            },
            "Nikon Camera": {
                "Nikon Camera Accessories": {
                    "Nikon Speedlight SB-600": null
                },
                "Nikon Coolpix": {
                    "Nikon Coolpix 3200": null,
                    "Nikon Coolpix 3500": null,
                    "Nikon Coolpix 4100": null,
                    "Nikon Coolpix 4600": null,
                    "Nikon Coolpix 7900": null,
                    "Nikon Coolpix 995": null,
                    "Nikon Coolpix E5700": null,
                    "Nikon Coolpix L16": null,
                    "Nikon Coolpix L18": null,
                    "Nikon Coolpix L20": null,
                    "Nikon COOLPIX P2": null,
                    "Nikon Coolpix P4": null,
                    "Nikon Coolpix S1000pj": null,
                    "Nikon Coolpix S210": null,
                    "Nikon Coolpix S220": null,
                    "Nikon CoolPix S5": null,
                    "Nikon Coolpix S51c": null,
                    "Nikon CoolPix S600": null,
                    "Nikon COOLPIX S610c": null,
                    "Nikon Coolpix S630": null
                },
                "Nikon DSLR": {
                    "Nikon D3100": null,
                    "Nikon D5100": null,
                    "Nikon D600": null,
                    "Nikon D70": null,
                    "Nikon D700": null,
                    "Nikon D80": null,
                    "Nikon D90": null
                },
                "Nikon N2000 (F301)": null
            },
            "Olympus Camera": {
                "Olympus C-765": null,
                "Olympus Camedia D560": null,
                "Olympus D590": null,
                "Olympus FE-210": null,
                "Olympus Stylus 1010": null,
                "Olympus Stylus 300": null,
                "Olympus Stylus 410": null,
                "Olympus Stylus 725 SW": null,
                "Olympus Stylus 760": null
            },
            "Panasonic Camera": {
                "Panasonic Lumix DMC-F7": null,
                "Panasonic Lumix DMC-FX01": null,
                "Panasonic Lumix DMC-FX07": null,
                "Panasonic Lumix DMC-FX3": null,
                "Panasonic Lumix DMC-TS3": null,
                "Panasonic Lumix DMC-TZ10": null,
                "Panasonic Lumix DMC-TZ3": null,
                "Panasonic Lumix DMC-TZ5": null,
                "Panasonic Lumix DMC-ZS3": null
            },
            "Pentax Camera": {
                "Pentax K200D": null,
                "Pentax Optio S4i": null,
                "Pentax Optio WP": null
            },
            "Polaroid Camera": {
                "Polaroid a520": null,
                "Polaroid i533": null,
                "Polaroid i835": null,
                "Polaroid One-Step 600": null,
                "Polaroid Sun 600 LMS": null
            },
            "Samsung Camera": {
                "Samsung Digimax L83T": null,
                "Samsung L100": null,
                "Samsung PL20": null,
                "Samsung S630": null,
                "Samsung S730": null,
                "Samsung S860": null,
                "Samsung SH100": null
            },
            "Sanyo Camera": {
                "Sanyo S1414": null,
                "Sanyo VPC S1275": null,
                "Sanyo VPC-S120": null,
                "Sanyo VPC-S1415": null,
                "Sanyo VPC-T1495": null,
                "Sanyo VPC-T700": null,
                "Sanyo VPC-T850": null,
                "Sanyo VPC-X1200": null
            },
            "Sony Camera": {
                "Sony Cyber-shot DSC-H2": null,
                "Sony Cyber-shot DSC-P10": null,
                "Sony Cyber-shot DSC-P100": null,
                "Sony Cyber-shot DSC-P52": null,
                "Sony Cyber-shot DSC-P9": null,
                "Sony Cyber-shot DSC-S2100": null,
                "Sony Cyber-shot DSC-S650": null,
                "Sony Cyber-shot DSC-T1": null,
                "Sony Cyber-shot DSC-T9": null,
                "Sony Cyber-shot DSC-TX100V": null,
                "Sony Cyber-Shot DSC-W120": null,
                "Sony Cyber-shot DSC-W150": null,
                "Sony Cyber-shot DSC-W230": null,
                "Sony Cyber-shot DSC-W290": null,
                "Sony Cyber-Shot DSC-W330": null,
                "Sony Cyber-shot DSC-W5": null,
                "Sony Cyber-shot DSC-W55": null
            },
            "Yashica Camera": {
                "Yashica TL-Super": null
            }
        },
        "Car and Truck": {
            "Acura": {
                "1994-2001 Acura Integra": null,
                "1996-1998 Acura TL": null
            },
            "Audi": {
                "2000-2005 Audi A4": null
            },
            "BMW": {
                "1984-1991 BMW 3 Series": null,
                "1992-1999 BMW 3 Series": null,
                "1995-2001 BMW 7 Series": null,
                "1997-2003 BMW 5 Series": null,
                "1999-2006 BMW 3 Series": null,
                "2000-2006 BMW X5": null,
                "2002-2008 BMW 7 Series": null
            },
            "Cadillac": {
                "1992-2002 Cadillac Eldorado": null,
                "1993-1996 Cadillac Fleetwood": null,
                "2007-Present Cadillac Escalade": null
            },
            "Chevrolet": {
                "1965-1969 Chevrolet Corvair": null,
                "1988-1994 Chevrolet Cavalier": null,
                "1988-1998 Chevrolet Pickup": null,
                "1992-1999 Chevrolet Tahoe": null,
                "1995-2005 Chevrolet Cavalier": null,
                "1997-2003 Chevrolet Malibu": null,
                "2000-2006 Chevrolet Suburban": null,
                "2005-2009 Chevrolet Equinox": null
            },
            "Citroen": {
                "2002-2009 Citroen C3": null,
                "2010-Present Citroen C3": null
            },
            "Dodge": {
                "1995-1999 Dodge Neon": null,
                "1997-2004 Dodge Dakota": null,
                "2001-2007 Dodge Caravan": null,
                "2002-2008 Dodge Ram 1500": null
            },
            "Ford": {
                "1993\u20131997 Ford Ranger": null,
                "2001-2007 Ford Escape": null,
                "2004-2008 Ford F-150": null,
                "2005-2007 Ford Focus": null,
                "2008-2011 Ford Focus": null,
                "2010-Present Ford Mustang": null
            },
            "GMC": {
                "2000-2006 GMC Yukon": null
            },
            "Honda": {
                "1988-1991 Honda Civic": null,
                "1990-1993 Honda Accord": null,
                "1992-1995 Honda Civic": null,
                "1994-1997 Honda Civic": null,
                "1995-2001 Honda CRV": null,
                "1996-2000 Honda Civic": null,
                "1998-2002 Honda Accord": null,
                "1999-2004 Honda Odyssey": null,
                "2001-2005 Honda Civic": null,
                "2003-2007 Honda Accord": null,
                "2003-2011 Honda Element": null,
                "2006-2011 Honda Civic": null
            },
            "Hummer": {
                "2005-2010 Hummer H3": null
            },
            "Jeep": {
                "1997-2001 Jeep Cherokee": null,
                "2000 Jeep Grand Cherokee 4dr 4x4": null,
                "2007-2012 Jeep Wrangler": null
            },
            "Kia": {
                "2001-2005 Kia Optima": null
            },
            "Land Rover": null,
            "Lexus": {
                "2007-Present Lexus ES 350": null
            },
            "Mazda": {
                "1990-1997 Mazda Miata": null,
                "1995-2002 Mazda Millenia": null,
                "1998-2002 Mazda 626": null,
                "1998-2003 Mazda Protege": null,
                "2000-2007 Mazda Tribute": null,
                "2004-2009 Mazda 3": null
            },
            "Mercedes-Benz": {
                "1998-2004 Mercedes-Benz SLK-Class": null,
                "Mercedes W123": null
            },
            "Mini": {
                "2001-2006 Mini Cooper": null
            },
            "Mitsubishi": {
                "2002-2007 Mitsubishi Lancer": null
            },
            "Nissan": {
                "2002-2006 Nissan Altima": null,
                "Nissan Xterra": null
            },
            "Peugeot": null,
            "Pontiac": {
                "1992-1999 Pontiac Bonneville": null,
                "1997-2003 Pontiac Grand Prix GT": null,
                "1999-2005 Pontiac Grand Am": null
            },
            "Renault": {
                "1998-2012 Renault Clio II": null
            },
            "Saturn": {
                "2005-2007 Saturn Relay": null
            },
            "Scion": {
                "2008-Present Scion xB": null
            },
            "Subaru": {
                "1989-1994 Subaru Legacy": null,
                "1998 Subaru Outback": null,
                "2010-Present Subaru Legacy": null
            },
            "Suzuki": null,
            "Toyota": {
                "1984-1988 Toyota Pickup": null,
                "1989-1994 Toyota Pickup": null,
                "1990-1995 Toyota 4Runner": null,
                "1990-1999 Toyota MR2": null,
                "1991-1996 Toyota Camry": null,
                "1997-2001 Toyota Camry": null,
                "1998-2002 Toyota Corolla": null,
                "2003-2008 Toyota Corolla": null,
                "2005\u20132010 Toyota Yaris": null
            },
            "Vauxhall": null,
            "Volkswagen": {
                "1999-2004 Volkswagen Golf": null,
                "1999-2004 Volkswagen Jetta": null,
                "2001-2005 Volkswagen Passat": null,
                "2004-2010 Volkswagen Touareg": null,
                "Volkswagen New Beetle": null
            },
            "Volvo": {
                "1985-1988 Volvo 740": null,
                "1986-1993 Volvo 240": null,
                "1993-1997 Volvo 850": null
            },
            "Auto Accessory": {
                "Jump Starter Power Station": null,
                "Whelen Slimlighter Super-LED": null
            },
            "Car Audio": {
                "Audi Navigation Plus RNS-D": null,
                "Kenwood KDC-X789": null,
                "Pioneer DEH 4600 MP": null,
                "Sony CDX-L480X": null,
                "Sony Xplod CDX-MP30": null,
                "Subaru CM631UD (Clarion PF-3391A-A)": null
            },
            "Chrysler": null
        },
        "Computer Hardware": {
            "Adapter": {
                "Belkin F5L009 Network USB Hub": null,
                "Dual USB Connector": null,
                "Matrox TripleHead2Go Display Adapter": null
            },
            "Computer Speakers": {
                "Apple Pro Speakers M8756": null
            },
            "Display": {
                "Acer AL1916": null,
                "Acer AL2216W": null,
                "Apple Cinema Display M8149": null,
                "Apple Cinema HD Display": null,
                "Apple LED Cinema Display": null,
                "Apple LED Cinema Display 27\"": null,
                "Apple Studio Display M2454": null,
                "Apple Studio Display M7649": null,
                "Apple Thunderbolt Display": null,
                "Dell 1908FPb monitor": null,
                "Dell E193FPc": null,
                "NEC LCD1770NX": null,
                "Polaroid LCD-0700P": null,
                "Sceptre X9 Komodo VII": null,
                "Viewsonic Optiquest Q9": null,
                "Viewsonic VG1930wm": null
            },
            "Docking Station": {
                "Belkin Express Dock": null,
                "OLPC XO Dock": null
            },
            "Griffin FireWave": null,
            "Head Mounted Display": {
                "Oculus Rift": null
            },
            "Keyboard": {
                "Apple Keyboard": null,
                "Apple Keyboard A1048": null,
                "Apple Wireless Keyboard": null,
                "SuperVario 40": null
            },
            "Motherboard and CPU": {
                "Intel Socket 1366": null,
                "Intel Socket 775": null,
                "XFX 680i LT SLI": null
            },
            "Mouse": {
                "Apple Mighty Mouse": null,
                "Cabstone Wired Optical Mouse": null,
                "Engage Wired Optical Mouse": null,
                "Graphics Tablet": null,
                "HP FHA-3510 Wireless Mouse": null,
                "Leap Motion Controller": null,
                "Lenovo Bluetooth Laser Mouse N6901A": null,
                "Logitech Anywhere Mouse MX": null,
                "Logitech MBJ58 Mouse": null,
                "Logitech MX Revolution": null,
                "Logitech MX1100": null,
                "Logitech MX510 Mouse": null,
                "Logitech MX518 Gaming Mouse": null,
                "Logitech v470": null,
                "Magic Mouse": null,
                "Magic Trackpad": null,
                "Mele F10": null,
                "Microsoft Wireless Laser Mouse 6000": null,
                "Microsoft Wireless Laser Mouse 6000 and 5000": null,
                "Mionix Naos 5000 Mouse": null,
                "Razer Pro Click Mobile": null,
                "Roccat Kone": null
            },
            "Networking Hardware": {
                "56K modem": null,
                "Actiontec Q1000 DSL Modem": null,
                "D-Link DFE-530TX": null,
                "Router": {
                    "AirPort Router": {
                        "AirPort Extreme A1521": null,
                        "Apple AirPort Express Base Station": null,
                        "Apple AirPort Extreme 802.11n 1408": null,
                        "Apple AirPort Extreme Model A1034": null,
                        "Apple AirPort Extreme Model A1143": null,
                        "Apple AirPort Extreme Model A1354": null
                    },
                    "Linksys Router": {
                        "Linksys BEFSR41": null,
                        "Linksys E2000": null,
                        "Linksys E3000": null,
                        "Linksys WAP 11": null,
                        "Linksys WAP54g": null,
                        "Linksys WRT54G": null,
                        "Linksys WRT54GL": null,
                        "Linksys WRT54GS v2": null
                    },
                    "Netgear Router": {
                        "Netgear WGR614v9": null,
                        "NETGEAR WGT624 v3": null,
                        "Netgear WNDR3700": null
                    },
                    "Novatel Wireless Router": {
                        "Novatel MiFi 2200": null
                    }
                },
                "Sprint Airave SCS-26UC2": null
            },
            "Optical Drive": {
                "APS Tech 101629": null,
                "Asus DRW-B241": null,
                "Lite-On LightScribe SHM-165H6S": null
            },
            "Printer": {
                "Apple Printer": {
                    "Apple LaserWriter 16 600 PS": null
                },
                "Brother Printer": {
                    "Brother HL-5240": null,
                    "Brother MFC-240C": null,
                    "Brother MFC-3240C": null
                },
                "Canon Printer": {
                    "Canon Bubblejet I80": null,
                    "Canon ImageCLASS MF4350d": null,
                    "Canon IP4700": null,
                    "Canon Pixma MP480": null
                },
                "Dell Printer": {
                    "Dell 1710n": null,
                    "Dell Photo Printer 540": null
                },
                "Epson Printer": {
                    "Epson B-510DN": null,
                    "Epson C92": null,
                    "Epson Stylus NX415": null,
                    "Epson Stylus Photo 1400": null,
                    "Epson Stylus Photo 820": null,
                    "Epson Stylus Photo R2400": null
                },
                "HP Printer": {
                    "HP Deskjet": {
                        "HP Deskjet 1055": null,
                        "HP Deskjet 3050A": null,
                        "HP Deskjet 6122": null,
                        "HP Deskjet 712c": null,
                        "HP Deskjet 842C": null,
                        "HP Deskjet 932c": null,
                        "HP Deskjet F4480": null
                    },
                    "HP LaserJet": {
                        "HP Color LaserJet CP1215": null,
                        "HP Laserjet 1012": null,
                        "HP Laserjet 1200 Laser Printer": null,
                        "HP LaserJet CM1415fnw": null,
                        "HP Laserjet P2015": null
                    },
                    "HP Officejet 4500 Wireless": null,
                    "HP Officejet Pro L7580": null,
                    "HP Photosmart": {
                        "HP PhotoSmart 2575 All-in-One Printer": null,
                        "HP Photosmart c3180": null,
                        "HP Photosmart c4780": null,
                        "HP Photosmart C6180": null,
                        "HP Photosmart D110a": null,
                        "HP Photosmart Plus": null,
                        "HP Photosmart Premium": null,
                        "HP Photosmart Premium Fax C309a": null,
                        "HP PSC 2410 Photosmart All In One Printer": null
                    }
                },
                "Konica Minolta 2430DL": null,
                "Laser printer": null,
                "Lexmark Printer": {
                    "Lexmark 715 Inkjet Printer": null,
                    "Lexmark Intuition S505": null,
                    "Lexmark Z11": null
                },
                "Samsung Printer": {
                    "Samsung CLX-3175FN": null,
                    "Samsung ML2510": null
                }
            },
            "Scanner": {
                "CanoScan LIDE 90": null,
                "Microtek ScanMaker 5900": null,
                "Mustek 1200 CU": null,
                "Visioneer OneTouch 7400 USB": null
            },
            "Storage": {
                "External Storage": {
                    "Apple Time Capsule": {
                        "AirPort Time Capsule A1470": null,
                        "Apple Time Capsule Model A1302": null
                    },
                    "Buffalo DriveStation Axis": null,
                    "D-Link DNS-323": null,
                    "Iomega Z100S2": null,
                    "Lacie petit 500GB n2870 ABY25": null,
                    "Maxtor OneTouch 4 Mini": null,
                    "Maxtor Shared Storage II": null,
                    "Seagate External Storage": {
                        "Seagate FreeAgent Go Portable Drive": null
                    },
                    "Western Digital External Storage": {
                        "Western Digital Essentials HD": null,
                        "Western Digital My Book": null,
                        "Western Digital My Passport": null,
                        "Western Digital My Passport Studio": null
                    }
                },
                "Flash Memory": {
                    "SD Card": {
                        "SanDisk MicroSD Card 2GB": null
                    },
                    "USB Flash Drive": {
                        "Sandisk Cruzer 4GB": null
                    }
                },
                "Hard Drive": {
                    "IBM Travelstar DJSA-220 2.5\"": null
                }
            },
            "Video Card": {
                "ATI Radeon X1900 XTX": null,
                "GIGABYTE GV-R785OC-2GD Radeon HD 7850": null
            },
            "Webcam": {
                "Apple iSight Webcam": null,
                "Cisco EX90": null,
                "Logitech 2-MP Webcam C600": null,
                "Logitech Webcam Pro 9000": null
            }
        },
        "Electronics": {
            "Alarm Clock": {
                "Chumby One": null,
                "RCA RP3715A Radio Alarm Clock": null,
                "Sony Dream Machine ICF-C211": null,
                "Venturer CR20": null
            },
            "Calculator": {
                "Casio fx-82ES": null,
                "Hewlett Packard 48GX": null,
                "HP-41C": null,
                "Monroe LA-160 calculator": null,
                "Sanyo CX 110": null,
                "Texas Instruments TI BA II Plus": null,
                "Texas Instruments TI-82": null,
                "Texas Instruments TI-83 Plus": null,
                "Texas Instruments TI-92": null,
                "TI-84 Plus Silver Edition": null,
                "TI-Nspire": null
            },
            "Camcorder": {
                "Aiptek DZO-V58N": null,
                "Canon Optura 100MC": null,
                "DXG 567V HD": null,
                "Flip MinoHD": null,
                "Flip Ultra HD": null,
                "Flip Video": null,
                "GoPro HD Hero2": null,
                "GoPro Hero3": null,
                "Jazz Digi-Stix JDC11": null,
                "Jazz HDV178 Camcorder": null,
                "JVC GR-D290U": null,
                "Kodak Zi8": null,
                "Panasonic D-snap SV-AV50": null,
                "Panasonic PV-GS9": null,
                "RCA CC310": null,
                "RCA Small Wonders Camcorder CC176": null,
                "Sony Camcorder": {
                    "Sony Action Cam HDR-AS15": null,
                    "Sony bloggie 3d player": null,
                    "Sony CCD-TR81": null,
                    "Sony DCR-HC51": null,
                    "Sony Handycam CCD-TR5": null,
                    "Sony Handycam DCR-DVD103": null,
                    "Sony Handycam DCR-SR42": null
                },
                "Zeal Optics iON": null
            },
            "GPS": {
                "Garmin GPS": {
                    "Garmin eTrex Vista H": null,
                    "Garmin GPS V": null,
                    "Garmin Nuvi 1200": null,
                    "Garmin Nuvi 1300": null,
                    "Garmin Nuvi 200": null,
                    "Garmin Nuvi 255W": null,
                    "Garmin Nuvi 370": null,
                    "Garmin Nuvi 680": null,
                    "Garmin N\u00fcvi 205W": null,
                    "Garmin Quest": null,
                    "Garmin StreetPilot c320": null,
                    "Garmin StreetPilot c330": null
                },
                "Magellan GPS": {
                    "Magellan RoadMate 1200": null
                },
                "Mio GPS": {
                    "Mio M300": null
                },
                "TomTom GPS": {
                    "TomTom Go 720": null,
                    "TomTom Go 910": null,
                    "TomTom Go 940 Live": null,
                    "TomTom ONE": null,
                    "TomTom XL": null,
                    "TomTom XXL 540 Series": null,
                    "TomTom XXL 550 Series": null
                },
                "Tracking Device": null,
                "Zoombak Personal GPS Locator": null
            },
            "Headphone": {
                "In-Ear Headphone": {
                    "Apple Earphones with Remote and Mic": null,
                    "Apple EarPods": null,
                    "iPod In-Ear Headphones": null,
                    "Koss Earbuds": null,
                    "Monster iBeats": null
                },
                "On-Ear Headphone": {
                    "Bose On-Ear headphones": null,
                    "Koss Porta Pro": null,
                    "Logitech H800 Wireless Headset": null,
                    "Skullcandy Lowrider": null,
                    "Sony MDR-ZX100": null
                },
                "Over-Ear Headphone": {
                    "Audio Technica ATH-AD500": null,
                    "Bose QuietComfort 2": null,
                    "Sennheiser HD428": null,
                    "Sennheiser RS120": null,
                    "Skullcandy SCS-SCBP SKULLCRUSHERS": null
                }
            },
            "Home Stereo and Theater": {
                "Crosley CR704": null,
                "DVD Player": {
                    "Coby DVD Player": {
                        "Coby DVD209": null
                    },
                    "Magnavox DVD Player": {
                        "Magnavox MWD200F": null
                    },
                    "Panasonic DVD Player": {
                        "Panasonic DVD-RV31 Player": null,
                        "Panasonic SA-HT810V": null
                    },
                    "Philips DVD Player": {
                        "Philips DVP642": null
                    },
                    "Samsung DVD Player": {
                        "Samsung DVD-P230": null,
                        "Samsung P241": null
                    },
                    "Sony DVD Player": {
                        "Sony DVP-NS715P": null,
                        "Sony DVP-SR200P": null
                    },
                    "Toshiba DVD Player": {
                        "Toshiba SD-K740": null
                    }
                },
                "Home Audio Amplifier": {
                    "Cambridge Audio A3i": null,
                    "Marshall MS-2": null,
                    "Onkyo TX-800": null
                },
                "Home Audio Receiver": {
                    "Cobra 29 LTD Classic": null,
                    "Kenwood Eleven III Reciever": null,
                    "Kenwood Receiver KR-V7070": null,
                    "Panasonic SA-PM17": null,
                    "Pioneer VSX-821-K": null
                },
                "JVC TH-M303 Home Theater System": null,
                "Philips Portable Speaker SBA1610 37": null,
                "Projector": {
                    "AAXA P1 Jr Pocket Projector": null,
                    "BlackBerry Presenter": null,
                    "Digital Galaxy 737 LED Projector": null,
                    "InFocus LP435Z": null,
                    "Mitsubishi VLT-HC3800LP": null,
                    "Sony Digital Projector VPL-ES1": null,
                    "WowWee Cinemin Swivel": null
                },
                "Remote Control": {
                    "Logitech Harmony One": null,
                    "Sky TV Remote": null
                },
                "Set-Top Box": {
                    "Access HD Digital Converter": null,
                    "Apex Digital DTV Converter Box": null,
                    "Apple TV": {
                        "Apple TV 1st Generation": null,
                        "Apple TV 2nd Generation": null,
                        "Apple TV 3rd Generation": null
                    },
                    "Boxee Box": {
                        "Boxee Box Remote": null
                    },
                    "Chromecast": null,
                    "Logik LPV2250 DVB Freeview PVR": null,
                    "Logitech Revue": null,
                    "Nexus Q": null,
                    "Siemens Gigaset M 740 DVB-T": null,
                    "TiVo Series 2 TCD24008A": null,
                    "TiVo Series 2 TCD540080": null,
                    "Vizio Co-Star": null,
                    "VUDU BX100": null
                },
                "Speaker": {
                    "Behringer Eurolive B212D": null,
                    "Boston Acoustics Micro90pv": null,
                    "iHome IP11": null,
                    "Insignia NS-B2110": null,
                    "JBL L40": null,
                    "Meyer Sound MM-4 Ultra Compact Wide-Range Loudspeaker": null,
                    "Sonos Play 3": null,
                    "Speakal iPanda": null,
                    "Vizio VHT 510": null
                },
                "Television": {
                    "LG Television": {
                        "LG 17LX1R": null,
                        "LG 37LF65": null,
                        "LG 60LM6450 60inch Full HD 3D LED Television": null
                    },
                    "Mitsubishi Television": {
                        "Mitsubishi WD-60737": null,
                        "Mitsubishi WD57734": null,
                        "Mitsubishi WS-65511 V21": null
                    },
                    "Olevia LT23HVX": null,
                    "RCA R52WH74": null,
                    "Sanyo dp50747 Plasma TV": null,
                    "Sharp Aquos LC13B2UA": null,
                    "Sony Bravia 40\" LCD TV": null,
                    "Sony KDF-E60A20": null,
                    "Zenith TVBR1330W": null,
                    "Panasonic Viera": null,
                    "Samsung Television": {
                        "Samsung LN-T5265F": null,
                        "Samsung LN46A530P1FXZA 46 inch LCD TV": null,
                        "Samsung series HLM or HLN-DLP": null
                    },
                    "Vizio Television": null
                },
                "Turntable": {
                    "Craig CD681": null,
                    "Numark TT1600": null,
                    "Pro-Ject Debut III": null
                }
            },
            "Medical Device": {
                "Welch Allyn Connex Vital Signs Monitor 6000": null
            },
            "Miscellaneous Electronics": {
                "A-Solar Power Bank AL-200": null,
                "Alphasmart Neo": null,
                "BK Precision 3011B": null,
                "Car Charger": {
                    "Belkin Micro Auto Charger USB F8Z445": null,
                    "Generic 1A USB Car Charger": null
                },
                "Casio E-A400": null,
                "CB Radio": {
                    "Kenwood TM-241a": null
                },
                "Coby Digital Photo Frame Alarm Clock": null,
                "DogWatch Hidden Fence": null,
                "Elster REX2 Smart Meter": null,
                "Eventide ModFactor": null,
                "Eventide TimeFactor": null,
                "Fog Machine": {
                    "Eurolite N-19": null
                },
                "Hine Design Inc. Automated Wafer Handling Unit": null,
                "HP 6614A": null,
                "iClicker": null,
                "Icom IC-T81A": null,
                "Midland X-tra Talk Radio LXT118": null,
                "Sennheiser SK100 G3": null,
                "SmartParts SP800WS Digital Photo Frame": null,
                "Smartwatch": {
                    "Fitbit Flex": null,
                    "Fitbit One": null,
                    "Pebble": null
                },
                "Tape Recorder": {
                    "Sony M-430 Microcassette-Corder": null
                },
                "Yamaha DM1000": null,
                "Multimeter": {
                    "Keithley 199 Scanner Multimeter": null
                },
                "Nokero N222-Huron": null,
                "Nokero Shavano N220": null,
                "Solio CLASSIC2": null,
                "Zoom H1 Handy Recorder": null
            },
            "PDA": {
                "Apple PDA": {
                    "Newton MessagePad 2000": null
                },
                "BlackBerry PDA": {
                    "BlackBerry R900M": null
                },
                "Casio PDA": {
                    "Casio Cassiopeia E-125": null
                },
                "Compaq iPaq Pocket PC 3765": null,
                "Handspring PDA": {
                    "Handspring Visor Deluxe PDA": null,
                    "Handspring Visor Edge": null
                },
                "HP PDA": {
                    "HP iPAQ H2200": null,
                    "HP iPAQ h4155": null,
                    "HP iPAQ HW6515": null
                },
                "IBM PDA": {
                    "IBM WorkPad c3": null
                },
                "Palm PDA": {
                    "Palm IIIc": null,
                    "Palm IIIx": null,
                    "Palm IIIxe": null,
                    "Palm m 100": null,
                    "Palm m105": null,
                    "Palm m500": null,
                    "Palm Pilot Professional 3com": null,
                    "Palm TX": null,
                    "Palm V": null,
                    "Palm Vx": null,
                    "Palm Zire 31": null,
                    "Palm Zire 72v1": null,
                    "Tungsten E": null,
                    "Tungsten T3": null
                },
                "Psion PDA": {
                    "Psion 5": null
                },
                "Sony PDA": {
                    "Sony Clie PEG-NR70": null,
                    "Sony Clie PEG-SJ20": null,
                    "Sony Clie PEG-SL10": null,
                    "Sony Clie PEG-T615C": null,
                    "Sony Clie PEG-TG50": null,
                    "Sony Clie PEG-UX50": null
                },
                "Tapwave PDA": {
                    "Tapwave T2907US Zodiac 2": null
                }
            },
            "Solio Xcellerator and Hub Battery Pack and Solar Charger": null
        },
        "Game Console": {
            "Microsoft Game Console": {
                "Xbox": null,
                "Xbox 360": null,
                "Xbox 360 S": null,
                "Xbox One": null,
                "Microsoft Game Console Accessory": {
                    "Mad Catz Street Fighter IV FightPad": null,
                    "Microsoft Kinect": null,
                    "Microsoft XBOX 360 Quick Charge Kit": null,
                    "Turtle Beach Ear Force X11": null,
                    "Turtle Beach Ear Force X12": null,
                    "Xbox 360 Wireless Controller": null,
                    "Xbox One Kinect": null
                },
                "Xbox 360 E": null
            },
            "Sony Game Console": {
                "Sony TV Console": {
                    "PlayStation": null,
                    "PlayStation 2": null,
                    "PlayStation 2 Slimline": null,
                    "PlayStation 2 Slimline SCPH-7500x": null,
                    "PlayStation 3": null,
                    "PlayStation 3 Slim": null,
                    "PlayStation 3 Super Slim": null,
                    "PlayStation 4": null
                },
                "Sony Handheld Console": {
                    "PlayStation Vita": null,
                    "PSP 1000": null,
                    "PSP 2000": null,
                    "PSP 3000": {
                        "PSP 300x": null,
                        "PSP 300xc": null
                    },
                    "PSP E1000": null,
                    "PSP Go": null
                },
                "Sony Game Console Accessory": {
                    "DualShock 3": null,
                    "Ferrari GT 2-in-1 Force Feedback Racing Wheel": null,
                    "Logitech G27": null,
                    "PlayStation Move": null,
                    "Playstation Move Navigation Controller": null,
                    "Sony PlayStation RFU Adapter": null
                }
            },
            "Nintendo Game Console": {
                "Nintendo TV Console": {
                    "Nintendo 64": null,
                    "Nintendo Entertainment System": null,
                    "Nintendo GameCube": null,
                    "Nintendo Wii": null,
                    "Nintendo Wii U": null,
                    "Super Nintendo": null
                },
                "Nintendo Handheld Console": {
                    "Game Boy": null,
                    "Game Boy Advance": null,
                    "Game Boy Color": null,
                    "Game Boy Micro": null,
                    "Nintendo 3DS XL": null,
                    "Nintendo DS": null,
                    "Nintendo DS Lite": null,
                    "Nintendo DSi": null,
                    "Nintendo DSi XL": null,
                    "Nintendo Game Boy Advance SP": null
                },
                "Nintendo Game Console Accessory": {
                    "Nintendo GameCube Controller": null,
                    "Nintendo WaveBird Wireless Controller": null,
                    "Nintendo Wii Remote": null,
                    "Wii Balance Board": null,
                    "Wii U GamePad": null
                }
            },
            "Retro Game Console": {
                "Atari 2600": null,
                "Commodore 1341 Joystick": null,
                "Intellivision": null,
                "Leapster L-Max": null,
                "Magnavox Odyssey 100": null,
                "Nintendo Family Computer (Famicom)": null,
                "Nintendo Virtual Boy": null,
                "RCA Studio II": null,
                "Vectrex": null
            },
            "Sega Game Console": {
                "Sega CD": null,
                "Sega Dreamcast": null,
                "Sega Game Gear": null,
                "Sega Genesis": null,
                "Sega Saturn": null
            },
            "Gaems g155": null,
            "GP2X WIZ": null,
            "Nvidia Shield": null,
            "Ouya": null,
            "SNK Neo Geo AES": null
        },
        "Household": {
            "Door And Window": {
                "Door Handle": {
                    "Kwikset Key-In-Knob Lockset": null
                },
                "Garage Door Opener": {
                    "Sears Garage Door Opener": null
                }
            },
            "ferranti transistor radio": null,
            "Furniture": {
                "Hammock": {
                    "Mayan Hammock": null
                },
                "Plastic Chair": null
            },
            "Health And Personal Care": {
                "4 Function Diamond Microdermabrasion Unit SLY-08XLT. NV-07D": null,
                "Braun Oral-B Sonic Complete 4729": null,
                "Hairdryer": {
                    "Revlon 473": null
                },
                "Philips Sonicare HX6711 HealthyWhite 710": null,
                "Razor": {
                    "Braun EP100": null,
                    "Gillette Mach 3 Disposable Razor Blade": null
                },
                "Siemens sonostat 733 ultrasonic device": null,
                "UV9000 UV Therapy System": null
            },
            "Household Item": {
                "Baby Monitor": null,
                "Black and Decker Pivot Plus PD600": null,
                "Christmas tree": null,
                "Coaxial Wall Plate": null,
                "Egg": {
                    "Easter Egg": null
                },
                "Electric outlet cover": null,
                "Flashlight": {
                    "Cyclops Helios": null,
                    "HexBright FLEX LED Flashlight": null,
                    "Maglite Solitaire": null,
                    "Mini Maglite AA": null
                },
                "Fruit": {
                    "Banana": null,
                    "Orange": null
                },
                "Knife": {
                    "Ceramic Knife": null,
                    "Steel Knife": null
                },
                "Padlock": {
                    "MasterLock 1500EDBX": null
                },
                "Parabolic Solar Cooker": null,
                "Royal Heat RS-100": null
            },
            "Lawn and Garden": {
                "Lawn Mower": {
                    "Riding Mower": {
                        "Craftsman Riding Mower": null,
                        "K-Gro PowerPro": null,
                        "Lawn Mower Craftsman ZTS 7500": null,
                        "Murray Riding Mower": null
                    },
                    "Toro Lawn Mower": null,
                    "Troy-Bilt Lawn Mower": null
                },
                "Leaf Blower": null,
                "Power Flower Garden": null,
                "Weed Whacker": null,
                "Wheelbarrow": null
            },
            "Lighting": {
                "Christmas Lights": {
                    "LED Christmas Lights": null
                },
                "Floor Lamp": null,
                "Fluorescent Light": {
                    "Compact Fluorescent Lightbulb": null,
                    "T8 Fluorescent Fixture": null
                },
                "Incandescent Light": null
            },
            "Luggage": {
                "Patagonia Freewheeler": null
            },
            "Musical Instrument": {
                "Electronic Keyboard": {
                    "Akai MPK25": null,
                    "Casio CTK-501": null,
                    "MPC 2000XL": null,
                    "Yamaha YPG-225": null
                },
                "Guitar": {
                    "2000 Gibson SG Special": null,
                    "Epiphone SG Guitar": null,
                    "ESP Ltd Alexi-200": null,
                    "Guitar Accessories": {
                        "Guitar Amplifier": {
                            "Fender Frontman 15r": null
                        },
                        "TRIC Guitar Case": null
                    },
                    "Ibanez 5 String Bass Model SR405QM": null,
                    "Squier Strat Guitar": null
                },
                "Microphone": {
                    "Shure SM57": null,
                    "Shure SM58": null
                },
                "Rogue G10": null
            },
            "Plumbing": {
                "Toilet": null,
                "Water Heater": null
            },
            "Sporting Goods": {
                "Alpine Skis": null,
                "Firearm": {
                    "1911A1 45 Cal": null
                },
                "Inline Skates": null,
                "Nike Fuelband": null,
                "NIKE plus SPORTBAND": null,
                "Razor Scooter": {
                    "Razor A": null
                },
                "SolaDyne LED Lantern": null,
                "Surfboard": null
            },
            "Tool": {
                "Black and Decker 9074 Type 4": null,
                "Cordless Drill": {
                    "Black and Decker TS221 Ranger CD 2000": null,
                    "RIDGID R84015 X2": null
                },
                "Craftsman Circular Saw": null,
                "Ilco Orion Key Machine": null,
                "iOpener": null,
                "Pressure Washer": null,
                "Ryobi One plus 18V Li-ion Battery (130501002)": null,
                "SKIL 4235 Jigsaw": null,
                "Skil 88": null,
                "Smart Tweezers LCR-meter": null,
                "Toolmate 800W Jig Saw": null
            },
            "Toy": {
                "Airsoft Gun": {
                    "Gas Blowback Airsoft Magazine": null,
                    "GG airsoft m14 AEG": null,
                    "GG Combat Machine 16 Carbine": null,
                    "GG Combat Machine GBB Raider Long": null,
                    "GG Combat Machine RK47": null,
                    "GG GR14": null,
                    "GG Top Tech RK47": null,
                    "GG TR16 R4": null,
                    "GG Xtreme45": null,
                    "SG 552-1 Commando": null
                },
                "Beaba Rechargeable and Portable Pixie Night Light and Lantern": null,
                "Beanie Baby": null,
                "Big Trak": null,
                "Big Wheel": null,
                "Cabbage Patch Kid": null,
                "Care Bear": null,
                "Easy-Bake Oven": null,
                "Etch A Sketch": null,
                "Fisher-Price Laugh and Learn Train": null,
                "Furby": null,
                "iDog MP3 toy": null,
                "Jack-In-The-Box": null,
                "Kite": null,
                "Lionel Train": null,
                "Lite-Brite": null,
                "Microscope": null,
                "Mobile Armatron": null,
                "Mr. Potato Head": null,
                "My First Sony Cassette-Corder TCM-4500": null,
                "My Little Pony": null,
                "Nerf Blaster": {
                    "N-Strike Recon CS-6": null,
                    "Nerf N-Strike Maverick": null
                },
                "Nikko La Nera Junior": null,
                "Nintendogs Plush Toy": null,
                "Pet Rock": null,
                "Pleo": null,
                "Pogo Stick": null,
                "RC Helicopter": {
                    "ArduCopter": null,
                    "Parrot AR.Drone": null
                },
                "Radio Flyer Wagon": null,
                "Raggedy Ann": null,
                "RCX 1.0": null,
                "Red Ryder BB Gun": null,
                "Rubik's Cube": null,
                "Slinky": null,
                "Speak And Spell": null,
                "Tamagotchi": null,
                "Teddy Ruxpin": null,
                "Thomas Ride On Train": null,
                "Tickle Me Elmo": null,
                "Tonka Truck": null,
                "Traxxas Slash": null,
                "TRON Legacy Identity Disk": null,
                "Turnigy 9X": null,
                "View-Master": null,
                "Water Gun": null,
                "Anki Drive": null,
                "Planet Eclipse Geo3": null,
                "Wooden Toy": null,
                "Yo-Yo": null
            },
            "Nest Protect": null
        },
        "Mac": {
            "Mac Desktop": {
                "Apple XServe": null,
                "Classic Mac": {
                    "Apple IIc": null,
                    "Apple Lisa": null,
                    "Macintosh Color Classic": null,
                    "Macintosh IIsi": null,
                    "Macintosh LC II": null,
                    "Macintosh LC III": null,
                    "Macintosh Quadra 610": null,
                    "Twentieth Anniversary Mac": null
                },
                "eMac": null,
                "iMac": {
                    "iMac G3": {
                        "iMac G3 Model M4984": null,
                        "iMac G3 Model M5521": null
                    },
                    "iMac G4": {
                        "iMac G4 15\" 700 MHz EMC 1873": null,
                        "iMac G4 17 800 MHz EMC 1936": null,
                        "iMac G4 17\" Model M9168LLA": null
                    },
                    "iMac G5": {
                        "iMac G5 17\" Model A1058": null,
                        "iMac G5 17\" Model A1144": null,
                        "iMac G5 20\" Model A1076": null,
                        "iMac G5 20\" Model A1145": null
                    },
                    "iMac Intel": {
                        "iMac Intel 17\"": null,
                        "iMac Intel 20\" EMC 2105 and 2118": null,
                        "iMac Intel 20\" EMC 2133 and 2210": null,
                        "iMac Intel 20\" EMC 2266": null,
                        "iMac Intel 21.5\" EMC 2308": null,
                        "iMac Intel 21.5\" EMC 2389": null,
                        "iMac Intel 21.5\" EMC 2428": null,
                        "iMac Intel 21.5\" EMC 2544": null,
                        "iMac Intel 21.5\" EMC 2638": null,
                        "iMac Intel 24\" EMC 2111": null,
                        "iMac Intel 24\" EMC 2134 and 2211": null,
                        "iMac Intel 24\" EMC 2267": null,
                        "iMac Intel 27\" EMC 2309 and 2374": null,
                        "iMac Intel 27\" EMC 2390": null,
                        "iMac Intel 27\" EMC 2429": null,
                        "iMac Intel 27\" EMC 2546": null,
                        "iMac Intel 27\" EMC 2639": null
                    }
                },
                "Mac Mini": {
                    "Mac mini (PowerPC)": null,
                    "Mac Mini Late 2012": null,
                    "Mac Mini Mid 2010": null,
                    "Mac Mini Mid 2011": null,
                    "Mac Mini Model A1176": null,
                    "Mac Mini Model A1283": null
                },
                "Mac Pro": null,
                "Power Mac": {
                    "Power Mac G4 Cube": null,
                    "Power Mac G4 M5183": null,
                    "Power Mac G4 MDD": null,
                    "Power Mac G4 Quicksilver": null,
                    "Power Mac G5": null,
                    "Power Mac G5 Late 2005": null,
                    "Power Macintosh 8600(250)": null,
                    "Power Macintosh G3 All-In-One": null,
                    "Power Macintosh G3 Blue and White": null
                }
            },
            "Mac Hardware": {
                "Apple AC Adapter": {
                    "HyperJuice Magic Box": null
                },
                "Apple USB SuperDrive": null
            },
            "Mac Laptop": {
                "MacBook Pro": {
                    "MacBook Pro 13\"": {
                        "MacBook Pro 13\" Unibody Mid 2009": null,
                        "MacBook Pro 13\" Unibody Mid 2010": null,
                        "MacBook Pro 13\" Unibody Early 2011": null,
                        "MacBook Pro 13\" Unibody Late 2011": null,
                        "MacBook Pro 13\" Unibody Mid 2012": null,
                        "MacBook Pro 13\" Retina Display Late 2012": null,
                        "MacBook Pro 13\" Retina Display Early 2013": null,
                        "MacBook Pro 13\" Retina Display Late 2013": null
                    },
                    "MacBook Pro 15\"": {
                        "MacBook Pro 15\" Core 2 Duo Model A1211": null,
                        "MacBook Pro 15\" Core 2 Duo Models A1226 and A1260": null,
                        "MacBook Pro 15\" Core Duo Model A1150": null,
                        "MacBook Pro 15\" Unibody 2.53 GHz Mid 2009": null,
                        "MacBook Pro 15\" Unibody Late 2008 and Early 2009": null,
                        "MacBook Pro 15\" Unibody Mid 2009": null,
                        "MacBook Pro 15\" Unibody Mid 2010": null,
                        "MacBook Pro 15\" Unibody Early 2011": null,
                        "MacBook Pro 15\" Unibody Late 2011": null,
                        "MacBook Pro 15\" Retina Display Mid 2012": null,
                        "MacBook Pro 15\" Unibody Mid 2012": null,
                        "MacBook Pro 15\" Retina Display Early 2013": null,
                        "MacBook Pro 15\" Retina Display Late 2013": null
                    },
                    "MacBook Pro 17\"": {
                        "MacBook Pro 17\" Models A1151 A1212 A1229 and A1261": null,
                        "MacBook Pro 17\" Unibody": null
                    }
                },
                "MacBook Air": {
                    "MacBook Air 11\"": {
                        "MacBook Air 11\" Late 2010": null,
                        "MacBook Air 11\" Mid 2011": null,
                        "MacBook Air 11\" Mid 2012": null,
                        "MacBook Air 11\" Mid 2013": null
                    },
                    "MacBook Air 13\"": {
                        "MacBook Air 13\" Late 2010": null,
                        "MacBook Air 13\" Mid 2011": null,
                        "MacBook Air 13\" Mid 2012": null,
                        "MacBook Air 13\" Mid 2013": null,
                        "MacBook Air Models A1237 and A1304": null
                    }
                },
                "MacBook": {
                    "MacBook Core 2 Duo": null,
                    "MacBook Core Duo": null,
                    "MacBook Unibody Model A1278": null,
                    "MacBook Unibody Model A1342": null
                },
                "PowerBook": {
                    "Macintosh PowerBook 1400 Series": null,
                    "PowerBook 100 Series": {
                        "Macintosh PowerBook 165c": null,
                        "PowerBook 180": null,
                        "PowerBook 180c": null,
                        "PowerBook 190": null
                    },
                    "PowerBook 3400 M3553": null,
                    "PowerBook 500 Series": {
                        "Apple Powerbook 520": null
                    },
                    "PowerBook 5300 Series": {
                        "Apple Powerbook 5300": null,
                        "Macintosh Powerbook 5300cs": null,
                        "PowerBook 5300c": null
                    },
                    "PowerBook Duo Series": {
                        "PowerBook Duo 230": null
                    },
                    "PowerBook G3 Series": {
                        "Apple PowerBook G3 400": null,
                        "PowerBook G3 Lombard": null,
                        "PowerBook G3 Pismo": null,
                        "PowerBook G3 Wallstreet": null
                    },
                    "PowerBook G4 Aluminum Series": {
                        "PowerBook G4 Aluminum 12\"": {
                            "PowerBook G4 Aluminum 12\" 1-1.5 GHz": null,
                            "PowerBook G4 Aluminum 12\" 867 MHz": null
                        },
                        "PowerBook G4 Aluminum 15\"": {
                            "PowerBook G4 Aluminum 15\" 1-1.5 GHz": null,
                            "PowerBook G4 Aluminum 15\" 1.5-1.67 GHz": null,
                            "PowerBook G4 Aluminum 15\" 1.67 GHz": null
                        },
                        "PowerBook G4 Aluminum 17\"": {
                            "PowerBook G4 Aluminum 17\" 1-1.67 GHz": null,
                            "PowerBook G4 Aluminum 17\" 1.67 GHz (High-Res)": null
                        }
                    },
                    "PowerBook G4 Titanium Series": {
                        "PowerBook G4 Titanium DVI": null,
                        "PowerBook G4 Titanium Mercury": null,
                        "PowerBook G4 Titanium Onyx": null
                    }
                },
                "iBook": {
                    "iBook G3": {
                        "iBook G3 12\"": null,
                        "iBook G3 14\"": null,
                        "iBook G3 Clamshell": null
                    },
                    "iBook G4": {
                        "iBook G4 12\" 1.33 GHz": null,
                        "iBook G4 12\" 800 MHz-1.2 GHz": null,
                        "iBook G4 14\" 1.42 GHz": null,
                        "iBook G4 14\" 933 MHz-1.33 GHz": null
                    }
                }
            }
        },
        "Media Player": {
            "MP3 Player": {
                "iPod": {
                    "iPod Mini": null,
                    "iPod Nano": {
                        "iPod Nano 1st Generation": null,
                        "iPod Nano 2nd Generation": null,
                        "iPod Nano 3rd Generation": null,
                        "iPod Nano 4th Generation": null,
                        "iPod Nano 5th Generation": null,
                        "iPod Nano 6th Generation": null,
                        "iPod Nano 7th Generation": null
                    },
                    "iPod Original": {
                        "iPod 1st Generation": null,
                        "iPod 2nd Generation": null,
                        "iPod 3rd Generation": null,
                        "iPod 4th Generation or Photo": null,
                        "iPod 5th Generation (Video)": null,
                        "iPod Classic": null
                    },
                    "iPod Shuffle": {
                        "iPod Shuffle 1st Generation": null,
                        "iPod Shuffle 2nd Generation": null,
                        "iPod Shuffle 3rd Generation": null,
                        "iPod Shuffle 4th Generation": null
                    },
                    "iPod Touch": {
                        "iPod Touch 1st Generation": null,
                        "iPod Touch 2nd Generation": null,
                        "iPod Touch 3rd Generation": null,
                        "iPod Touch 4th Generation": null,
                        "iPod Touch 5th Generation": null,
                        "iPod Touch 5th Generation 16 GB": null
                    }
                },
                "Zune": {
                    "Microsoft Zune 30 GB": null,
                    "Microsoft Zune 80": null,
                    "Microsoft Zune HD": null,
                    "Zune Flash 2nd Generation": null
                },
                "Cirago M9030": null,
                "Creative ZEN": null,
                "Dell DJ 2nd Generation": null,
                "Digital MP3 Player HDMP3 (128 MB)": null,
                "SAMSUNG YP-K3": null,
                "SanDisk Sansa C250": null,
                "Sansa e260R": null,
                "Sansa Fuze": null,
                "Sony NW HD5": null,
                "Sony Walkman NWZ-E436F": null,
                "Creative Nomad II": null,
                "iAudio X5L": null,
                "Insignia Sport NS-4V17": null,
                "Olympus M Robe MR-100": null,
                "Sylvania SMPK4230": null,
                "ZEN V Creative Media Player": null
            },
            "Satellite Radio": {
                "Delphi XM2GO SA-10113": null,
                "Sirius Stiletto 100": null
            },
            "CD Player": {
                "Sony CD Walkman D-NF430": null,
                "Sony D-822K Car Discman": null,
                "Sony Walkman NW-E107": null,
                "Tascam CD-01U": null,
                "Teac DC-D2831": null
            },
            "Media Player Accessory": {
                "Apple A1121": null,
                "Apple Universal Dock Model A1256": null,
                "Audiovox CR8030iE5": null,
                "Bowers and Wilkins Zeppelin Air": null,
                "Griffin iFM 4027": null,
                "iHome iD95": null,
                "iHome iH27B": null,
                "iHome iH6": null,
                "iHome iH8BR": null,
                "Nextplay NP109CR": null,
                "Philips DC320 37": null,
                "Sony MDR-IF33K": null,
                "Tivoli iPAL": null,
                "XtremeMac Luna": null,
                "iHome iA5": null
            },
            "Archos 605 WiFi": null,
            "Creative Zen Vision W": null,
            "RCA Lyra X2400": null,
            "Samsung TFT Color YP-T7J": null,
            "Sandisk Sansa m230 Series mp3 player": null,
            "Sirius SP-B1 Sportster Boombox": null,
            "Sony DVP-FX730": null,
            "Sony MZ-R700 Minidisc": null,
            "Sony Radio CD player and cassette player CFD-S05": null,
            "Sony Stereo Cassette-Corder CFS-930": null,
            "Sony walkman wm-4": null,
            "Sony Walkman WM-FX20": null
        },
        "PC": {
            "PC Desktop": {
                "Asus Desktop": null,
                "Commodore 64": null,
                "Commodore Amiga 1000": null,
                "Dell Desktop": {
                    "Dell Dimension 4300S": null,
                    "Dell Dimension 4500S": null,
                    "Dell Dimension 4600": null,
                    "Dell Dimension 5150": null,
                    "Dell Inspiron 530": null,
                    "Dell Inspiron 530S": null,
                    "Dell Inspiron 531s": null,
                    "Dell Inspiron 580": null,
                    "Dell Inspiron Zino HD": null,
                    "Dell OptiPlex GX260": null,
                    "Dell Optiplex SX280": null,
                    "Dell Precision T3400": null,
                    "Dell XPS 720 H2C": null
                },
                "eMachines Desktop": {
                    "eMachines 2220": null
                },
                "Gateway Desktop": {
                    "Gateway 420GR": null
                },
                "HP Desktop": {
                    "HP Compaq dx2000MT": null,
                    "HP MS213 AIO": null,
                    "HP Pavilion 700": null,
                    "HP Pavilion a400y": null,
                    "HP Pavilion Media Center m7334n": null,
                    "HP Touchsmart 300": null,
                    "HP TouchSmart 600": null,
                    "HP Touchsmart 772 PC": null,
                    "HP Z1": null
                },
                "NeXTStation": null,
                "Old Bomgar B200": null,
                "Packard Bell 4X4 Desktop": null,
                "SiliconGraphics Onyx": null,
                "Sony Desktop": {
                    "Sony Vaio PCV-RZ14G": null,
                    "Sony VAIO VGC-LT25E": null
                },
                "Steam Machine": null,
                "TRS-80 Color Computer": null,
                "why! WDi7SSD": null
            },
            "PC Laptop": {
                "Acer Laptop": {
                    "Acer Aspire": {
                        "Acer Aspire 1410": null,
                        "Acer Aspire 3050": null,
                        "Acer Aspire 4730": null,
                        "Acer Aspire 5100": null,
                        "Acer Aspire 5315": null,
                        "Acer Aspire 5536": null,
                        "Acer Aspire 5551": null,
                        "Acer Aspire 5740G": null,
                        "Acer Aspire 5742": null,
                        "Acer Aspire 5742G": null,
                        "Acer Aspire 5750": null,
                        "Acer Aspire 7741": null,
                        "Acer Aspire 8920g": null,
                        "Acer Aspire V5": null
                    },
                    "Acer Extensa 4620": null,
                    "Acer Timeline 4810T": null,
                    "Acer Travelmate 220": null,
                    "Acer Travelmate C100 Series": null
                },
                "Advent Modena M201": null,
                "Asus Laptop": {
                    "Asus F201E": null,
                    "Asus G73": null,
                    "Asus G75VX": null,
                    "Asus K50IJ": null,
                    "Asus K53E": null,
                    "Asus N61J": null,
                    "Asus V6800V": null,
                    "Asus X401A": null,
                    "Asus X53BR": null,
                    "Asus Zenbook Touch UX31A": null,
                    "Asus Zenbook UX31A": null,
                    "Asus Zenbook UX32VD": null,
                    "Disney Netpal": null
                },
                "Averatec Laptop": {
                    "Averatec 3200": null
                },
                "Compal FL90": null,
                "Compaq Laptop": {
                    "Compaq Armada 7800": null,
                    "Compaq Evo N1000v": null,
                    "Compaq Presario C700": null,
                    "Compaq Presario CQ57": null,
                    "Compaq Presario CQ60": null,
                    "Compaq Presario CQ62": null,
                    "Compaq Presario v2000": null
                },
                "Dell Laptop": {
                    "Alienware": {
                        "Alienware M11x": null,
                        "Alienware M11xR2": null
                    },
                    "Dell Adamo": {
                        "Dell Adamo XPS": null
                    },
                    "Dell Inspiron": {
                        "Dell Inspiron 1100": null,
                        "Dell Inspiron 1150": null,
                        "Dell Inspiron 1420": null,
                        "Dell Inspiron 14R": null,
                        "Dell Inspiron 14z": null,
                        "Dell Inspiron 1500": null,
                        "Dell Inspiron 1501": null,
                        "Dell Inspiron 1521": null,
                        "Dell Inspiron 1525": null,
                        "Dell Inspiron 1526": null,
                        "Dell Inspiron 1545": null,
                        "Dell Inspiron 5100 PP07L": null,
                        "Dell Inspiron 6000": null,
                        "Dell Inspiron 600m": null,
                        "Dell Inspiron 6400": null,
                        "Dell Inspiron 8600": null,
                        "Dell Inspiron 910": null,
                        "Dell Inspiron 9100": null,
                        "Dell Inspiron 9400": null,
                        "Dell Inspiron Duo": null,
                        "Dell Inspiron E1705": null,
                        "Dell Inspiron N5010": null,
                        "Dell Inspiron n5050": null,
                        "Dell Inspiron n5110": null
                    },
                    "Dell Latitude": {
                        "Dell Latitude CS": null,
                        "Dell Latitude D520": null,
                        "Dell Latitude D600": null,
                        "Dell Latitude D610": null,
                        "Dell Latitude D620": null,
                        "Dell Latitude D630": null,
                        "Dell Latitude E5400": null,
                        "Dell Latitude E6400": null,
                        "Dell Latitude E6500": null,
                        "Dell Latitude X300": null
                    },
                    "Dell Precision": {
                        "Dell Precision M20": null,
                        "Dell Precision M65": null
                    },
                    "Dell Studio": {
                        "Dell Studio 15": null
                    },
                    "Dell Vostro": {
                        "Dell Vostro 1550": null,
                        "Dell Vostro V13": null
                    },
                    "Dell Laptop AC Adapter": null,
                    "Dell XPS": {
                        "Dell XPS 1340": null,
                        "Dell XPS 14": null,
                        "Dell XPS M1210": null,
                        "Dell XPS M1330": null,
                        "Dell XPS M1530": null,
                        "Dell XPS15z": null
                    }
                },
                "Fujitsu Laptop": {
                    "Fujitsu LifeBook N3510": null,
                    "Fujitsu LIFEBOOK P7010D": null,
                    "Fujitsu Lifebook UH572": null,
                    "Fujitsu Siemens Esprimo Mobile v5515": null
                },
                "Gateway Laptop": {
                    "Gateway 600YG2": null,
                    "Gateway ID47H07u": null,
                    "Gateway KAV60 LT2016U Netbook": null,
                    "Gateway MD2614u": null,
                    "Gateway MT3707": null,
                    "Gateway NV53A24u": null,
                    "Gateway P5WS0": null,
                    "Gateway SA1": null
                },
                "HP Laptop": {
                    "HP 430 Notebook": null,
                    "HP Compaq": {
                        "HP Compaq 6730b": null,
                        "HP Compaq nc6400": null,
                        "HP Compaq nx7010 Business Notebook": null,
                        "HP Compaq nx7400": null
                    },
                    "HP Elitebook 6930p": null,
                    "HP EliteBook 8440p": null,
                    "HP EliteBook 8530w": null,
                    "HP Envy M6-1125dx": null,
                    "HP G50": null,
                    "HP G60": null,
                    "HP G62": null,
                    "HP G71": null,
                    "HP Pavilion": {
                        "HP Pavilion dv1000": null,
                        "HP Pavilion dv2000": null,
                        "HP Pavilion DV2160BR": null,
                        "HP Pavilion dv2601tx": null,
                        "HP Pavilion DV3": null,
                        "HP Pavilion dv4t": null,
                        "HP Pavilion dv5000": null,
                        "HP Pavilion dv6000": null,
                        "HP Pavilion dv7": null,
                        "HP Pavilion dv9000": null,
                        "HP Pavilion g6-1b50us": null,
                        "HP Pavilion ZD7000": null,
                        "HP Pavilion zd8000": null
                    },
                    "HP probook 6560b": null
                },
                "IBM Laptop": {
                    "IBM ThinkPad 560z": null,
                    "IBM ThinkPad A30": null,
                    "IBM ThinkPad R40": null,
                    "IBM ThinkPad T23": null,
                    "IBM ThinkPad T30": null,
                    "IBM ThinkPad T40": null,
                    "IBM ThinkPad T41": null,
                    "IBM ThinkPad T42": null,
                    "IBM Thinkpad T60": null,
                    "IBM Thinkpad T61": null
                },
                "Lenovo Laptop": {
                    "Lenovo Essential G580": null,
                    "Lenovo G570": null,
                    "Lenovo IdeaPad": null,
                    "Lenovo ThinkPad R61i": null,
                    "Lenovo Thinkpad T430": null,
                    "Lenovo ThinkPad T520": null,
                    "Lenovo Thinkpad T61p": null,
                    "ThinkPad W500": null
                },
                "Medion Laptop": {
                    "Medion Akoya MD 96420": null,
                    "Medion Akoya MD 98560": null
                },
                "OLPC": {
                    "OLPC XO-1": null,
                    "OLPC XO-1.5": null
                },
                "Panasonic Laptop": {
                    "Panasonic Toughbook CF-29": null
                },
                "Samsung Laptop": {
                    "Samsung Chromebook 11.6": null,
                    "Samsung NC110": null,
                    "Samsung NP300E5A": null,
                    "Samsung Series 5 3G Chromebook": null
                },
                "Sharp PC-MM20": null,
                "Sony Laptop": {
                    "Sony Vaio Duo 11": null,
                    "Sony VAIO FZ": null,
                    "Sony VAIO P": null,
                    "Sony Vaio PCG-4K1L": null,
                    "Sony VAIO PCG-6J2L": null,
                    "Sony VAIO PCG-7A2L": null,
                    "Sony VAIO PCG-91111M": null,
                    "Sony VAIO PCG-933A": null,
                    "Sony VAIO PCG-981L": null,
                    "Sony VAIO PCG-F360": null,
                    "Sony VAIO PCG-F420": null,
                    "Sony VAIO VGN T140P": null,
                    "Sony VAIO VGN-FE880E": null,
                    "Sony VAIO VGN-FW 590": null,
                    "Sony VAIO VGN-FZ290": null,
                    "Sony VAIO VGN-S260": null,
                    "Sony VAIO VGN-UX27GN": null,
                    "Sony VAIO VPC-EB33FM": null,
                    "Sony Vaio VPCF126FM": null
                },
                "Toshiba Laptop": {
                    "Toshiba Equium A210": null,
                    "Toshiba Port\u00e9g\u00e9": {
                        "Toshiba Portege M300": null,
                        "Toshiba Portege M400": null,
                        "Toshiba Portege R500": null
                    },
                    "Toshiba Satellite": {
                        "Toshiba L755": null,
                        "Toshiba Satellite 1805-S177": null,
                        "Toshiba Satellite A105-S4011": null,
                        "Toshiba Satellite A105-S4284": null,
                        "Toshiba Satellite A205-S4577": null,
                        "Toshiba Satellite A210": null,
                        "Toshiba Satellite A215": null,
                        "Toshiba Satellite A215 S4697": null,
                        "Toshiba Satellite A75-S226": null,
                        "Toshiba Satellite A85-S107 15\"": null,
                        "Toshiba Satellite C655-S5212": null,
                        "Toshiba Satellite C655D-S5084": null,
                        "Toshiba Satellite C655D-S5509": null,
                        "Toshiba Satellite E105-S1602": null,
                        "Toshiba Satellite L300": null,
                        "Toshiba Satellite L305-S5875": null,
                        "Toshiba Satellite L305-S5946": null,
                        "Toshiba Satellite L355-S7831 Laptop": null,
                        "Toshiba Satellite L45-S7423": null,
                        "Toshiba Satellite L455-S5975": null,
                        "Toshiba Satellite L645D-S4056": null,
                        "Toshiba Satellite L655D-S5095": null,
                        "Toshiba Satellite L855-S5210": null,
                        "Toshiba Satellite M305D-S4829": null,
                        "Toshiba Satellite M45": null,
                        "Toshiba Satellite M55-S135": null,
                        "Toshiba Satellite M70": null,
                        "Toshiba Satellite U405D-S2902": null
                    },
                    "Toshiba Tecra M3": null,
                    "Toshiba NB205 N330PK": null
                },
                "Vizio Thin and Light": null,
                "why! W253EU": null
            },
            "PC Netbook": {
                "Acer Netbook": {
                    "Acer Aspire One 533": null,
                    "Acer Aspire One A0751h": null,
                    "Acer Aspire One D150": null,
                    "Acer Aspire One D255E": null,
                    "Acer Aspire One ZG5": null
                },
                "Asus Netbook": {
                    "Asus Eee PC 1000HE": null,
                    "ASUS Eee PC 1001PX": null,
                    "Asus Eee PC 1005HA": null,
                    "Asus Eee PC 1008ha": null,
                    "Asus EEE PC 1015PN": null,
                    "ASUS Eee PC 1018P": null,
                    "Asus Eee PC 1215N": null,
                    "Asus Eee PC 900": null,
                    "Asus Eee PC T91MT": null,
                    "Asus EEEPC 1215B": null
                },
                "Compaq Mini 110": null,
                "Dell Netbook": {
                    "Dell Inspiron 1018": null,
                    "Dell Inspiron Mini 1012": null
                },
                "HP Netbook": {
                    "HP Mini 1000": null,
                    "HP Mini 110": null,
                    "HP Mini 210": null,
                    "HP Mini 210-2070NR": null,
                    "HP Mini 311": null,
                    "HP Mini 311 1000NR": null
                },
                "Nokia Booklet 3G": null,
                "Samsung N150": null,
                "Toshiba Libretto 50CT": null
            }
        },
        "Phone": {
            "Asus Phone": {
                "Asus Padfone 2": null,
                "Garmin Nuvifone G60": null
            },
            "Audiovox Phone": {
                "Audiovox CDM-8900": null,
                "Audiovox CDM-8910": null
            },
            "BlackBerry Phone": {
                "BlackBerry 7100g": null,
                "BlackBerry 7105t": null,
                "BlackBerry 7130e": null,
                "BlackBerry 7280": null,
                "BlackBerry 7290": null,
                "BlackBerry 7510": null,
                "BlackBerry 7520": null,
                "BlackBerry 8700c": null,
                "BlackBerry 8703e": null,
                "BlackBerry 8820": null,
                "BlackBerry 8830": null,
                "BlackBerry Bold": {
                    "BlackBerry Bold 9000": null,
                    "Blackberry Bold 9650": null,
                    "BlackBerry Bold 9700": null,
                    "Blackberry Bold 9900": null
                },
                "BlackBerry Curve": {
                    "BlackBerry Curve 8310": null,
                    "Blackberry Curve 8320": null,
                    "Blackberry Curve 8330": null,
                    "BlackBerry Curve 8520": null,
                    "BlackBerry Curve 8530": null,
                    "BlackBerry Curve 8900": null
                },
                "BlackBerry Pearl 8100": null,
                "BlackBerry Pearl 8130": null,
                "BlackBerry Storm": null,
                "BlackBerry Torch 9860": null,
                "BlackBerry Tour 9630": null,
                "BlackBerry World Edition 8830": null,
                "BlackBerry Z10": null
            },
            "Cisco Phone": {
                "Cisco Unified IP Phone 7911G": null
            },
            "General Electric Phone": {
                "General Electric Telephone 2-9710A": null
            },
            "HTC Phone": {
                "Cingular 8125": null,
                "HTC Aria": null,
                "HTC Desire": null,
                "HTC Desire HD": null,
                "HTC Desire X": null,
                "HTC Droid DNA": null,
                "HTC Droid Eris": null,
                "HTC Droid Incredible": null,
                "HTC Evo 3D": null,
                "HTC Evo 4G": null,
                "HTC Evo 4G LTE": null,
                "HTC Evo Shift 4G": null,
                "HTC Excalibur": null,
                "HTC Explorer": null,
                "HTC Fortress": null,
                "HTC Fuze": null,
                "HTC HD2": null,
                "HTC HD7": null,
                "HTC Hero": null,
                "HTC Incredible S": null,
                "HTC Inspire 4G": null,
                "HTC Magic": null,
                "HTC Maple 100": null,
                "HTC myTouch 3G": null,
                "HTC MyTouch 4G": null,
                "HTC One": null,
                "HTC One Mini": null,
                "HTC One SV": null,
                "HTC One X": null,
                "HTC Ozone": null,
                "HTC Sensation": null,
                "HTC Sensation XL": null,
                "HTC SMT 6175": null,
                "HTC Surround": null,
                "HTC Thunderbolt": null,
                "HTC Touch": null,
                "HTC Touch Pro 2": null,
                "HTC Touch Pro CDMA": null,
                "HTC Touch Pro CDMA Verizon": null,
                "HTC TouchPro MP6950": null,
                "HTC Warhawk": null,
                "HTC Wildfire S": null,
                "HTC Wizard 100": null,
                "HTC Wizard 200": null,
                "Nexus One": null,
                "T-Mobile G1": null,
                "T-Mobile G2": null,
                "T-Mobile SDA (HTC Tornado)": null
            },
            "Huawei Phone": {
                "Huawei u8150": null
            },
            "i-Mate Phone": {
                "i-Mate Ultimate 8502": null
            },
            "Inter-tel Phone": {
                "Inter-tel IP 8660": null
            },
            "iPhone": {
                "iPhone 1st Generation": null,
                "iPhone 3G": null,
                "iPhone 3GS": null,
                "iPhone 4": null,
                "iPhone 4 Verizon": null,
                "iPhone 4S": null,
                "iPhone 5": null,
                "iPhone 5c": null,
                "iPhone 5s": null
            },
            "Kyocera Phone": {
                "KDDI Kyocera A5521K": null,
                "Kyocera Opal S14": null,
                "Kyocera Oystr": null
            },
            "LG Phone": {
                "LG 1010": null,
                "LG CF360": null,
                "LG CG180": null,
                "LG Chocolate": null,
                "LG Chocolate 3": null,
                "LG Chocolate Touch VX-8575": null,
                "LG Cosmos": null,
                "LG Cosmos 2": null,
                "LG CU515": null,
                "LG CU515 SKU 64743 Device": null,
                "LG Dare": null,
                "LG EnV Touch VX11000": null,
                "LG EnV VX9900": null,
                "LG env2 vx9100": null,
                "LG enV3 (VX9200)": null,
                "LG Escape (p870)": null,
                "LG G2": null,
                "LG G2X (P999)": null,
                "LG GT505": null,
                "LG Incite": null,
                "LG KF700": null,
                "LG kg 195": null,
                "LG KP100": null,
                "LG KP500 Cookie": null,
                "LG L1200": null,
                "LG Lotus (LX600)": null,
                "LG Lucid VS840": null,
                "LG LX150": null,
                "LG LX160": null,
                "LG Muziq LX570": null,
                "LG Neon GT 365": null,
                "LG Neon II": null,
                "LG Net10": null,
                "LG Optimus 2X": null,
                "LG Optimus 3D Max": null,
                "LG Optimus Black P970": null,
                "LG Optimus G": null,
                "LG Quantum (C900)": null,
                "LG Rumor (LX260)": null,
                "LG Shine": null,
                "LG TP 1100": null,
                "LG Venice": null,
                "LG Versa": null,
                "LG Voyager": null,
                "LG Vu CU920": null,
                "LG VX3100": null,
                "LG VX3200": null,
                "LG VX4400": null,
                "LG VX4500": null,
                "LG VX5200": null,
                "LG VX5400": null,
                "LG VX5500": null,
                "LG VX6000": null,
                "LG VX6100": null,
                "LG VX7000": null,
                "LG VX8350 Repair": null,
                "LG VX8550": null,
                "LG VX8560": null,
                "LG VX8700": null,
                "LG VX9800": null,
                "LG Xenon": null,
                "Nexus 4": null,
                "Nexus 5": null
            },
            "Motorola Phone": {
                "Motorola 120c": null,
                "Motorola Adventure V750": null,
                "Motorola Atrix 4G": null,
                "Motorola C139": null,
                "Motorola C168": null,
                "Motorola C290": null,
                "Motorola C350": null,
                "Motorola California Mobile Phone": null,
                "Motorola Cliq": null,
                "Motorola Clutch i465": null,
                "Motorola Defy": null,
                "Motorola Defy XT": null,
                "Motorola Droid": null,
                "Motorola Droid 2": null,
                "Motorola Droid 3": null,
                "Motorola Droid 4": null,
                "Motorola Droid Bionic": null,
                "Motorola Droid RAZR": null,
                "Motorola Droid RAZR Maxx": null,
                "Motorola Droid X": null,
                "Motorola E815": null,
                "Motorola ES400": null,
                "Motorola i1000plus": null,
                "Motorola i265": null,
                "Motorola i450 Boost Mobile": null,
                "Motorola i560": null,
                "Motorola i710": null,
                "Motorola i850": null,
                "Motorola i880": null,
                "Motorola Krave": null,
                "Motorola Krzr K1m": null,
                "Motorola Moto Q": null,
                "Motorola MOTO W755 Cell Phone": null,
                "Motorola Moto X": null,
                "Motorola Q Global": null,
                "Motorola Q700 Sidekick": null,
                "Motorola RAZR v3": null,
                "Motorola Razr V3c": null,
                "Motorola RIZR Z3": null,
                "Motorola SLVR L7": null,
                "Motorola t720c": null,
                "Motorola V180": null,
                "Motorola V188": null,
                "Motorola V276": null,
                "Motorola V325": null,
                "Motorola V3i": null,
                "Motorola V551": null,
                "Motorola V557": null,
                "Motorola V60c": null,
                "Motorola V60i": null,
                "Motorola V60s": null,
                "Motorola V710": null,
                "Motorola W385": null,
                "Motorola W490": null
            },
            "Nokia Phone": {
                "Nokia 1100b RH-36": null,
                "Nokia 1110": null,
                "Nokia 1650": null,
                "Nokia 2115i": null,
                "Nokia 2128i": null,
                "Nokia 2366i": null,
                "Nokia 2610": null,
                "Nokia 2630b": null,
                "Nokia 2690": null,
                "Nokia 3120": null,
                "Nokia 3210": null,
                "Nokia 3300B": null,
                "Nokia 3310": null,
                "Nokia 3360": null,
                "Nokia 3395": null,
                "Nokia 3410": null,
                "Nokia 3560": null,
                "Nokia 5130 XpressMusic": null,
                "Nokia 5233": null,
                "Nokia 5310b XpressMusic": null,
                "Nokia 5800 XpressMusic": null,
                "Nokia 6010": null,
                "Nokia 6030": null,
                "Nokia 6061": null,
                "Nokia 6085h": null,
                "Nokia 6086": null,
                "Nokia 6102i": null,
                "Nokia 6108": null,
                "Nokia 6133": null,
                "Nokia 6200 Classic": null,
                "Nokia 6230b": null,
                "Nokia 6234": null,
                "Nokia 6236i": null,
                "Nokia 6300": null,
                "Nokia 6303": null,
                "Nokia 6310i": null,
                "Nokia 6350-1b": null,
                "Nokia 6500 Slide": null,
                "Nokia 6555b": null,
                "Nokia 6560": null,
                "Nokia 6590i": null,
                "Nokia 6760 slide": null,
                "Nokia 8260": null,
                "Nokia 8265": null,
                "Nokia 8290": null,
                "Nokia 8390": null,
                "Nokia Asha 200": null,
                "Nokia Asha 201": null,
                "Nokia C1-02": null,
                "Nokia C3-01": null,
                "Nokia C5-03": null,
                "Nokia E61i": null,
                "Nokia E62": null,
                "Nokia E63": null,
                "Nokia E71": null,
                "Nokia E71x": null,
                "Nokia E72": null,
                "Nokia E90": null,
                "Nokia Lumia 520": null,
                "Nokia Lumia 710": null,
                "Nokia Lumia 800": null,
                "Nokia Lumia 900": null,
                "Nokia Lumia 920": null,
                "Nokia N70": null,
                "Nokia N73": null,
                "Nokia N8": null,
                "Nokia N800": null,
                "Nokia N9": null,
                "Nokia N900": null,
                "Nokia N95 ": null,
                "Nokia N95 8GB": null,
                "Nokia X3": null,
                "Nokia X6": null
            },
            "Nortel Phone": {
                "Nortel Networks i2004 IP": null
            },
            "Palm Phone": {
                "Palm Centro": null,
                "Palm P101UNA": null,
                "Palm Pre": null,
                "Palm Treo 600": null,
                "Palm Treo 650": null,
                "Palm Treo 680": null,
                "Palm Treo 700P": null,
                "Palm Treo 700w": null,
                "Palm Treo 755p": null,
                "Palm Treo Pro": null,
                "Palm Zire 71": null,
                "PalmOne Zire 72": null
            },
            "Panasonic Phone": {
                "Panasonic EB TX320ASW": null,
                "Panasonic GU87": null,
                "Panasonic KX-T4000R Cordless Phone": null
            },
            "Philips Phone": {
                "Philips Fisio 120": null
            },
            "Phone Accessory": {
                "Bluetooth Headset": {
                    "Bluetrek Skin": null,
                    "Jabra Clipper": null,
                    "Motorola HK210": null
                },
                "iPhone 1st Generation Dock": null,
                "Metrans MWT01 Qi Wireless Charger": null,
                "Nexus 4 Wireless Charger": null,
                "Palm Touchstone Charger": null,
                "Plantronics CS50 Headset": null
            },
            "Samsung Phone": {
                "Nexus S": null,
                "Samsung Ace": null,
                "Samsung Alias 2": null,
                "Samsung BlackJack": null,
                "Samsung BlackJack II": null,
                "Samsung Brightside": null,
                "Samsung Captivate": null,
                "Samsung Droid Charge": null,
                "Samsung E1410": null,
                "Samsung Epic 4G": null,
                "Samsung Epic 4G Touch": null,
                "Samsung Epix": null,
                "Samsung Eternity": null,
                "Samsung Fascinate": null,
                "Samsung Freeform 4": null,
                "Samsung Galaxy 551": null,
                "Samsung Galaxy Ace": null,
                "Samsung Galaxy Ace II x": null,
                "Samsung Galaxy Nexus": null,
                "Samsung Galaxy Note": null,
                "Samsung Galaxy Note II": null,
                "Samsung Galaxy S": null,
                "Samsung Galaxy S 4G": null,
                "Samsung Galaxy S II": null,
                "Samsung Galaxy S III": null,
                "Samsung Galaxy S4": null,
                "Samsung Galaxy S Duos": null,
                "Samsung Galaxy SL": null,
                "Samsung Galaxy S Plus": null,
                "Samsung Galaxy S Vibrant": null,
                "Samsung Galaxy W SGH-T679M": null,
                "Samsung Glyde": null,
                "Samsung GT-C3300K champ": null,
                "Samsung GT-E2120": null,
                "Samsung Impression": null,
                "Samsung Instinct": null,
                "Samsung Intensity II": null,
                "Samsung Intercept": null,
                "Samsung Jack": null,
                "Samsung Jitterbug": null,
                "Samsung Juke": null,
                "Samsung Mythic SGH-a897": null,
                "Samsung Omnia i910": null,
                "Samsung Propel": null,
                "Samsung Ativ S": null,
                "Samsung Galaxy Note 3": null,
                "Samsung Galaxy S Blaze": null,
                "Samsung Galaxy Y Duos": null,
                "Samsung Moment SPH M900": null,
                "Samsung Rant": null,
                "Samsung Rogue": null,
                "Samsung SCH-3500": null,
                "Samsung SCH-8500": null,
                "Samsung SCH-A310": null,
                "Samsung SCH-A670": null,
                "Samsung SCH-A890": null,
                "Samsung SCH-A950": null,
                "Samsung SCH-U340": null,
                "Samsung SGH A707": null,
                "Samsung SGH-A237": null,
                "Samsung SGH-A847": null,
                "Samsung SGH-C450": null,
                "Samsung SGH-E317": null,
                "Samsung SGH-M620": null,
                "Samsung SGH-X105": null,
                "Samsung SGH-X450": null,
                "Samsung SGH-X495": null,
                "Samsung SPH-A500": null,
                "Samsung SPH-A660": null,
                "Samsung SPH-A760": null,
                "Samsung Star": null,
                "Samsung Stratosphere": null
            },
            "Sharp Phone": {
                "Microsoft Kin Two": null,
                "Sharp FX": null
            },
            "Sidekick Phone": {
                "Sidekick II": null
            },
            "Sony Ericsson Phone": {
                "Ericsson A2628": null,
                "Ericsson CF 388": null,
                "Sony Ericsson 760a": null,
                "Sony Ericsson J108i": null,
                "Sony Ericsson J22Oi": null,
                "Sony Ericsson K750i": null,
                "Sony Ericsson K810i": null,
                "Sony Ericsson QuickShare T630": null,
                "Sony Ericsson s710a": null,
                "Sony Ericsson T68i": null,
                "Sony Ericsson TM506": null,
                "Sony Ericsson Vivaz (U5)": null,
                "Sony Ericsson W200i": null,
                "Sony Ericsson W350a": null,
                "Sony Ericsson W518a": null,
                "Sony Ericsson W580i": null,
                "Sony Ericsson w600i": null,
                "Sony Ericsson W810i": null,
                "Sony Ericsson Xperia Mini Pro SK17i": null,
                "Sony Ericsson Xperia miro": null,
                "Sony Ericsson Xperia Play": null,
                "Sony Ericsson XPERIA X1": null,
                "Sony Ericsson Xperia X10": null,
                "Sony Ericsson Xperia X10 Mini E10i": null,
                "Sony Ericsson Xperia X10 Mini Pro U20i": null,
                "Sony Ericsson z300": null,
                "Sony Ericsson Z500a": null,
                "Sony W910i": null,
                "Sony Xperia Arc S": null,
                "Sony Xperia go": null,
                "Sony Xperia U": null
            },
            "Toshiba Phone": {
                "Toshiba A1304T": null
            },
            "Trolltech Greenphone": null,
            "UTStarcom Phone": {
                "UTStarcom CDM8945vw": null,
                "Verizon Wireless CDM 7075": null
            },
            "Zapp Phone": {
                "Hyundai H-150": null
            },
            "ZTE Phone": {
                "ZTE Racer II": null
            },
            "ALCATEL One Touch 222": null,
            "Fairphone": null,
            "Kyocera Rise": null,
            "Pantech Phone": {
                "Pantech Crux": null
            },
            "Sanyo SCP-8100": null,
            "Uniden Phone": {
                "Uniden EXP 371": null
            }
        },
        "Skills": {
            "Basic Sewing": null,
            "Electronics Skills 101": null,
            "Fire": null,
            "iFixit": null,
            "Nerf War": null,
            "Software": {
                "Ubuntu Linux": null
            },
            "Soldering": {
                "Through-Hole Soldering": null
            }
        },
        "Tablet": {
            "iPad": {
                "iPad 2 CDMA": null,
                "iPad 2 GSM": null,
                "iPad 2 Wi-Fi EMC 2415": null,
                "iPad 2 Wi-Fi EMC 2560": null,
                "iPad 3 4G": null,
                "iPad 3 Wi-Fi": null,
                "iPad 3G": null,
                "iPad 4 CDMA": null,
                "iPad 4 GSM": null,
                "iPad 4 Wi-Fi": null,
                "iPad Accessories": {
                    "iPad 2 Smart Cover": null,
                    "iPad ClamCase": null
                },
                "iPad Air": null,
                "iPad Mini": {
                    "iPad Mini CDMA": null,
                    "iPad Mini GSM": null,
                    "iPad Mini Retina Display": null,
                    "iPad Mini Wi-Fi": null
                },
                "iPad Wi-Fi": null
            },
            "Nexus Tablet": {
                "Nexus 10": null,
                "Nexus 7": null,
                "Nexus 7 2nd Generation": null
            },
            "Dell Tablet": {
                "Dell Streak": null,
                "Dell XPS 10": null
            },
            "HP Tablet": {
                "HP TouchPad": null
            },
            "Kindle Tablet": {
                "Amazon Kindle First Generation": null,
                "Kindle 2": null,
                "Kindle 3": null,
                "Kindle 4": null,
                "Kindle DX": null,
                "Kindle Fire": null,
                "Kindle Fire HD": null,
                "Kindle Fire HD 2013": null,
                "Kindle Fire HD 8.9\"": null,
                "Kindle Fire HDX 7\"": null,
                "Kindle Fire HDX 8.9\"": null,
                "Kindle First Generation": null,
                "Kindle Paperwhite": null
            },
            "Microsoft Tablet": {
                "Microsoft Surface": null,
                "Microsoft Surface Pro": null,
                "Microsoft Surface Pro 2": null
            },
            "Motorola Tablet": {
                "Motorola Xoom": null
            },
            "Samsung Tablet": {
                "Samsung E60": null,
                "Samsung Galaxy Note 10.1": null,
                "Samsung Galaxy Tab": null,
                "Samsung Galaxy Tab 10.1": null,
                "Samsung Galaxy Tab 2 10.1": null,
                "Samsung Galaxy Tab 2 7.0": null,
                "Samsung Galaxy Tab 3 7.0": null
            },
            "Acer Iconia Tab Tablet": {
                "Acer Iconia Tab A500": null
            },
            "Archos Tablet": null,
            "Asus Tablet": {
                "Asus Eee Pad Transformer TF101 Mobile Docking": null,
                "Asus Eee Slate EP121": null,
                "Asus Transformer Infinity TF700": null,
                "Asus Transformer Pad TF300": null,
                "Eee Pad Transformer Prime TF201": null
            },
            "Barnes And Noble Nook Tablet": {
                "Nook Simple Touch with GlowLight": null,
                "Nook Tablet": null
            },
            "BlackBerry Tablet": {
                "BlackBerry PlayBook": null
            },
            "Coby Tablet": null,
            "Creative Ziio 7\"": null,
            "LeapPad Tablet": {
                "LeapPad Explorer Tablet": null
            },
            "Lenovo Tablet": null,
            "Motion Computing Tablet": {
                "Motion Computing LE1600": null
            },
            "Sony Reader Wi-Fi PRS-T1": null,
            "Vizio Tablet": {
                "Vizio VTAB1008": null
            }
        },
        "Vehicle": {
            "Aircraft Part": {
                "Bendix Magneto": null
            },
            "Bicycle": {
                "Cruiser Bike": null,
                "Mountain Bike": {
                    "Giant Reign 2": null,
                    "Raleigh M20": null,
                    "Specialized Expedition": null
                },
                "Road Bike": {
                    "Nishiki Aero II": null
                },
                "Trek 820": null
            },
            "Free Wheelchair Mission GEN 1": null,
            "GEN 2 Wheelchair": null,
            "Motorcycle": {
                "1977 Columbia Commuter": null,
                "1987-1993 Kawasaki Ninja 500": null,
                "1994-2009 Kawasaki Ninja 500": null,
                "1999-2002 Suzuki SV650": null,
                "2004-2009 Yamaha Vino 125": null,
                "49 CC Gas Scooter": null,
                "Harley-Davidson Sportster Evolution": null,
                "Piaggio X9 500": null,
                "Suzuki FA50 Moped": null,
                "Vespa Large Frame": null,
                "Yamaha FZR1000": null
            },
            "Skateboard": null,
            "Tractor": {
                "John Deere 870": null
            },
            "Vehicle Accessory": {
                "Lezyne Micro Drive Rear": null
            }
        }
    },
    "display_titles": {
        "Fasteners": "Fastener",
        "Keystone KSTAD70A": "Keystone KSTAD70A 70-pint Dehumidifier",
        "Black and Decker Toast R Oven": "Black and Decker Toast R Oven TRO200 ",
        "Eureka 1660SP": "Eureka The Boss\u00ae 3-in-1 166OSP",
        "Canon PowerShot A1200": "Canon PowerShot 1200",
        "Canon PowerShot SD 600": "Canon PowerShot SD600",
        "Sony Cyber-shot DSC-P52": "Sony Cybershot DSC-P52",
        "2000 Jeep Grand Cherokee 4dr 4x4": "1999-2004 Jeep Grand Cherokee",
        "1990-1999 Toyota MR2": "Toyota MR2 MK2",
        "Apple Pro Speakers M8756": "Apple Pro Speaker M8756",
        "Computer Speakers": "Computer Speaker",
        "NEC LCD1770NX": "NEC MultiSync LCD1770NX",
        "Apple Keyboard A1048": "Apple Keyboard A1048 ",
        "Apple AirPort Extreme 802.11n 1408": "Apple AirPort Extreme Model A1408",
        "HP Laserjet 1200 Laser Printer": "HP Laserjet 1200",
        "HP PhotoSmart 2575 All-in-One Printer": "HP PhotoSmart 2575 All-in-One",
        "HP PSC 2410 Photosmart All In One Printer": "HP PSC 2410 Photosmart All In One",
        "Samsung ML2510": "Samsung ML-2510",
        "Philips Portable Speaker SBA1610 37": "Philips SBA1610",
        "Logik LPV2250 DVB Freeview PVR": "Logik LPV 2250 DVB Freeview PVR",
        "LG 60LM6450 60inch Full HD 3D LED Television": "LG 60LM6450 60inch LED Television",
        "Mitsubishi WD-60737": "Mitsubishi Electronics WD-60737",
        "Nintendo Wii Remote": "Nintendo Wii Remote (Wiimote)",
        "ferranti transistor radio": "Ferranti PT1010 Transistor Radio",
        "Philips Sonicare HX6711 HealthyWhite 710": "Philips Sonicare HX6711\/02 HealthyWhite 710",
        "MPC 2000XL": "MPC 2000XL Music Production Controller",
        "Alpine Skis": "Alpine Ski",
        "Inline Skates": "Inline Skate",
        "Nike Fuelband": "Nike+ Fuelband",
        "NIKE plus SPORTBAND": "NIKE + SPORTBAND",
        "GG airsoft m14 AEG": "GG Airsoft M-14 AEG",
        "Power Macintosh G3 Blue and White": "Power Macintosh G3 (Blue and White)",
        "iHome iH8BR": "iHome iH8",
        "Philips DC320 37": "Philips DC320\/37",
        "Samsung TFT Color YP-T7J": "Samsung TFT Color YP-T7J Device Page",
        "Sandisk Sansa m230 Series mp3 player": "Sandisk Sansa m230",
        "Sony Radio CD player and cassette player CFD-S05": "Sony Radio CFD-S05",
        "Compal FL90": "Compal - Zitech",
        "Dell Inspiron 910": "Dell Inspiron 910 Laptop",
        "Dell XPS15z": "Dell XPS 15z",
        "Gateway KAV60 LT2016U Netbook": "Gateway KAV60 LT2016U",
        "Gateway MT3707": "Gateway MT370",
        "Toshiba Satellite A215 S4697": "Toshiba Satellite A215 S4697 Laptop",
        "Toshiba Satellite L300": "Toshiba Satellite L300 Laptop",
        "HTC Hero": "HTC Hero 200",
        "LG Net10": "LG Net10 300",
        "Nokia 2690": "Nokia Phone 2690",
        "Palm P101UNA": "Palm Pre Plus P101UNA",
        "Samsung Galaxy Ace II x": "Samsung Galaxy Ace 2x",
        "Samsung Galaxy W SGH-T679M": "Samsung Galaxy W",
        "Samsung SGH A707": "Samsung SGH-A707",
        "Sony Ericsson Vivaz (U5)": "Sony Ericsson  Vivaz (U5)",
        "Sony W910i": "Sony Ericsson W910i",
        "Verizon Wireless CDM 7075": "Verizon Wireless CDM7075",
        "Hyundai H-150": "Zapp Hyundai H-150",
        "iFixit": "iFixit How-To",
        "GEN 2 Wheelchair": "Free Wheelchair Mission GEN_2"
    }
}
```
```

### GET /wikis/{namespace}

Returns a flat list of light wiki objects.

#### Query Parameters

modifiedSince — Optional — *integer*
:   The earliest modified date for a wiki to include in a response. Corresponds to a UNIX timestamp.

offset — Optional — *integer*
:   The number of wikis to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of wikis to include in the response. Range: [1, 200]. Defaults to 20.

langid — Optional — *string*
:   Return the list in the langid specified, if available, defaulting to the source langid.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "dataType": "wiki",
        "wikiid": 12084,
        "title": "1911A1 45 Cal",
        "display_title": "1911A1 45 Cal",
        "namespace": "CATEGORY",
        "summary": "Repair guides for the 1911 Firearm",
        "url": "https:\/\/www.ifixit.com\/Device\/1911A1_45_Cal",
        "text": "Repair guides for the 1911 Firearm",
        "image": {
            "id": 189345,
            "guid": "ebDCHhajmRBFDTmG",
            "mini": "https:\/\/www.ifixit.com\/igi\/ebDCHhajmRBFDTmG.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/ebDCHhajmRBFDTmG.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/ebDCHhajmRBFDTmG.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/ebDCHhajmRBFDTmG.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/ebDCHhajmRBFDTmG.large",
            "huge": "https:\/\/www.ifixit.com\/igi\/ebDCHhajmRBFDTmG.huge",
            "original": "https:\/\/www.ifixit.com\/igi\/ebDCHhajmRBFDTmG"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 18800,
        "title": "1960-1966 Chevrolet Pickup",
        "display_title": "1960-1966 Chevrolet Pickup",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the first generation of C\/K pickup trucks.",
        "url": "https:\/\/www.ifixit.com\/Device\/1960-1966_Chevrolet_Pickup",
        "text": "Repair guides and support for the first generation of C\/K pickup trucks.",
        "image": {
            "id": 318155,
            "guid": "xTRIR2xBmOBwnn2W",
            "mini": "https:\/\/www.ifixit.com\/igi\/xTRIR2xBmOBwnn2W.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/xTRIR2xBmOBwnn2W.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/xTRIR2xBmOBwnn2W.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/xTRIR2xBmOBwnn2W.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/xTRIR2xBmOBwnn2W.large",
            "huge": "https:\/\/www.ifixit.com\/igi\/xTRIR2xBmOBwnn2W.huge",
            "original": "https:\/\/www.ifixit.com\/igi\/xTRIR2xBmOBwnn2W"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 12219,
        "title": "1965-1969 Chevrolet Corvair",
        "display_title": "1965-1969 Chevrolet Corvair",
        "namespace": "CATEGORY",
        "summary": "The second generation of Corvair with an improved suspension and new body style was released in 1965. It's air-cooled, rear engine design is similar to that of a Volkswagen, or Porsche.",
        "url": "https:\/\/www.ifixit.com\/Device\/1965-1969_Chevrolet_Corvair",
        "text": "The second generation of Corvair with an improved suspension and new body style was released in 1965. It's air-cooled, rear engine design is similar to that of a Volkswagen, or Porsche.",
        "image": {
            "id": 239690,
            "guid": "5Y6JKnigchcrY1hT",
            "mini": "https:\/\/www.ifixit.com\/igi\/5Y6JKnigchcrY1hT.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/5Y6JKnigchcrY1hT.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/5Y6JKnigchcrY1hT.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/5Y6JKnigchcrY1hT.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/5Y6JKnigchcrY1hT"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 20282,
        "title": "1971-1996 Chevrolet Van",
        "display_title": "1971-1996 Chevrolet Van",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the 3rd generation of Chevy G-Series vans. Similar vans were produced under the GMC brand. Both used suspension and steering parts from GM's C-series pickup trucks.",
        "url": "https:\/\/www.ifixit.com\/Device\/1971-1996_Chevrolet_Van",
        "text": "Repair guides and support for the 3rd generation of Chevy G-Series vans. Similar vans were produced under the GMC brand. Both used suspension and steering parts from GM's C-series pickup trucks.",
        "image": {
            "id": 333693,
            "guid": "r4r3GEmWLWcMrBWo",
            "mini": "https:\/\/www.ifixit.com\/igi\/r4r3GEmWLWcMrBWo.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/r4r3GEmWLWcMrBWo.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/r4r3GEmWLWcMrBWo.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/r4r3GEmWLWcMrBWo.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/r4r3GEmWLWcMrBWo.large",
            "original": "https:\/\/www.ifixit.com\/igi\/r4r3GEmWLWcMrBWo"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 18007,
        "title": "1971\u20131978 Cadillac Eldorado",
        "display_title": "1971\u20131978 Cadillac Eldorado",
        "namespace": "CATEGORY",
        "summary": "The eighth generation of the two-door personal luxury car available as a coupe and a convertible.",
        "url": "https:\/\/www.ifixit.com\/Device\/1971%E2%80%931978_Cadillac_Eldorado",
        "text": "The eighth generation of the two-door personal luxury car available as a coupe and a convertible.",
        "image": {
            "id": 311606,
            "guid": "uDdXQbC5gNPAgHak",
            "mini": "https:\/\/www.ifixit.com\/igi\/uDdXQbC5gNPAgHak.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/uDdXQbC5gNPAgHak.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/uDdXQbC5gNPAgHak.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/uDdXQbC5gNPAgHak.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/uDdXQbC5gNPAgHak.large",
            "huge": "https:\/\/www.ifixit.com\/igi\/uDdXQbC5gNPAgHak.huge",
            "original": "https:\/\/www.ifixit.com\/igi\/uDdXQbC5gNPAgHak"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 19363,
        "title": "1973-1979 Ford F-Series",
        "display_title": "1973-1979 Ford F-Series",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the sixth generation of Ford F-Series trucks. Models include the F100, F150, F250, F350, and others.",
        "url": "https:\/\/www.ifixit.com\/Device\/1973-1979_Ford_F-Series",
        "text": "Repair guides and support for the sixth generation of Ford F-Series trucks. Models include the F100, F150, F250, F350, and others.",
        "image": {
            "id": 320781,
            "guid": "OTbEABd2CLZvMRxJ",
            "mini": "https:\/\/www.ifixit.com\/igi\/OTbEABd2CLZvMRxJ.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/OTbEABd2CLZvMRxJ.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/OTbEABd2CLZvMRxJ.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/OTbEABd2CLZvMRxJ.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/OTbEABd2CLZvMRxJ.large",
            "original": "https:\/\/www.ifixit.com\/igi\/OTbEABd2CLZvMRxJ"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 19364,
        "title": "1973-1987 Chevrolet Pickup",
        "display_title": "1973-1987 Chevrolet Pickup",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the third generation of C\/K pickup trucks.",
        "url": "https:\/\/www.ifixit.com\/Device\/1973-1987_Chevrolet_Pickup",
        "text": "Repair guides and support for the third generation of C\/K pickup trucks.",
        "image": {
            "id": 320784,
            "guid": "tYWPcrtRTWoLxiFB",
            "mini": "https:\/\/www.ifixit.com\/igi\/tYWPcrtRTWoLxiFB.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/tYWPcrtRTWoLxiFB.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/tYWPcrtRTWoLxiFB.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/tYWPcrtRTWoLxiFB.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/tYWPcrtRTWoLxiFB.large",
            "original": "https:\/\/www.ifixit.com\/igi\/tYWPcrtRTWoLxiFB"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 19365,
        "title": "1975-1991 Ford E-Series",
        "display_title": "1975-1991 Ford E-Series",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for Ford's third-generation E-Series full-size van, also known as the Econoline or Ford Club Wagon.",
        "url": "https:\/\/www.ifixit.com\/Device\/1975-1991_Ford_E-Series",
        "text": "Repair guides and support for Ford's third-generation E-Series full-size van, also known as the Econoline or Ford Club Wagon.",
        "image": {
            "id": 320786,
            "guid": "Ku2NVmgk4RoxCheS",
            "mini": "https:\/\/www.ifixit.com\/igi\/Ku2NVmgk4RoxCheS.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/Ku2NVmgk4RoxCheS.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/Ku2NVmgk4RoxCheS.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/Ku2NVmgk4RoxCheS.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/Ku2NVmgk4RoxCheS.large",
            "original": "https:\/\/www.ifixit.com\/igi\/Ku2NVmgk4RoxCheS"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 1314,
        "title": "1977 Columbia Commuter",
        "display_title": "1977 Columbia Commuter",
        "namespace": "CATEGORY",
        "summary": "1977 Columbia Commuter moped.",
        "url": "https:\/\/www.ifixit.com\/Device\/1977_Columbia_Commuter",
        "text": "1977 Columbia Commuter moped.",
        "image": {
            "id": 113164,
            "guid": "mE5B1AewKZJNIJFL",
            "mini": "https:\/\/www.ifixit.com\/igi\/mE5B1AewKZJNIJFL.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/mE5B1AewKZJNIJFL.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/mE5B1AewKZJNIJFL.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/mE5B1AewKZJNIJFL.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/mE5B1AewKZJNIJFL"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 20118,
        "title": "1981-1989 Lincoln Town Car",
        "display_title": "1981-1989 Lincoln Town Car",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the first generation Town Car, a full-size luxury sedan manufactured by Lincoln.",
        "url": "https:\/\/www.ifixit.com\/Device\/1981-1989_Lincoln_Town_Car",
        "text": "Repair guides and support for the first generation Town Car, a full-size luxury sedan manufactured by Lincoln.",
        "image": {
            "id": 331738,
            "guid": "m1nTijU62XxsUTTG",
            "mini": "https:\/\/www.ifixit.com\/igi\/m1nTijU62XxsUTTG.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/m1nTijU62XxsUTTG.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/m1nTijU62XxsUTTG.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/m1nTijU62XxsUTTG.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/m1nTijU62XxsUTTG.large",
            "original": "https:\/\/www.ifixit.com\/igi\/m1nTijU62XxsUTTG"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 20199,
        "title": "1982-1996 Buick Century",
        "display_title": "1982-1996 Buick Century",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the fifth-generation Century, a series of front-wheel drive coupes and sedans manufactured by Buick.",
        "url": "https:\/\/www.ifixit.com\/Device\/1982-1996_Buick_Century",
        "text": "Repair guides and support for the fifth-generation Century, a series of front-wheel drive coupes and sedans manufactured by Buick.",
        "image": {
            "id": 333685,
            "guid": "hWGq3QuQAdApRjcP",
            "mini": "https:\/\/www.ifixit.com\/igi\/hWGq3QuQAdApRjcP.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/hWGq3QuQAdApRjcP.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/hWGq3QuQAdApRjcP.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/hWGq3QuQAdApRjcP.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/hWGq3QuQAdApRjcP.large",
            "original": "https:\/\/www.ifixit.com\/igi\/hWGq3QuQAdApRjcP"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 20112,
        "title": "1983-1994 Chevrolet Blazer",
        "display_title": "1983-1994 Chevrolet Blazer",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the first generation Chevy S-10 (4WD model T-10) Blazer, a mid-size SUV based on the S-10 pickup truck. Closely related to the GMC Jimmy.",
        "url": "https:\/\/www.ifixit.com\/Device\/1983-1994_Chevrolet_Blazer",
        "text": "Repair guides and support for the first generation Chevy S-10 (4WD model T-10) Blazer, a mid-size SUV based on the S-10 pickup truck. Closely related to the GMC Jimmy.",
        "image": {
            "id": 331656,
            "guid": "tXvYjGKMvnVnMCAC",
            "mini": "https:\/\/www.ifixit.com\/igi\/tXvYjGKMvnVnMCAC.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/tXvYjGKMvnVnMCAC.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/tXvYjGKMvnVnMCAC.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/tXvYjGKMvnVnMCAC.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/tXvYjGKMvnVnMCAC.large",
            "huge": "https:\/\/www.ifixit.com\/igi\/tXvYjGKMvnVnMCAC.huge",
            "original": "https:\/\/www.ifixit.com\/igi\/tXvYjGKMvnVnMCAC"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 10289,
        "title": "1984-1988 Toyota Pickup",
        "display_title": "1984-1988 Toyota Pickup",
        "namespace": "CATEGORY",
        "summary": "Fourth generation of the Toyota Pickup.",
        "url": "https:\/\/www.ifixit.com\/Device\/1984-1988_Toyota_Pickup",
        "text": "Fourth generation of the Toyota Pickup.",
        "image": {
            "id": 126956,
            "guid": "gVqhLjbRLji1PuNQ",
            "mini": "https:\/\/www.ifixit.com\/igi\/gVqhLjbRLji1PuNQ.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/gVqhLjbRLji1PuNQ.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/gVqhLjbRLji1PuNQ.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/gVqhLjbRLji1PuNQ.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/gVqhLjbRLji1PuNQ.large",
            "huge": "https:\/\/www.ifixit.com\/igi\/gVqhLjbRLji1PuNQ.huge",
            "original": "https:\/\/www.ifixit.com\/igi\/gVqhLjbRLji1PuNQ"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 10280,
        "title": "1984-1989 Toyota Pickup",
        "display_title": "1984-1989 Toyota Pickup",
        "namespace": "CATEGORY",
        "summary": "",
        "url": "https:\/\/www.ifixit.com\/Device\/1984-1989_Toyota_Pickup",
        "text": " ",
        "image": null
    },
    {
        "dataType": "wiki",
        "wikiid": 14730,
        "title": "1984-1991 BMW 3 Series",
        "display_title": "1984-1991 BMW 3 Series",
        "namespace": "CATEGORY",
        "summary": "Second generation (E30) BMW 3 Series and the final 3 Series to sport the boxy '80s styling similar to the E32 7 Series and E34 5 Series.",
        "url": "https:\/\/www.ifixit.com\/Device\/1984-1991_BMW_3_Series",
        "text": "Second generation (E30) BMW 3 Series and the final 3 Series to sport the boxy '80s styling similar to the E32 7 Series and E34 5 Series.",
        "image": {
            "id": 238950,
            "guid": "PfMGC2wJ44CbB2Fh",
            "mini": "https:\/\/www.ifixit.com\/igi\/PfMGC2wJ44CbB2Fh.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/PfMGC2wJ44CbB2Fh.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/PfMGC2wJ44CbB2Fh.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/PfMGC2wJ44CbB2Fh.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/PfMGC2wJ44CbB2Fh"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 1573,
        "title": "1985-1988 Volvo 740",
        "display_title": "1985-1988 Volvo 740",
        "namespace": "CATEGORY",
        "summary": "Introduced in 1985 to bring style, performance, and luxury to a mid-sized vehicle. This model is legendary for reliability and longevity, with many still on the road decades after production ended.",
        "url": "https:\/\/www.ifixit.com\/Device\/1985-1988_Volvo_740",
        "text": "Introduced in 1985 to bring style, performance, and luxury to a mid-sized vehicle. This model is legendary for reliability and longevity, with many still on the road decades after production ended.",
        "image": {
            "id": 240309,
            "guid": "TFWmgwXsvjblsYnD",
            "mini": "https:\/\/www.ifixit.com\/igi\/TFWmgwXsvjblsYnD.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/TFWmgwXsvjblsYnD.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/TFWmgwXsvjblsYnD.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/TFWmgwXsvjblsYnD.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/TFWmgwXsvjblsYnD.large",
            "huge": "https:\/\/www.ifixit.com\/igi\/TFWmgwXsvjblsYnD.huge",
            "original": "https:\/\/www.ifixit.com\/igi\/TFWmgwXsvjblsYnD"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 20116,
        "title": "1985-1989 BMW 635CSi",
        "display_title": "1985-1989 BMW 635CSi",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the E24 BMW 635CSi, a sports coupe powered by the 3.4 L M30 straight-6 SOHC engine.",
        "url": "https:\/\/www.ifixit.com\/Device\/1985-1989_BMW_635CSi",
        "text": "Repair guides and support for the E24 BMW 635CSi, a sports coupe powered by the 3.4 L M30 straight-6 SOHC engine.",
        "image": {
            "id": 331702,
            "guid": "a15uBn5RpEPdZ5Qd",
            "mini": "https:\/\/www.ifixit.com\/igi\/a15uBn5RpEPdZ5Qd.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/a15uBn5RpEPdZ5Qd.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/a15uBn5RpEPdZ5Qd.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/a15uBn5RpEPdZ5Qd.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/a15uBn5RpEPdZ5Qd.large",
            "huge": "https:\/\/www.ifixit.com\/igi\/a15uBn5RpEPdZ5Qd.huge",
            "original": "https:\/\/www.ifixit.com\/igi\/a15uBn5RpEPdZ5Qd"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 10875,
        "title": "1986-1993 Volvo 240",
        "display_title": "1986-1993 Volvo 240",
        "namespace": "CATEGORY",
        "summary": "Final generation of the North American Volvo 200 series.",
        "url": "https:\/\/www.ifixit.com\/Device\/1986-1993_Volvo_240",
        "text": "Final generation of the North American Volvo 200 series.",
        "image": {
            "id": 152933,
            "guid": "FC3VThPWjBGlXQr1",
            "mini": "https:\/\/www.ifixit.com\/igi\/FC3VThPWjBGlXQr1.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/FC3VThPWjBGlXQr1.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/FC3VThPWjBGlXQr1.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/FC3VThPWjBGlXQr1.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/FC3VThPWjBGlXQr1"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 18009,
        "title": "1987-1991 Ford Bronco",
        "display_title": "1987-1991 Ford Bronco",
        "namespace": "CATEGORY",
        "summary": "The fourth generation of the sport utility vehicle known as a full-size Bronco, the successor to the early Bronco.",
        "url": "https:\/\/www.ifixit.com\/Device\/1987-1991_Ford_Bronco",
        "text": "The fourth generation of the sport utility vehicle known as a full-size Bronco, the successor to the early Bronco.",
        "image": {
            "id": 311619,
            "guid": "PRorqIGLqbQ6vuZy",
            "mini": "https:\/\/www.ifixit.com\/igi\/PRorqIGLqbQ6vuZy.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/PRorqIGLqbQ6vuZy.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/PRorqIGLqbQ6vuZy.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/PRorqIGLqbQ6vuZy.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/PRorqIGLqbQ6vuZy.large",
            "original": "https:\/\/www.ifixit.com\/igi\/PRorqIGLqbQ6vuZy"
        }
    },
    {
        "dataType": "wiki",
        "wikiid": 19417,
        "title": "1987-1991 Ford F-Series",
        "display_title": "1987-1991 Ford F-Series",
        "namespace": "CATEGORY",
        "summary": "Repair guides and support for the eighth generation of Ford F-Series trucks: the F-150, F-250, F-350, and F-Super Duty.",
        "url": "https:\/\/www.ifixit.com\/Device\/1987-1991_Ford_F-Series",
        "text": "Repair guides and support for the eighth generation of Ford F-Series trucks: the F-150, F-250, F-350, and F-Super Duty.",
        "image": {
            "id": 321398,
            "guid": "jxei4ppBM1hfVA4l",
            "mini": "https:\/\/www.ifixit.com\/igi\/jxei4ppBM1hfVA4l.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/jxei4ppBM1hfVA4l.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/jxei4ppBM1hfVA4l.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/jxei4ppBM1hfVA4l.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/jxei4ppBM1hfVA4l.large",
            "original": "https:\/\/www.ifixit.com\/igi\/jxei4ppBM1hfVA4l"
        }
    }
]
```
```

### GET /wikis/{namespace}?display=titles

Returns a flat list of wiki titles.

#### Query Parameters

offset — Optional — *integer*
:   The number of wikis to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of wikis to include in the response. Range: [1, 10000]. Defaults to 20.

langid — Optional — *string*
:   Return the list in the langid specified, if available, defaulting to the source langid.

#### Response

```
Status: 200 OK
```

```
```
[
    "Macintosh Powerbook 5300cs",
    "Macintosh Quadra 610",
    "Mad Catz Street Fighter IV FightPad",
    "Magellan GPS",
    "Magellan RoadMate 1200",
    "Magic Mouse",
    "Magic Trackpad",
    "Maglite Solitaire",
    "Magnavox DVD Player",
    "Magnavox MWD200F",
    "Magnavox Odyssey 100",
    "Mail Converter Software",
    "Marshall MS-2",
    "Marshall MS-2 Micro Amp",
    "MasterLock 1500EDBX",
    "Matrox TripleHead2Go Display Adapter",
    "Maxtor OneTouch 4 Mini",
    "Maxtor Shared Storage II",
    "Mayan Hammock",
    "Mazda"
]
```
```

### GET /wikis/{namespace}/{title}

Returns detailed information about the wiki with the given namespace and title.

#### Query Parameters

unpatrolled — Optional — *boolean*
:   If set, the wiki will include unpatrolled edits if any exist. Edits must be performed using this version of the guide. Defaults to false.

type — Optional — *string*
:   Possible values: JSON or XML. The XML format differs somewhat from the JSON representation. Both encapsulate the same data, but JSON is optimized for web use while XML is similar to [oManual format](http://oManual.com). Defaults to JSON. XML is only available on the CATEGORY namespace.

langid — Optional — *string*
:   Return the wiki in the langid specified, if available, defaulting to the source langid.

#### Response

```
Status: 200 OK
```

```
```
{
    "wikiid": 1198,
    "langid": "en",
    "namespace": "CATEGORY",
    "title": "iPhone 4",
    "revisionid": 608173,
    "contents_raw": "== Background and Identification ==\n\nThe iPhone 4 is the fourth iteration of Apple's cellphone line. Announced on June 7th, it is differentiated from earlier generations by having a squarish physical appearance, glass for both front and back panels, and a steel frame that doubles as reception antennas.\n\nDifficulty with repairing the iPhone 4 depends on which part of the phone fails. The front panel glass is fused to the LCD and digitizer, which means that the glass can no longer be repaired or replaced individually. Users who accidentally shatter the iPhone 4's front panel will have to replace all three (as a single unit) in order to successfully repair their iPhone 4. The back panel, however, is replaceable by unscrewing two screws and sliding up the panel.\n\nReplacing the battery, on the other hand, is easily accomplished -- even though Apple ascertains that no parts within the iPhone 4 are user-serviceable. To replace the battery, the user can follow iFixit's [guide|3141|battery replacement guide] to remove the back panel and disconnect the battery.\n\n[document|777|iPhone_4_Schematics.pdf]\n\n== Specifications ==\n\n'''Announce date''': June 07, 2010\n\n'''Model:''' A1332\n\n'''Developer''': [http:\/\/www.apple.com\/|http:\/\/www.apple.com]\n\n'''Operating System''': [http:\/\/en.wikipedia.org\/wiki\/IPhone_OS_version_history#current|iOS 4.0 through iOS 7.1.2]\n\n'''Display''' (''Retina Display''):\n\n* 3.5 in (89 mm)\n* 3:2 aspect ratio\n* 960 x 640 px at 326 ppi \n* 800:1 contrast ratio\n* Scratch-Resistant, glossy, glass-covered IPS LCD screen\n* Oleophobic coating\n\n'''Camera''': Contains both front and rear facing cameras.\n\n* Front Camera\n** .3 MP\n** SD Video (480p) at 30fps\n* Rear Camera\n** 5MP\n** HD Video (720p) at 30fps\n** LED Flash\n\n'''Processor''': Apple A4 system-on-a-chip\n\n'''RAM''': 512 MB eDRAM\n\n'''Storage''': 8, 16, or 32 GB Flash Memory\n\n'''Wireless Connectivity''':\n\n* Integrated 802.11n (2.4 GHz only) \n* Bluetooth 2.1 + EDR\n* Quad-band UMTS\/HSDPA (850, 900, 1900, 2100 MHz) and GSM\/EDGE (850, 900, 1800, 1900 MHz)\n* 5.76 Mbit\/s HSUPA\n\n'''Battery''': 3.7 V, 1,420 mAh\n\n'''Dimensions''':  4.5 \u00d7 2.31 \u00d7 0.37 in (115.2 \u00d7 58.6 \u00d7 9.3 mm)\n\n'''Weight''': 137 g (4.8 oz)\n\n'''Colors''': Black or White\n\n== Troubleshooting ==\n\n* Diagnose any issues you may be having with your iPhone 4 using our [[iPhone 4 Troubleshooting|iPhone 4 Troubleshooting Guide]].\n* Diagnose and repair screen backlight issues with our [[iDevice Backlight Troubleshooting|iDevice Backlight Troubleshooting Page]].\n\n== Additional Information ==\n\n* Thanks to Nathan Henderson for this great screw mat for the display repair: [document|762|iphone4gsmscrewtemp.pdf]\n* [[Troubleshoot|iFixit: List of Troubleshooting Guides]]\n* [http:\/\/en.wikipedia.org\/wiki\/iPhone|Wikipedia: iPhone]\n* [http:\/\/www.everyipod.com\/iphone-specs\/index-iphone.html|EveryMac: iPhone Specs]\n* [http:\/\/www.apple.com\/iphone\/|Apple: iPhone Products]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-repair-guides\/|iFixit Blog: iPhone 4 Repair Guides]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-wallpapers-gyro-and-internals\/|iFixit Blog: iPhone 4 Wallpapers Gyros and Internals]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-teardown\/|iFixit Blog: iPhone 4 Teardown]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-specs-revealed\/|iFixit Blog: iPhone 4 Specs Revealed]\n* [http:\/\/www.ifixit.com\/blog\/2010\/05\/iphone-4g-processor-revealed\/|iFixit Blog: iPhone 4G Processor Revealed]",
    "contents_json": {
        "type": "doc",
        "content": [
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Background and Identification"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "The iPhone 4 is the fourth iteration of Apple's cellphone line. Announced on June 7th, it is differentiated from earlier generations by having a squarish physical appearance, glass for both front and back panels, and a steel frame that doubles as reception antennas."
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Difficulty with repairing the iPhone 4 depends on which part of the phone fails. The front panel glass is fused to the LCD and digitizer, which means that the glass can no longer be repaired or replaced individually. Users who accidentally shatter the iPhone 4's front panel will have to replace all three (as a single unit) in order to successfully repair their iPhone 4. The back panel, however, is replaceable by unscrewing two screws and sliding up the panel."
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Replacing the battery, on the other hand, is easily accomplished -- even though Apple ascertains that no parts within the iPhone 4 are user-serviceable. To replace the battery, the user can follow iFixit's "
                    },
                    {
                        "type": "text",
                        "text": "[guide|3141|battery replacement guide]"
                    },
                    {
                        "type": "text",
                        "text": " to remove the back panel and disconnect the battery."
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "[document|777|iPhone_4_Schematics.pdf]"
                    }
                ]
            },
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Specifications"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Announce date",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": June 07, 2010"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Model:",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": " A1332"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Developer",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": "
                    },
                    {
                        "type": "text",
                        "marks": [
                            {
                                "type": "link",
                                "attrs": {
                                    "href": "http:\/\/www.apple.com\/",
                                    "target": false
                                }
                            }
                        ],
                        "text": "http:\/\/www.apple.com"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Operating System",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": "
                    },
                    {
                        "type": "text",
                        "marks": [
                            {
                                "type": "link",
                                "attrs": {
                                    "href": "http:\/\/en.wikipedia.org\/wiki\/IPhone_OS_version_history#current",
                                    "target": false
                                }
                            }
                        ],
                        "text": "iOS 4.0 through iOS 7.1.2"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Display",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": " ("
                    },
                    {
                        "type": "text",
                        "text": "Retina Display",
                        "marks": [
                            {
                                "type": "em"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": "):"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "3.5 in (89 mm)"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "3:2 aspect ratio"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "960 x 640 px at 326 ppi "
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "800:1 contrast ratio"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Scratch-Resistant, glossy, glass-covered IPS LCD screen"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Oleophobic coating"
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Camera",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": Contains both front and rear facing cameras."
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Front Camera"
                                    }
                                ]
                            },
                            {
                                "type": "bullet_list",
                                "attrs": [],
                                "content": [
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": ".3 MP"
                                                    }
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "SD Video (480p) at 30fps"
                                                    }
                                                ]
                                            }
                                        ]
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Rear Camera"
                                    }
                                ]
                            },
                            {
                                "type": "bullet_list",
                                "attrs": [],
                                "content": [
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "5MP"
                                                    }
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "HD Video (720p) at 30fps"
                                                    }
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "LED Flash"
                                                    }
                                                ]
                                            }
                                        ]
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Processor",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": Apple A4 system-on-a-chip"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "RAM",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 512 MB eDRAM"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Storage",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 8, 16, or 32 GB Flash Memory"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Wireless Connectivity",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ":"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Integrated 802.11n (2.4 GHz only) "
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Bluetooth 2.1 + EDR"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Quad-band UMTS\/HSDPA (850, 900, 1900, 2100 MHz) and GSM\/EDGE (850, 900, 1800, 1900 MHz)"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "5.76 Mbit\/s HSUPA"
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Battery",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 3.7 V, 1,420 mAh"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Dimensions",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ":  4.5 \u00d7 2.31 \u00d7 0.37 in (115.2 \u00d7 58.6 \u00d7 9.3 mm)"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Weight",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 137 g (4.8 oz)"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Colors",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": Black or White"
                    }
                ]
            },
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Troubleshooting"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Diagnose any issues you may be having with your iPhone 4 using our "
                                    },
                                    {
                                        "type": "text",
                                        "text": "[[iPhone 4 Troubleshooting|iPhone 4 Troubleshooting Guide]]"
                                    },
                                    {
                                        "type": "text",
                                        "text": "."
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Diagnose and repair screen backlight issues with our "
                                    },
                                    {
                                        "type": "text",
                                        "text": "[[iDevice Backlight Troubleshooting|iDevice Backlight Troubleshooting Page]]"
                                    },
                                    {
                                        "type": "text",
                                        "text": "."
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Additional Information"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Thanks to Nathan Henderson for this great screw mat for the display repair: "
                                    },
                                    {
                                        "type": "text",
                                        "text": "[document|762|iphone4gsmscrewtemp.pdf]"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "[[Troubleshoot|iFixit: List of Troubleshooting Guides]]"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/en.wikipedia.org\/wiki\/iPhone",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "Wikipedia: iPhone"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.everyipod.com\/iphone-specs\/index-iphone.html",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "EveryMac: iPhone Specs"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.apple.com\/iphone\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "Apple: iPhone Products"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-repair-guides\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Repair Guides"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-wallpapers-gyro-and-internals\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Wallpapers Gyros and Internals"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-teardown\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Teardown"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-specs-revealed\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Specs Revealed"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/05\/iphone-4g-processor-revealed\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4G Processor Revealed"
                                    }
                                ]
                            }
                        ]
                    }
                ]
            }
        ]
    },
    "contents_rendered": "<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Background_and_Identification\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Background_and_Identification\" class=\"header\">Background and Identification<\/h2><\/div>\n\n<p>The iPhone 4 is the fourth iteration of Apple's cellphone line. Announced on June 7th, it is differentiated from earlier generations by having a squarish physical appearance, glass for both front and back panels, and a steel frame that doubles as reception antennas.<\/p>\n\n<p>Difficulty with repairing the iPhone 4 depends on which part of the phone fails. The front panel glass is fused to the LCD and digitizer, which means that the glass can no longer be repaired or replaced individually. Users who accidentally shatter the iPhone 4's front panel will have to replace all three (as a single unit) in order to successfully repair their iPhone 4. The back panel, however, is replaceable by unscrewing two screws and sliding up the panel.<\/p>\n\n<p>Replacing the battery, on the other hand, is easily accomplished -- even though Apple ascertains that no parts within the iPhone 4 are user-serviceable. To replace the battery, the user can follow iFixit's <a href=\"\/Guide\/iPhone+4+Battery+Replacement\/3141\">battery replacement guide<\/a> to remove the back panel and disconnect the battery.<\/p>\n\n<p><a href=\"\/Document\/TtSBvZeFdrgPZSTM\/iPhone_4_Schematics.pdf\" class=\"docLink\">iPhone_4_Schematics.pdf<\/a><\/p>\n\n<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Specifications\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Specifications\" class=\"header\">Specifications<\/h2><\/div>\n\n<p><strong>Announce date<\/strong>: June 07, 2010<\/p>\n\n<p><strong>Model:<\/strong> A1332<\/p>\n\n<p><strong>Developer<\/strong>: <a href=\"http:\/\/www.apple.com\/\" rel=\"nofollow noopener noreferrer\">http:\/\/www.apple.com<\/a><\/p>\n\n<p><strong>Operating System<\/strong>: <a href=\"http:\/\/en.wikipedia.org\/wiki\/IPhone_OS_version_history#current\">iOS 4.0 through iOS 7.1.2<\/a><\/p>\n\n<p><strong>Display<\/strong> (<em>Retina Display<\/em>):<\/p>\n\n<ul><li>3.5 in (89 mm)<\/li><li>3:2 aspect ratio<\/li><li>960 x 640 px at 326 ppi <\/li><li>800:1 contrast ratio<\/li><li>Scratch-Resistant, glossy, glass-covered IPS LCD screen<\/li><li>Oleophobic coating<\/li><\/ul>\n\n<p><strong>Camera<\/strong>: Contains both front and rear facing cameras.<\/p>\n\n<ul><li>Front Camera<ul><li>.3 MP<\/li><li>SD Video (480p) at 30fps<\/li><\/ul><\/li><li>Rear Camera<ul><li>5MP<\/li><li>HD Video (720p) at 30fps<\/li><li>LED Flash<\/li><\/ul><\/li><\/ul>\n\n<p><strong>Processor<\/strong>: Apple A4 system-on-a-chip<\/p>\n\n<p><strong>RAM<\/strong>: 512 MB eDRAM<\/p>\n\n<p><strong>Storage<\/strong>: 8, 16, or 32 GB Flash Memory<\/p>\n\n<p><strong>Wireless Connectivity<\/strong>:<\/p>\n\n<ul><li>Integrated 802.11n (2.4 GHz only) <\/li><li>Bluetooth 2.1 + EDR<\/li><li>Quad-band UMTS\/HSDPA (850, 900, 1900, 2100 MHz) and GSM\/EDGE (850, 900, 1800, 1900 MHz)<\/li><li>5.76 Mbit\/s HSUPA<\/li><\/ul>\n\n<p><strong>Battery<\/strong>: 3.7 V, 1,420 mAh<\/p>\n\n<p><strong>Dimensions<\/strong>:  4.5 \u00d7 2.31 \u00d7 0.37 in (115.2 \u00d7 58.6 \u00d7 9.3 mm)<\/p>\n\n<p><strong>Weight<\/strong>: 137 g (4.8 oz)<\/p>\n\n<p><strong>Colors<\/strong>: Black or White<\/p>\n\n<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Troubleshooting\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Troubleshooting\" class=\"header\">Troubleshooting<\/h2><\/div>\n\n<ul><li>Diagnose any issues you may be having with your iPhone 4 using our <a href=\"\/Wiki\/iPhone_4_Troubleshooting\">iPhone 4 Troubleshooting Guide<\/a>.<\/li><li>Diagnose and repair screen backlight issues with our <a href=\"\/Wiki\/iDevice_Backlight_Troubleshooting\">iDevice Backlight Troubleshooting Page<\/a>.<\/li><\/ul>\n\n<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Additional_Information\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Additional_Information\" class=\"header\">Additional Information<\/h2><\/div>\n\n<ul><li>Thanks to Nathan Henderson for this great screw mat for the display repair: <a href=\"\/Document\/GoGoGOWORRLn3s2d\/iphone4gsmscrewtemp.pdf\" class=\"docLink\">iphone4gsmscrewtemp.pdf<\/a><\/li><li><a href=\"\/Wiki\/Troubleshoot\">iFixit: List of Troubleshooting Guides<\/a><\/li><li><a href=\"http:\/\/en.wikipedia.org\/wiki\/iPhone\">Wikipedia: iPhone<\/a><\/li><li><a href=\"http:\/\/www.everyipod.com\/iphone-specs\/index-iphone.html\" rel=\"nofollow noopener noreferrer\">EveryMac: iPhone Specs<\/a><\/li><li><a href=\"http:\/\/www.apple.com\/iphone\/\" rel=\"nofollow noopener noreferrer\">Apple: iPhone Products<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-repair-guides\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Repair Guides<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-wallpapers-gyro-and-internals\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Wallpapers Gyros and Internals<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-teardown\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Teardown<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-specs-revealed\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Specs Revealed<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/05\/iphone-4g-processor-revealed\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4G Processor Revealed<\/a><\/li><\/ul>",
    "can_edit": true,
    "flags": [],
    "image": {
        "id": 242904,
        "guid": "qV2UinVhSchxgPGo",
        "mini": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.thumbnail",
        "140x105": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.140x105",
        "200x150": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.200x150",
        "standard": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.standard",
        "440x330": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.440x330",
        "medium": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.medium",
        "large": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.large",
        "huge": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.huge",
        "original": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.full"
    },
    "documents": [
        {
            "documentid": 762,
            "guid": "GoGoGOWORRLn3s2d",
            "date": 1330832772,
            "size": 842275,
            "pages": 1,
            "filename": "iphone4gsmscrewtemp.pdf",
            "title": "iphone4gsmscrewtemp.pdf",
            "document_extension": "pdf",
            "image": {
                "id": 153658,
                "guid": "wVGpFWNjqJtkAGVE",
                "mini": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.large",
                "original": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.full"
            },
            "url": "\/Document\/GoGoGOWORRLn3s2d\/iphone4gsmscrewtemp.pdf",
            "download_url": "https:\/\/www.ifixit.com\/doc\/GoGoGOWORRLn3s2d.pdf",
            "display": null
        },
        {
            "documentid": 777,
            "guid": "TtSBvZeFdrgPZSTM",
            "date": 1337045119,
            "size": 364962,
            "pages": 30,
            "filename": "iPhone_4_Schematics.pdf",
            "title": "iPhone_4_Schematics.pdf",
            "document_extension": "pdf",
            "image": {
                "id": 165916,
                "guid": "iQGvUxaQAyZDPiUm",
                "mini": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.full"
            },
            "url": "\/Document\/TtSBvZeFdrgPZSTM\/iPhone_4_Schematics.pdf",
            "download_url": "https:\/\/www.ifixit.com\/doc\/TtSBvZeFdrgPZSTM.pdf",
            "display": null
        }
    ],
    "display_title": "iPhone 4 Repair",
    "ancestors": [
        {
            "dataType": "wiki",
            "wikiid": 63,
            "title": "iPhone",
            "display_title": "Apple iPhone",
            "namespace": "CATEGORY",
            "summary": "Everything you need to repair your iPhone yourself! iFixit has free repair guides and disassembly information for every single iPhone, as well as the best replacement parts and tools in the galaxy.",
            "url": "https:\/\/www.ifixit.com\/Device\/iPhone",
            "text": "Everything you need to repair your iPhone yourself! iFixit has free repair guides and disassembly information for every single iPhone, as well as the best replacement parts and tools in the galaxy.",
            "image": {
                "id": 1252960,
                "guid": "QYJaAjRxokZfsvJt",
                "mini": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.large",
                "original": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.full"
            },
            "modified_date": 1582668354
        },
        {
            "dataType": "wiki",
            "wikiid": 437,
            "title": "Phone",
            "display_title": "Phone",
            "namespace": "CATEGORY",
            "summary": "Repair guides and disassembly information for phones from all manufacturers and service providers, including Apple iPhone and Samsung Galaxy. Get everything you need to repair your phone yourself.",
            "url": "https:\/\/www.ifixit.com\/Device\/Phone",
            "text": "Repair guides and disassembly information for phones from all manufacturers and service providers, including Apple iPhone and Samsung Galaxy. Get everything you need to repair your phone yourself.",
            "image": {
                "id": 720143,
                "guid": "LdMHrhelTIJSwNDx",
                "mini": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/LdMHrhelTIJSwNDx.full"
            },
            "modified_date": 1575017607
        }
    ],
    "description": "Fourth generation iPhone. Repair is straightforward, but the front glass and LCD must be replaced as a unit. GSM \/ 8, 16, or 32 GB capacity \/ Model A1332 \/ Black and White.",
    "category_lists": [],
    "children": [],
    "featured_guides": [
        {
            "dataType": "guide",
            "guideid": 11755,
            "locale": "en",
            "revisionid": 1266268,
            "modified_date": 1565814448,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+(GSM-AT&T)+Screen+Replacement\/11755",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Screen",
            "title": "iPhone 4 (GSM\/AT&T) Screen Replacement",
            "summary": "Replace the screen your GSM\/AT&T iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 3600,
            "public": true,
            "userid": 104104,
            "username": "Andrew Optimus Goldheart",
            "flags": [
                "GUIDE_STARRED"
            ],
            "image": {
                "id": 208165,
                "guid": "aNBl6IvZDvcCPqG1",
                "mini": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3141,
            "locale": "en",
            "revisionid": 1178712,
            "modified_date": 1570691052,
            "prereq_modified_date": 1565989973,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Battery+Replacement\/3141",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Battery",
            "title": "iPhone 4 Battery Replacement",
            "summary": "Your iPhone 4 won't hold a charge? Replace the battery on your iPhone 4.",
            "difficulty": "Moderate",
            "time_required_max": 1800,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [
                "GUIDE_STARRED"
            ],
            "image": {
                "id": 81678,
                "guid": "2duZfGtv2FSF1BtJ",
                "mini": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3140,
            "locale": "en",
            "revisionid": 716780,
            "modified_date": 1565989973,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Rear+Panel+Replacement\/3140",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Rear Panel",
            "title": "iPhone 4 Rear Panel Replacement",
            "summary": "Replace a rear panel on your iPhone 4.",
            "difficulty": "Easy",
            "time_required_max": 300,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [
                "GUIDE_STARRED"
            ],
            "image": {
                "id": 81665,
                "guid": "BJdD5veOHITij2Jx",
                "mini": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.full"
            }
        }
    ],
    "guides": [
        {
            "dataType": "guide",
            "guideid": 30149,
            "locale": "en",
            "revisionid": 1040513,
            "modified_date": 1530182317,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/(Archived)+Battery+Bulge+Inspection\/30149",
            "type": "technique",
            "category": "iPhone 4",
            "subject": "",
            "title": "(Archived) Battery Bulge Inspection",
            "summary": "Concerned your iPhone 4 has a bulged battery? Here's how to check.",
            "difficulty": "Easy",
            "time_required_max": 0,
            "public": true,
            "userid": 76599,
            "username": "Nick",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 400333,
                "guid": "xJpjNTJXpLArqEUJ",
                "mini": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/xJpjNTJXpLArqEUJ.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 17111,
            "locale": "en",
            "revisionid": 1110931,
            "modified_date": 1500423032,
            "prereq_modified_date": 1556856043,
            "url": "https:\/\/www.ifixit.com\/Guide\/How+to+fix+an+iPhone+4+home+button\/17111",
            "type": "technique",
            "category": "iPhone 4",
            "subject": "",
            "title": "How to fix an iPhone 4 home button",
            "summary": "While looking for repairs for the home button, I stumbled upon stupid ideas of spraying WD40 or white spirit on the button without disassembling the device.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 681639,
            "username": "Tarmo Palm",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 276961,
                "guid": "PnTfYP4BawrolrqD",
                "mini": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/PnTfYP4BawrolrqD.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 44489,
            "locale": "en",
            "revisionid": 1220807,
            "modified_date": 1516262009,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/How+to+Force+Restart+an+iPhone+4\/44489",
            "type": "technique",
            "category": "iPhone 4",
            "subject": "",
            "title": "How to Force Restart an iPhone 4",
            "summary": "Force restart an iPhone 4 that is frozen and not responding.",
            "difficulty": "Very easy",
            "time_required_max": 30,
            "public": true,
            "userid": 1101176,
            "username": "Evan Noronha",
            "flags": [],
            "image": {
                "id": 597218,
                "guid": "ExuVIOWNQBUpYlqb",
                "mini": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/ExuVIOWNQBUpYlqb.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 126290,
            "locale": "en",
            "revisionid": 1440334,
            "modified_date": 1569513395,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Disassembly\/126290",
            "type": "disassembly",
            "category": "iPhone 4",
            "subject": "",
            "title": "iPhone 4 Disassembly",
            "summary": "replace battery",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 2941772,
            "username": "Ruth Bishop",
            "flags": [
                "GUIDE_IN_PROGRESS",
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": null
        },
        {
            "dataType": "guide",
            "guideid": 3156,
            "locale": "en",
            "revisionid": 191997,
            "modified_date": 1367438114,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Teardown\/iPhone+4+Gyroscope+Teardown\/3156",
            "type": "teardown",
            "category": "iPhone 4",
            "subject": "",
            "title": "iPhone 4 Gyroscope Teardown",
            "summary": "The iPhone 4's 3-axis MEMS gyroscope.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 19,
            "username": "Andrew Bookholt",
            "flags": [],
            "image": {
                "id": 57483,
                "guid": "5jLMGpxXnvX3CEXn",
                "mini": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.large",
                "original": "https:\/\/www.ifixit.com\/igi\/5jLMGpxXnvX3CEXn.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3473,
            "locale": "en",
            "revisionid": 175187,
            "modified_date": 1358382126,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Teardown\/iPhone+4+Microphone+Teardown\/3473",
            "type": "teardown",
            "category": "iPhone 4",
            "subject": "",
            "title": "iPhone 4 Microphone Teardown",
            "summary": "We explore the innards of the iPhone 4's microphone.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 17,
            "username": "Miroslav Djuric",
            "flags": [],
            "image": {
                "id": 62976,
                "guid": "WGbMBnDJlWerTSNY",
                "mini": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.large",
                "original": "https:\/\/www.ifixit.com\/igi\/WGbMBnDJlWerTSNY.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 73133,
            "locale": "en",
            "revisionid": 1288335,
            "modified_date": 1558029087,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Teardown\/iPhone+4+Teardown\/73133",
            "type": "teardown",
            "category": "iPhone 4",
            "subject": "",
            "title": "iPhone 4 Teardown",
            "summary": "iPhone 4 teardown to logic board.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 1784898,
            "username": "Taran Gill",
            "flags": [
                "GUIDE_ARCHIVED",
                "GUIDE_IN_PROGRESS",
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 947182,
                "guid": "66hKyqLLlWJps3nD",
                "mini": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/66hKyqLLlWJps3nD.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3130,
            "locale": "en",
            "revisionid": 1053910,
            "modified_date": 1489620185,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Teardown\/iPhone+4+Teardown\/3130",
            "type": "teardown",
            "category": "iPhone 4",
            "subject": "",
            "title": "iPhone 4 Teardown",
            "summary": "iPhone 4 Teardown.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 272453,
                "guid": "2JwqKBrKPSFxseNf",
                "mini": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/2JwqKBrKPSFxseNf.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 106319,
            "locale": "en",
            "revisionid": 1286077,
            "modified_date": 1530035790,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Trouble+Shooting+Repair\/106319",
            "type": "technique",
            "category": "iPhone 4",
            "subject": "",
            "title": "iPhone 4 Trouble Shooting Repair",
            "summary": "This guide will teach you how to identify and how to fix a simple trouble shooting repair.",
            "difficulty": "Easy",
            "time_required_max": 1200,
            "public": true,
            "userid": 2412432,
            "username": "cody m nixon",
            "flags": [
                "GUIDE_ARCHIVED",
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 1409811,
                "guid": "wc5o1Q2BqybmLbrq",
                "mini": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/wc5o1Q2BqybmLbrq.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 8268,
            "locale": "en",
            "revisionid": 868684,
            "modified_date": 1455914425,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/Repairing+iPhone+4+dust+mesh\/8268",
            "type": "technique",
            "category": "iPhone 4",
            "subject": "",
            "title": "Repairing iPhone 4 dust mesh",
            "summary": "DIY replacement of iPhone dust mesh. \nReplacing a iPhone speaker dust mesh on the front of an iPhone would require disassembling the whole phone. There is an easier and much cheaper workaround for this...",
            "difficulty": "Easy",
            "time_required_max": 900,
            "public": true,
            "userid": 425002,
            "username": "aiwo",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 154708,
                "guid": "g5JD4t2DJVwd3qWU",
                "mini": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.large",
                "original": "https:\/\/www.ifixit.com\/igi\/g5JD4t2DJVwd3qWU.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 10241,
            "locale": "en",
            "revisionid": 1135651,
            "modified_date": 1489620266,
            "prereq_modified_date": 1565983859,
            "url": "https:\/\/www.ifixit.com\/Guide\/Repairing+iPhone+4+LCD+Backlight+Dim+spot+issue\/10241",
            "type": "technique",
            "category": "iPhone 4",
            "subject": "",
            "title": "Repairing iPhone 4 LCD Backlight Dim spot issue",
            "summary": "found a way to fix a liquid damaged iphone screen back light issue",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 497810,
            "username": "Pranav Singh",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 183931,
                "guid": "m2fEkVyBATIKefZZ",
                "mini": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.large",
                "original": "https:\/\/www.ifixit.com\/igi\/m2fEkVyBATIKefZZ.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3141,
            "locale": "en",
            "revisionid": 1178712,
            "modified_date": 1570691052,
            "prereq_modified_date": 1565989973,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Battery+Replacement\/3141",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Battery",
            "title": "iPhone 4 Battery Replacement",
            "summary": "Your iPhone 4 won't hold a charge? Replace the battery on your iPhone 4.",
            "difficulty": "Moderate",
            "time_required_max": 1800,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [
                "GUIDE_STARRED"
            ],
            "image": {
                "id": 81678,
                "guid": "2duZfGtv2FSF1BtJ",
                "mini": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/2duZfGtv2FSF1BtJ.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 24135,
            "locale": "en",
            "revisionid": 1000971,
            "modified_date": 1563488604,
            "prereq_modified_date": 1565989824,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4++Battery+disconnection\/24135",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Battery disconnection",
            "title": "iPhone 4  Battery disconnection",
            "summary": "The replacement of some parts, like the rear camera, does not need the removal of the entire battery. Here is described how to disconnect the battery.",
            "difficulty": "Moderate",
            "time_required_max": 300,
            "public": true,
            "userid": 673819,
            "username": "revher",
            "flags": [
                "GUIDE_ARCHIVED",
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 341680,
                "guid": "boxfRIGgnMt1Nr2n",
                "mini": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/boxfRIGgnMt1Nr2n.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4359,
            "locale": "en",
            "revisionid": 713511,
            "modified_date": 1521745175,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Cellular+Antenna+Replacement\/4359",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Cellular Antenna",
            "title": "iPhone 4 Cellular Antenna Replacement",
            "summary": "Replace your iPhone 4's cellular antenna.",
            "difficulty": "Difficult",
            "time_required_max": 2700,
            "public": true,
            "userid": 19,
            "username": "Andrew Bookholt",
            "flags": [],
            "image": {
                "id": 81840,
                "guid": "LcuqfoHDh5pxKqat",
                "mini": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/LcuqfoHDh5pxKqat.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 6727,
            "locale": "en",
            "revisionid": 689384,
            "modified_date": 1520866252,
            "prereq_modified_date": 1565989824,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Contact+Clip+Replacement\/6727",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Contact Clip",
            "title": "iPhone 4 Contact Clip Replacement",
            "summary": "This is the clip that goes right next to the battery connector. It is sometimes called the pressure contact as well.",
            "difficulty": "Easy",
            "time_required_max": 300,
            "public": true,
            "userid": 105244,
            "username": "Scott Head",
            "flags": [],
            "image": {
                "id": 129681,
                "guid": "ccJYRJJvaQOE1SGc",
                "mini": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/ccJYRJJvaQOE1SGc.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3148,
            "locale": "en",
            "revisionid": 1092666,
            "modified_date": 1549921873,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Display+Assembly+Replacement\/3148",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Display Assembly",
            "title": "iPhone 4 Display Assembly Replacement",
            "summary": "Replace the display assembly in your iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 3600,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [
                "GUIDE_PREREQ_ONLY"
            ],
            "image": {
                "id": 81776,
                "guid": "MNHkWTJXceWeZxE4",
                "mini": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/MNHkWTJXceWeZxE4.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3147,
            "locale": "en",
            "revisionid": 704293,
            "modified_date": 1523257450,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Dock+Connector+Replacement\/3147",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Dock Connector",
            "title": "iPhone 4 Dock Connector Replacement",
            "summary": "Replace a broken dock connector in your iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 3600,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81751,
                "guid": "iABgn5EvVnCTXOTB",
                "mini": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/iABgn5EvVnCTXOTB.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4333,
            "locale": "en",
            "revisionid": 807798,
            "modified_date": 1520761056,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Earpiece+Speaker+Replacement\/4333",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Earpiece Speaker",
            "title": "iPhone 4 Earpiece Speaker Replacement",
            "summary": "Replace a blown-out earpiece speaker in your iPhone 4.",
            "difficulty": "Moderate",
            "time_required_max": 7200,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81609,
                "guid": "qV35fCGFMYeHrhYe",
                "mini": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/qV35fCGFMYeHrhYe.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3146,
            "locale": "en",
            "revisionid": 808161,
            "modified_date": 1520764752,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Front+Facing+Camera+Replacement\/3146",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Front Facing Camera",
            "title": "iPhone 4 Front Facing Camera Replacement",
            "summary": "Front-facing camera replacement.",
            "difficulty": "Difficult",
            "time_required_max": 0,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81755,
                "guid": "aIH6JyP2XsAIcOqC",
                "mini": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/aIH6JyP2XsAIcOqC.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4337,
            "locale": "en",
            "revisionid": 866351,
            "modified_date": 1523430234,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Headphone+Jack+&+Volume+Control+Cable+Replacement\/4337",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Headphone Jack & Volume Control Cable",
            "title": "iPhone 4 Headphone Jack & Volume Control Cable Replacement",
            "summary": "Replace a broken headphone jack on your iPhone 4. A new headphone jack will also give you new electronic portions of the silent switch and volume buttons.",
            "difficulty": "Difficult",
            "time_required_max": 0,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81634,
                "guid": "RBJmAlCy2cc5abhw",
                "mini": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/RBJmAlCy2cc5abhw.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3144,
            "locale": "en",
            "revisionid": 950906,
            "modified_date": 1556856043,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Home+Button+Replacement\/3144",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Home Button",
            "title": "iPhone 4 Home Button Replacement",
            "summary": "Removing the home button and its cover.",
            "difficulty": "Difficult",
            "time_required_max": 7200,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81780,
                "guid": "q6Vr5RGaYemBLj1J",
                "mini": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/q6Vr5RGaYemBLj1J.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3143,
            "locale": "en",
            "revisionid": 1005429,
            "modified_date": 1555343765,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Logic+Board+Replacement\/3143",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Logic Board",
            "title": "iPhone 4 Logic Board Replacement",
            "summary": "Replace a dead logic board in your iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 7200,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81709,
                "guid": "d1q6haylDHiMPXfw",
                "mini": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/d1q6haylDHiMPXfw.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4493,
            "locale": "en",
            "revisionid": 1433358,
            "modified_date": 1567515574,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Pentalobe+Screws+Replacement\/4493",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Pentalobe Screws",
            "title": "iPhone 4 Pentalobe Screws Replacement",
            "summary": "5-point Pentalobe screws replacement.",
            "difficulty": "Easy",
            "time_required_max": 60,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 1828650,
                "guid": "BiJxhaTMaVwf5aUl",
                "mini": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/BiJxhaTMaVwf5aUl.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4332,
            "locale": "en",
            "revisionid": 854894,
            "modified_date": 1523430373,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Power+&+Lock+Button+Replacement\/4332",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Power & Lock Button",
            "title": "iPhone 4 Power & Lock Button Replacement",
            "summary": "Replace the metal power and lock button on your iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 1800,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81735,
                "guid": "HjbUaVU4hUwLfAHj",
                "mini": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/HjbUaVU4hUwLfAHj.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4336,
            "locale": "en",
            "revisionid": 810941,
            "modified_date": 1523430845,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Power+&+Sensor+Cable+Replacement\/4336",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Power & Sensor Cable",
            "title": "iPhone 4 Power & Sensor Cable Replacement",
            "summary": "Replace a broken power and sensor cable on your iPhone 4. This part contains the proximity sensor, ambient light sensor, power cable and second microphone used for noise canceling.",
            "difficulty": "Difficult",
            "time_required_max": 7200,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81654,
                "guid": "Dgv4llDRNdsEaNka",
                "mini": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/Dgv4llDRNdsEaNka.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3142,
            "locale": "en",
            "revisionid": 790716,
            "modified_date": 1520766001,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Rear+Camera+Replacement\/3142",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Rear Camera",
            "title": "iPhone 4 Rear Camera Replacement",
            "summary": "Removing your iPhone 4's 5 MP rear camera.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 19,
            "username": "Andrew Bookholt",
            "flags": [],
            "image": {
                "id": 81788,
                "guid": "2BOiWWDxsATNPXIW",
                "mini": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/2BOiWWDxsATNPXIW.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 28153,
            "locale": "en",
            "revisionid": 1022023,
            "modified_date": 1563927095,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Rear+Panel+Replacement\/28153",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Rear Panel",
            "title": "iPhone 4 Rear Panel Replacement",
            "summary": "I am replacing a cracked rear panel with an aftermarket replacement panel.",
            "difficulty": "Easy",
            "time_required_max": 600,
            "public": true,
            "userid": 938848,
            "username": "Trekboy72",
            "flags": [
                "GUIDE_ARCHIVED",
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 380799,
                "guid": "UjxeX3qbaTKiN3kp",
                "mini": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/UjxeX3qbaTKiN3kp.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3140,
            "locale": "en",
            "revisionid": 716780,
            "modified_date": 1565989973,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Rear+Panel+Replacement\/3140",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Rear Panel",
            "title": "iPhone 4 Rear Panel Replacement",
            "summary": "Replace a rear panel on your iPhone 4.",
            "difficulty": "Easy",
            "time_required_max": 300,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [
                "GUIDE_STARRED"
            ],
            "image": {
                "id": 81665,
                "guid": "BJdD5veOHITij2Jx",
                "mini": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/BJdD5veOHITij2Jx.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 44820,
            "locale": "en",
            "revisionid": 1277874,
            "modified_date": 1559325208,
            "prereq_modified_date": 1563927095,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Rear+panel+glass+Replacement\/44820",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Rear panel glass",
            "title": "iPhone 4 Rear panel glass Replacement",
            "summary": "Kara, my four-year-old granddaughter repairs Grandma's iPhone.\nhttps:\/\/youtu.be\/Vmy1sFDEqN8",
            "difficulty": "Easy",
            "time_required_max": 0,
            "public": true,
            "userid": 925359,
            "username": "joe",
            "flags": [
                "GUIDE_ARCHIVED",
                "GUIDE_USER_CONTRIBUTED"
            ],
            "image": {
                "id": 642621,
                "guid": "MUwSdwjLhLWOMTHy",
                "mini": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.large",
                "original": "https:\/\/www.ifixit.com\/igi\/MUwSdwjLhLWOMTHy.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 11755,
            "locale": "en",
            "revisionid": 1266268,
            "modified_date": 1565814448,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+(GSM-AT&T)+Screen+Replacement\/11755",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Screen",
            "title": "iPhone 4 (GSM\/AT&T) Screen Replacement",
            "summary": "Replace the screen your GSM\/AT&T iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 3600,
            "public": true,
            "userid": 104104,
            "username": "Andrew Optimus Goldheart",
            "flags": [
                "GUIDE_STARRED"
            ],
            "image": {
                "id": 208165,
                "guid": "aNBl6IvZDvcCPqG1",
                "mini": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/aNBl6IvZDvcCPqG1.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4360,
            "locale": "en",
            "revisionid": 776792,
            "modified_date": 1521745109,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Speaker+Enclosure+Replacement\/4360",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Speaker Enclosure",
            "title": "iPhone 4 Speaker Enclosure Replacement",
            "summary": "Replace the speaker enclosure near the bottom of the iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 0,
            "public": true,
            "userid": 19,
            "username": "Andrew Bookholt",
            "flags": [],
            "image": {
                "id": 81646,
                "guid": "1xgKUlYmOLBtoQPb",
                "mini": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/1xgKUlYmOLBtoQPb.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 17819,
            "locale": "en",
            "revisionid": 962523,
            "modified_date": 1563303558,
            "prereq_modified_date": 0,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Speaker+Enclosure+Assembly+Replacement\/17819",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Speaker Enclosure Assembly",
            "title": "iPhone 4 Speaker Enclosure Assembly Replacement",
            "summary": "Prereq with logic board still in.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [
                "GUIDE_PREREQ_ONLY"
            ],
            "image": {
                "id": 281107,
                "guid": "kgaffZniAANmMGAK",
                "mini": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/kgaffZniAANmMGAK.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3149,
            "locale": "en",
            "revisionid": 396651,
            "modified_date": 1541495880,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Speaker+Enclosure+Assembly+Replacement\/3149",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Speaker Enclosure Assembly",
            "title": "iPhone 4 Speaker Enclosure Assembly Replacement",
            "summary": "Removing the speaker enclosure.",
            "difficulty": "Moderate",
            "time_required_max": 0,
            "public": true,
            "userid": 19,
            "username": "Andrew Bookholt",
            "flags": [
                "GUIDE_PREREQ_ONLY"
            ],
            "image": {
                "id": 81740,
                "guid": "IBXouVGlHwqRFiqX",
                "mini": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/IBXouVGlHwqRFiqX.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4334,
            "locale": "en",
            "revisionid": 820325,
            "modified_date": 1523430466,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Vibrate+Ring+Switch+Replacement\/4334",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Vibrate Ring Switch",
            "title": "iPhone 4 Vibrate Ring Switch Replacement",
            "summary": "Replace the metal portion of the vibrate\/ring switch on your iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 0,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81618,
                "guid": "yXo4ERHLQ6xbSlqI",
                "mini": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/yXo4ERHLQ6xbSlqI.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 3145,
            "locale": "en",
            "revisionid": 709776,
            "modified_date": 1559697205,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Vibrator+Replacement\/3145",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Vibrator",
            "title": "iPhone 4 Vibrator Replacement",
            "summary": "Replace a broken vibrator motor in your iPhone 4.",
            "difficulty": "Moderate",
            "time_required_max": 2400,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81790,
                "guid": "ax34pDXKMnJSBoPe",
                "mini": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/ax34pDXKMnJSBoPe.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 4335,
            "locale": "en",
            "revisionid": 694587,
            "modified_date": 1523257217,
            "prereq_modified_date": 1570691052,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Volume+Button+Replacement\/4335",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Volume Button",
            "title": "iPhone 4 Volume Button Replacement",
            "summary": "Replace the metal portion of the volume buttons on your iPhone 4.",
            "difficulty": "Difficult",
            "time_required_max": 0,
            "public": true,
            "userid": 18,
            "username": "Walter Galan",
            "flags": [],
            "image": {
                "id": 81841,
                "guid": "tDNVsW6v3vxgfp5O",
                "mini": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/tDNVsW6v3vxgfp5O.full"
            }
        },
        {
            "dataType": "guide",
            "guideid": 6846,
            "locale": "en",
            "revisionid": 997325,
            "modified_date": 1520540450,
            "prereq_modified_date": 1565989973,
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Wi-Fi+Antenna+Replacement\/6846",
            "type": "replacement",
            "category": "iPhone 4",
            "subject": "Wi-Fi Antenna",
            "title": "iPhone 4 Wi-Fi Antenna Replacement",
            "summary": "This guide will show you how to replace the wi-fi antenna which sits over the display connectors near the top of the phone.",
            "difficulty": "Moderate",
            "time_required_max": 900,
            "public": true,
            "userid": 105244,
            "username": "Scott Head",
            "flags": [],
            "image": {
                "id": 131305,
                "guid": "diPxJJbPrKTKJUSq",
                "mini": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/diPxJJbPrKTKJUSq.full"
            }
        }
    ],
    "related_wikis": [
        {
            "dataType": "wiki",
            "wikiid": 10454,
            "title": "iPhone 4 Troubleshooting",
            "display_title": "iPhone 4  (GSM and CDMA) Troubleshooting",
            "namespace": "WIKI",
            "summary": "Use our iPhone 4 troubleshooting guide to diagnose your device's issues. This is compatible with both GSM and CDMA models.",
            "url": "https:\/\/www.ifixit.com\/Wiki\/iPhone_4_Troubleshooting",
            "text": "Use our iPhone 4 troubleshooting guide to diagnose your device's issues. This is compatible with both GSM and CDMA models.",
            "image": {
                "id": 179279,
                "guid": "lbhvFxdx65E4JEca",
                "mini": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/lbhvFxdx65E4JEca.full"
            },
            "modified_date": 1564182175
        }
    ],
    "solutions_url": "https:\/\/www.ifixit.com\/Answers\/Device\/iPhone%204",
    "parts": {
        "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4",
        "total": 44,
        "categories": [
            {
                "tag": "Accessories",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Accessories"
            },
            {
                "tag": "Adapters",
                "count": 2,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Adapters"
            },
            {
                "tag": "Antennas",
                "count": 4,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Antennas"
            },
            {
                "tag": "Batteries",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Batteries"
            },
            {
                "tag": "Buttons",
                "count": 6,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Buttons"
            },
            {
                "tag": "Cables",
                "count": 5,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Cables"
            },
            {
                "tag": "Cameras",
                "count": 3,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Cameras"
            },
            {
                "tag": "Case Components",
                "count": 7,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Case_Components"
            },
            {
                "tag": "Dock Connectors",
                "count": 2,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Dock_Connectors"
            },
            {
                "tag": "Earbuds",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Earbuds"
            },
            {
                "tag": "Headphone Jacks",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Headphone_Jacks"
            },
            {
                "tag": "Logic Boards",
                "count": 2,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Logic_Boards"
            },
            {
                "tag": "Midframe",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Midframe"
            },
            {
                "tag": "Motherboards",
                "count": 2,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Motherboards"
            },
            {
                "tag": "Screens",
                "count": 4,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Screens"
            },
            {
                "tag": "Screws",
                "count": 2,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Screws"
            },
            {
                "tag": "Sensors",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Sensors"
            },
            {
                "tag": "SIM",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/SIM"
            },
            {
                "tag": "Speakers",
                "count": 2,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Speakers"
            },
            {
                "tag": "Test Cables",
                "count": 1,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Test_Cables"
            },
            {
                "tag": "Vibrators",
                "count": 2,
                "url": "https:\/\/www.ifixit.com\/Store\/iPhone\/iPhone-4\/Vibrators"
            }
        ]
    },
    "tools": [
        {
            "title": "Phillips #000 Screwdriver",
            "target_url": "\/Store\/Tools\/Phillips-000-Screwdriver\/IF145-030?o=4",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/TiHUpbWmMrfZqvZJ.mini",
            "itemcode": "IF145-030"
        },
        {
            "title": "iFixit Opening Tool",
            "target_url": "\/Store\/Tools\/iFixit-Opening-Tool\/IF145-335?o=2",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/hh2VUY5CpjtGFYqe.mini",
            "itemcode": "IF145-335"
        },
        {
            "title": "P2 Pentalobe Screwdriver iPhone",
            "target_url": "\/Store\/Tools\/P2-Pentalobe-Screwdriver-iPhone\/IF145-096?o=8",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/1xLyVuNgOVcLYjhN.mini",
            "itemcode": "IF145-096"
        },
        {
            "title": "Tweezers",
            "target_url": "\/Store\/Tools\/Tweezers\/IF145-020?o=5",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/vpkPZkdbvOUTTaIO.mini",
            "itemcode": "IF145-020-5"
        },
        {
            "title": "Spudger",
            "target_url": "\/Store\/Tools\/Spudger\/IF145-002?o=4",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/vcYC2G1DJXDUCRnc.mini",
            "itemcode": "IF145-002"
        },
        {
            "title": "SIM Card Eject Tool",
            "target_url": "\/Store\/Tools\/SIM-Card-Eject-Tool\/IF145-091?o=1",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/OKbwbsAqNCv4lWAP.mini",
            "itemcode": "IF145-091"
        },
        {
            "title": "Anti-Static Project Tray",
            "target_url": "\/Store\/Tools\/Anti-Static-Project-Tray\/IF145-257?o=1",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/xe2tWdmD14WfKdFS.mini",
            "itemcode": "IF145-257"
        },
        {
            "title": "Flathead 3\/32\" or 2.5 mm Screwdriver",
            "target_url": "\/Store\/Tools\/Flathead-3-32-Inch-or-2-5-mm-Screwdriver\/IF145-011?o=4",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/qoKrddNsF1G6VRgO.mini",
            "itemcode": "IF145-011"
        },
        {
            "title": "Precision Utility Knife",
            "target_url": "\/Store\/Tools\/Precision-Utility-Knife\/IF145-185?o=2",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/ZgcT1BcBvqTMcFAU.mini",
            "itemcode": "IF145-185"
        },
        {
            "title": "T5 Torx Screwdriver",
            "target_url": "\/Store\/Tools\/T5-Torx-Screwdriver\/IF145-039?o=4",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/R3SdTVx3ybLJwjhr.mini",
            "itemcode": "IF145-039"
        },
        {
            "title": "iFixit 6 Inch Metal Ruler",
            "target_url": "\/Store\/Tools\/iFixit-6-Inch-Metal-Ruler\/IF145-108?o=1",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/KIL6tOCB6Qwcia66.mini",
            "itemcode": "IF145-108"
        },
        {
            "title": "Essential Electronics Toolkit",
            "target_url": "\/Store\/Tools\/Essential-Electronics-Toolkit\/IF145-348?o=2",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/oJjshPIWHC6wQtCa.mini",
            "itemcode": "IF145-348"
        },
        {
            "title": "Phillips #00 Screwdriver",
            "target_url": "\/Store\/Tools\/Phillips-00-Screwdriver\/IF145-006?o=5",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/IRW2K22nKGqVOOnU.mini",
            "itemcode": "IF145-006"
        },
        {
            "title": "Utility Scissors",
            "target_url": "\/Store\/Tools\/Utility-Scissors\/IF145-134?o=1",
            "image_url": "https:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/HgXNPvCsXIMsKtMi.mini",
            "itemcode": "IF145-134"
        }
    ],
    "repairability_score": 6,
    "category_info": {
        "manufacturer": "Apple",
        "introduced": 1275894000
    },
    "source_revisionid": null,
    "info": [
        {
            "name": "manufacturer",
            "value": "Apple"
        },
        {
            "name": "introduced_date",
            "value": "06\/07\/2010"
        }
    ]
}
```
```

### GET /wikis/{namespace}/{title}/tags

Get all tags on a wiki

#### Route Parameters

namespace — Required — *enum*
:   Namespace for the wiki to retrieve tags from.

    **Possible Values:**

    * WIKI
    * CATEGORY
    * INFO
    * ITEM
    * USER
    * TEAM

title — Required — *string*
:   Display title for the wiki to retrieve tags from.

#### Response

```
Status: 200 OK
```

```
```
[
    "confused",
    "sandwich assembly",
    "nintendo ds",
    "bluetooth",
    "sony",
    "playstation",
    "battery",
    "powerbook",
    "backlight",
    "core duo",
    "macbook",
    "screen flicker"
]
```
```

### GET /wikis/CATEGORY/{title}/children

Get all children of a wiki.

#### Route Parameters

title — Required — *string*
:   Title of the wiki to retrieve children from.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "title": "Mac Hardware",
        "display_title": "Mac Hardware",
        "summary": "Mac hardware - anything that is made by Apple and plugs into an Apple device including external drives, power adapters, cables, converters etc.",
        "image": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/tvUTELYWt4it3Kle.standard"
    },
    {
        "title": "Mac Desktop",
        "display_title": "Mac Desktop",
        "summary": "Full repair guides for Apple desktop computers, including iMac repair, Mac Mini repair, and repair guides for awesome vintage Macs.",
        "image": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/NB2AcCAfwLAfwUUR.standard"
    },
    {
        "title": "Mac Laptop",
        "display_title": "Mac Laptop",
        "summary": "Repair manuals for over two decades of Mac Laptops\u2014iBook, PowerBook, MacBook, MacBook Pro, MacBook Air.",
        "image": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/wQXgRbDqWZVEqCrY.standard"
    }
]
```
```

### POST /wikis

Create a new wiki. The fields available to set as well as the ones returned are determined by the namespace of the new wiki. See [namespace definitions](#namespaces).

#### Request Body

namespace — Required — *enum*
:   Namespace for the new wiki.

    **Possible Values:**

    * WIKI
    * CATEGORY
    * INFO
    * ITEM
    * USER
    * TEAM

title — Required — *string*
:   Title for the wiki. This determines the URL of wiki and the default display\_title. If the namespace is a USER or TEAM, the title must be the userid or teamid as a string.

contents — Required — *string*
:   Main contents for the wiki. This is a free form wiki text field that gets rendered into HTML. See [Wiki Syntax](../../../../Help/Wiki_Syntax/README.md).

image — Optional — *int*
:   imageid to set as the main image for this wiki. The image must be available in the user's [media manager](../Users/README.md#get-user's-images).

display\_title — Optional — *string*
:   Display title for the wiki. This does not change the wiki's title but does change the title used for display. Available to Authors and users with more than 500 reputation on the WIKI, INFO, CATEGORY, and ITEM namespaces.

repairability\_score — Optional — *int*
:   Repairability score for the wiki. Valid values are 0 through 10 -- 0 being least repairable and 10 being most repairable. null removes the score. Available to Admins on the CATEGORY namespace on iFixit.

source\_revisionid — Optional — *int*
:   Revisionid for the wiki in the master langid that this wiki is up to date with. This field is required if the wiki being created is a translation of an existing wiki, otherwise it is forbidden.

flags — Optional — *array*
:   List of flagids to apply to the wiki. See the [Flags page](../../../../Info/Flags/README.md#Section_Wiki_Flags) for a list of acceptable values as well as our [flags documentation](https://help.dozuki.com/Help/About_Flags) for more information.

description — Optional — *string*
:   Short description of the wiki. Available on the CATEGORY and ITEM namespaces.

suppliers — Optional — *array of objects*
:   Array of objects that define types of items and where they can be found. This can be used to populate the item database that can be referenced from guides. All of the fields are optional but there must be at least one. Available on the ITEM namespace.

    * **part\_#**— Part number.
    * **type**— Type of item e.g. color. Can be referenced directly from a guide item.
    * **supplier**— Name of supplier/manufacturer.
    * **url**— URL of source.

info — Optional — *array of objects*
:   Array of name/value objects that define auxiliary metadata. Repeated names are allowed. Available on the CATEGORY and ITEM namespaces.

    * **name**— Name of the field e.g. manufacturer
    * **value**— Value of the field e.g. Apple

#### Response

```
Status: 201 Created
```

```
```
{
    "wikiid": 1198,
    "langid": "en",
    "namespace": "CATEGORY",
    "title": "iPhone 4",
    "revisionid": 608173,
    "contents_raw": "== Background and Identification ==\n\nThe iPhone 4 is the fourth iteration of Apple's cellphone line. Announced on June 7th, it is differentiated from earlier generations by having a squarish physical appearance, glass for both front and back panels, and a steel frame that doubles as reception antennas.\n\nDifficulty with repairing the iPhone 4 depends on which part of the phone fails. The front panel glass is fused to the LCD and digitizer, which means that the glass can no longer be repaired or replaced individually. Users who accidentally shatter the iPhone 4's front panel will have to replace all three (as a single unit) in order to successfully repair their iPhone 4. The back panel, however, is replaceable by unscrewing two screws and sliding up the panel.\n\nReplacing the battery, on the other hand, is easily accomplished -- even though Apple ascertains that no parts within the iPhone 4 are user-serviceable. To replace the battery, the user can follow iFixit's [guide|3141|battery replacement guide] to remove the back panel and disconnect the battery.\n\n[document|777|iPhone_4_Schematics.pdf]\n\n== Specifications ==\n\n'''Announce date''': June 07, 2010\n\n'''Model:''' A1332\n\n'''Developer''': [http:\/\/www.apple.com\/|http:\/\/www.apple.com]\n\n'''Operating System''': [http:\/\/en.wikipedia.org\/wiki\/IPhone_OS_version_history#current|iOS 4.0 through iOS 7.1.2]\n\n'''Display''' (''Retina Display''):\n\n* 3.5 in (89 mm)\n* 3:2 aspect ratio\n* 960 x 640 px at 326 ppi \n* 800:1 contrast ratio\n* Scratch-Resistant, glossy, glass-covered IPS LCD screen\n* Oleophobic coating\n\n'''Camera''': Contains both front and rear facing cameras.\n\n* Front Camera\n** .3 MP\n** SD Video (480p) at 30fps\n* Rear Camera\n** 5MP\n** HD Video (720p) at 30fps\n** LED Flash\n\n'''Processor''': Apple A4 system-on-a-chip\n\n'''RAM''': 512 MB eDRAM\n\n'''Storage''': 8, 16, or 32 GB Flash Memory\n\n'''Wireless Connectivity''':\n\n* Integrated 802.11n (2.4 GHz only) \n* Bluetooth 2.1 + EDR\n* Quad-band UMTS\/HSDPA (850, 900, 1900, 2100 MHz) and GSM\/EDGE (850, 900, 1800, 1900 MHz)\n* 5.76 Mbit\/s HSUPA\n\n'''Battery''': 3.7 V, 1,420 mAh\n\n'''Dimensions''':  4.5 \u00d7 2.31 \u00d7 0.37 in (115.2 \u00d7 58.6 \u00d7 9.3 mm)\n\n'''Weight''': 137 g (4.8 oz)\n\n'''Colors''': Black or White\n\n== Troubleshooting ==\n\n* Diagnose any issues you may be having with your iPhone 4 using our [[iPhone 4 Troubleshooting|iPhone 4 Troubleshooting Guide]].\n* Diagnose and repair screen backlight issues with our [[iDevice Backlight Troubleshooting|iDevice Backlight Troubleshooting Page]].\n\n== Additional Information ==\n\n* Thanks to Nathan Henderson for this great screw mat for the display repair: [document|762|iphone4gsmscrewtemp.pdf]\n* [[Troubleshoot|iFixit: List of Troubleshooting Guides]]\n* [http:\/\/en.wikipedia.org\/wiki\/iPhone|Wikipedia: iPhone]\n* [http:\/\/www.everyipod.com\/iphone-specs\/index-iphone.html|EveryMac: iPhone Specs]\n* [http:\/\/www.apple.com\/iphone\/|Apple: iPhone Products]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-repair-guides\/|iFixit Blog: iPhone 4 Repair Guides]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-wallpapers-gyro-and-internals\/|iFixit Blog: iPhone 4 Wallpapers Gyros and Internals]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-teardown\/|iFixit Blog: iPhone 4 Teardown]\n* [http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-specs-revealed\/|iFixit Blog: iPhone 4 Specs Revealed]\n* [http:\/\/www.ifixit.com\/blog\/2010\/05\/iphone-4g-processor-revealed\/|iFixit Blog: iPhone 4G Processor Revealed]",
    "contents_json": {
        "type": "doc",
        "content": [
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Background and Identification"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "The iPhone 4 is the fourth iteration of Apple's cellphone line. Announced on June 7th, it is differentiated from earlier generations by having a squarish physical appearance, glass for both front and back panels, and a steel frame that doubles as reception antennas."
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Difficulty with repairing the iPhone 4 depends on which part of the phone fails. The front panel glass is fused to the LCD and digitizer, which means that the glass can no longer be repaired or replaced individually. Users who accidentally shatter the iPhone 4's front panel will have to replace all three (as a single unit) in order to successfully repair their iPhone 4. The back panel, however, is replaceable by unscrewing two screws and sliding up the panel."
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Replacing the battery, on the other hand, is easily accomplished -- even though Apple ascertains that no parts within the iPhone 4 are user-serviceable. To replace the battery, the user can follow iFixit's "
                    },
                    {
                        "type": "text",
                        "text": "[guide|3141|battery replacement guide]"
                    },
                    {
                        "type": "text",
                        "text": " to remove the back panel and disconnect the battery."
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "[document|777|iPhone_4_Schematics.pdf]"
                    }
                ]
            },
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Specifications"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Announce date",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": June 07, 2010"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Model:",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": " A1332"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Developer",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": "
                    },
                    {
                        "type": "text",
                        "marks": [
                            {
                                "type": "link",
                                "attrs": {
                                    "href": "http:\/\/www.apple.com\/",
                                    "target": false
                                }
                            }
                        ],
                        "text": "http:\/\/www.apple.com"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Operating System",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": "
                    },
                    {
                        "type": "text",
                        "marks": [
                            {
                                "type": "link",
                                "attrs": {
                                    "href": "http:\/\/en.wikipedia.org\/wiki\/IPhone_OS_version_history#current",
                                    "target": false
                                }
                            }
                        ],
                        "text": "iOS 4.0 through iOS 7.1.2"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Display",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": " ("
                    },
                    {
                        "type": "text",
                        "text": "Retina Display",
                        "marks": [
                            {
                                "type": "em"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": "):"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "3.5 in (89 mm)"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "3:2 aspect ratio"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "960 x 640 px at 326 ppi "
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "800:1 contrast ratio"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Scratch-Resistant, glossy, glass-covered IPS LCD screen"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Oleophobic coating"
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Camera",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": Contains both front and rear facing cameras."
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Front Camera"
                                    }
                                ]
                            },
                            {
                                "type": "bullet_list",
                                "attrs": [],
                                "content": [
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": ".3 MP"
                                                    }
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "SD Video (480p) at 30fps"
                                                    }
                                                ]
                                            }
                                        ]
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Rear Camera"
                                    }
                                ]
                            },
                            {
                                "type": "bullet_list",
                                "attrs": [],
                                "content": [
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "5MP"
                                                    }
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "HD Video (720p) at 30fps"
                                                    }
                                                ]
                                            }
                                        ]
                                    },
                                    {
                                        "type": "list_item",
                                        "content": [
                                            {
                                                "type": "paragraph",
                                                "content": [
                                                    {
                                                        "type": "text",
                                                        "text": "LED Flash"
                                                    }
                                                ]
                                            }
                                        ]
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Processor",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": Apple A4 system-on-a-chip"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "RAM",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 512 MB eDRAM"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Storage",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 8, 16, or 32 GB Flash Memory"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Wireless Connectivity",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ":"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Integrated 802.11n (2.4 GHz only) "
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Bluetooth 2.1 + EDR"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Quad-band UMTS\/HSDPA (850, 900, 1900, 2100 MHz) and GSM\/EDGE (850, 900, 1800, 1900 MHz)"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "5.76 Mbit\/s HSUPA"
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Battery",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 3.7 V, 1,420 mAh"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Dimensions",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ":  4.5 \u00d7 2.31 \u00d7 0.37 in (115.2 \u00d7 58.6 \u00d7 9.3 mm)"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Weight",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": 137 g (4.8 oz)"
                    }
                ]
            },
            {
                "type": "paragraph",
                "content": [
                    {
                        "type": "text",
                        "text": "Colors",
                        "marks": [
                            {
                                "type": "strong"
                            }
                        ]
                    },
                    {
                        "type": "text",
                        "text": ": Black or White"
                    }
                ]
            },
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Troubleshooting"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Diagnose any issues you may be having with your iPhone 4 using our "
                                    },
                                    {
                                        "type": "text",
                                        "text": "[[iPhone 4 Troubleshooting|iPhone 4 Troubleshooting Guide]]"
                                    },
                                    {
                                        "type": "text",
                                        "text": "."
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Diagnose and repair screen backlight issues with our "
                                    },
                                    {
                                        "type": "text",
                                        "text": "[[iDevice Backlight Troubleshooting|iDevice Backlight Troubleshooting Page]]"
                                    },
                                    {
                                        "type": "text",
                                        "text": "."
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "type": "heading",
                "attrs": {
                    "level": 2
                },
                "content": [
                    {
                        "type": "text",
                        "text": "Additional Information"
                    }
                ]
            },
            {
                "type": "bullet_list",
                "attrs": [],
                "content": [
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "Thanks to Nathan Henderson for this great screw mat for the display repair: "
                                    },
                                    {
                                        "type": "text",
                                        "text": "[document|762|iphone4gsmscrewtemp.pdf]"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "text": "[[Troubleshoot|iFixit: List of Troubleshooting Guides]]"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/en.wikipedia.org\/wiki\/iPhone",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "Wikipedia: iPhone"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.everyipod.com\/iphone-specs\/index-iphone.html",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "EveryMac: iPhone Specs"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.apple.com\/iphone\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "Apple: iPhone Products"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-repair-guides\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Repair Guides"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-wallpapers-gyro-and-internals\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Wallpapers Gyros and Internals"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-teardown\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Teardown"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-specs-revealed\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4 Specs Revealed"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "type": "list_item",
                        "content": [
                            {
                                "type": "paragraph",
                                "content": [
                                    {
                                        "type": "text",
                                        "marks": [
                                            {
                                                "type": "link",
                                                "attrs": {
                                                    "href": "http:\/\/www.ifixit.com\/blog\/2010\/05\/iphone-4g-processor-revealed\/",
                                                    "target": false
                                                }
                                            }
                                        ],
                                        "text": "iFixit Blog: iPhone 4G Processor Revealed"
                                    }
                                ]
                            }
                        ]
                    }
                ]
            }
        ]
    },
    "contents_rendered": "<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Background_and_Identification\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Background_and_Identification\" class=\"header\">Background and Identification<\/h2><\/div>\n\n<p>The iPhone 4 is the fourth iteration of Apple's cellphone line. Announced on June 7th, it is differentiated from earlier generations by having a squarish physical appearance, glass for both front and back panels, and a steel frame that doubles as reception antennas.<\/p>\n\n<p>Difficulty with repairing the iPhone 4 depends on which part of the phone fails. The front panel glass is fused to the LCD and digitizer, which means that the glass can no longer be repaired or replaced individually. Users who accidentally shatter the iPhone 4's front panel will have to replace all three (as a single unit) in order to successfully repair their iPhone 4. The back panel, however, is replaceable by unscrewing two screws and sliding up the panel.<\/p>\n\n<p>Replacing the battery, on the other hand, is easily accomplished -- even though Apple ascertains that no parts within the iPhone 4 are user-serviceable. To replace the battery, the user can follow iFixit's <a href=\"\/Guide\/iPhone+4+Battery+Replacement\/3141\">battery replacement guide<\/a> to remove the back panel and disconnect the battery.<\/p>\n\n<p><a href=\"\/Document\/TtSBvZeFdrgPZSTM\/iPhone_4_Schematics.pdf\" class=\"docLink\">iPhone_4_Schematics.pdf<\/a><\/p>\n\n<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Specifications\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Specifications\" class=\"header\">Specifications<\/h2><\/div>\n\n<p><strong>Announce date<\/strong>: June 07, 2010<\/p>\n\n<p><strong>Model:<\/strong> A1332<\/p>\n\n<p><strong>Developer<\/strong>: <a href=\"http:\/\/www.apple.com\/\" rel=\"nofollow noopener noreferrer\">http:\/\/www.apple.com<\/a><\/p>\n\n<p><strong>Operating System<\/strong>: <a href=\"http:\/\/en.wikipedia.org\/wiki\/IPhone_OS_version_history#current\">iOS 4.0 through iOS 7.1.2<\/a><\/p>\n\n<p><strong>Display<\/strong> (<em>Retina Display<\/em>):<\/p>\n\n<ul><li>3.5 in (89 mm)<\/li><li>3:2 aspect ratio<\/li><li>960 x 640 px at 326 ppi <\/li><li>800:1 contrast ratio<\/li><li>Scratch-Resistant, glossy, glass-covered IPS LCD screen<\/li><li>Oleophobic coating<\/li><\/ul>\n\n<p><strong>Camera<\/strong>: Contains both front and rear facing cameras.<\/p>\n\n<ul><li>Front Camera<ul><li>.3 MP<\/li><li>SD Video (480p) at 30fps<\/li><\/ul><\/li><li>Rear Camera<ul><li>5MP<\/li><li>HD Video (720p) at 30fps<\/li><li>LED Flash<\/li><\/ul><\/li><\/ul>\n\n<p><strong>Processor<\/strong>: Apple A4 system-on-a-chip<\/p>\n\n<p><strong>RAM<\/strong>: 512 MB eDRAM<\/p>\n\n<p><strong>Storage<\/strong>: 8, 16, or 32 GB Flash Memory<\/p>\n\n<p><strong>Wireless Connectivity<\/strong>:<\/p>\n\n<ul><li>Integrated 802.11n (2.4 GHz only) <\/li><li>Bluetooth 2.1 + EDR<\/li><li>Quad-band UMTS\/HSDPA (850, 900, 1900, 2100 MHz) and GSM\/EDGE (850, 900, 1800, 1900 MHz)<\/li><li>5.76 Mbit\/s HSUPA<\/li><\/ul>\n\n<p><strong>Battery<\/strong>: 3.7 V, 1,420 mAh<\/p>\n\n<p><strong>Dimensions<\/strong>:  4.5 \u00d7 2.31 \u00d7 0.37 in (115.2 \u00d7 58.6 \u00d7 9.3 mm)<\/p>\n\n<p><strong>Weight<\/strong>: 137 g (4.8 oz)<\/p>\n\n<p><strong>Colors<\/strong>: Black or White<\/p>\n\n<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Troubleshooting\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Troubleshooting\" class=\"header\">Troubleshooting<\/h2><\/div>\n\n<ul><li>Diagnose any issues you may be having with your iPhone 4 using our <a href=\"\/Wiki\/iPhone_4_Troubleshooting\">iPhone 4 Troubleshooting Guide<\/a>.<\/li><li>Diagnose and repair screen backlight issues with our <a href=\"\/Wiki\/iDevice_Backlight_Troubleshooting\">iDevice Backlight Troubleshooting Page<\/a>.<\/li><\/ul>\n\n<div class=\"clearer\"><\/div><div class=\"headerContainer\"><a class=\"selfLink\" href=\"#Section_Additional_Information\" title=\"Link to this section\" aria-hidden=\"true\"><i  class=\"svg-icon\"   style=\"display: inline-block; width: 16px; height: 16px;\"><svg xmlns=\"http:\/\/www.w3.org\/2000\/svg\" width=\"16\" height=\"16\" viewBox=\"0 0 16 16\" fill=\"currentColor\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M13.1 2.899a3.976 3.976 0 0 0-5.622 0l-.94.94A.85.85 0 0 0 7.742 5.04l.94-.939a2.276 2.276 0 1 1 3.218 3.219l-.94.94a.85.85 0 1 0 1.203 1.201l.939-.94a3.976 3.976 0 0 0 0-5.622zM2.9 13.101a3.976 3.976 0 0 0 5.622 0l.94-.94a.85.85 0 0 0-1.203-1.201l-.94.939A2.276 2.276 0 1 1 4.102 8.68l.94-.94A.85.85 0 0 0 3.839 6.54l-.94.94a3.976 3.976 0 0 0 0 5.622z\"><\/path><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M10.119 5.881a.875.875 0 0 1 0 1.238l-3 3A.875.875 0 0 1 5.88 8.88l3-3a.875.875 0 0 1 1.238 0z\"><\/path><\/svg><\/i><\/a><h2 id=\"Section_Additional_Information\" class=\"header\">Additional Information<\/h2><\/div>\n\n<ul><li>Thanks to Nathan Henderson for this great screw mat for the display repair: <a href=\"\/Document\/GoGoGOWORRLn3s2d\/iphone4gsmscrewtemp.pdf\" class=\"docLink\">iphone4gsmscrewtemp.pdf<\/a><\/li><li><a href=\"\/Wiki\/Troubleshoot\">iFixit: List of Troubleshooting Guides<\/a><\/li><li><a href=\"http:\/\/en.wikipedia.org\/wiki\/iPhone\">Wikipedia: iPhone<\/a><\/li><li><a href=\"http:\/\/www.everyipod.com\/iphone-specs\/index-iphone.html\" rel=\"nofollow noopener noreferrer\">EveryMac: iPhone Specs<\/a><\/li><li><a href=\"http:\/\/www.apple.com\/iphone\/\" rel=\"nofollow noopener noreferrer\">Apple: iPhone Products<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-repair-guides\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Repair Guides<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-wallpapers-gyro-and-internals\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Wallpapers Gyros and Internals<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-teardown\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Teardown<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/06\/iphone-4-specs-revealed\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4 Specs Revealed<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2010\/05\/iphone-4g-processor-revealed\/\" rel=\"nofollow noopener noreferrer\">iFixit Blog: iPhone 4G Processor Revealed<\/a><\/li><\/ul>",
    "can_edit": true,
    "flags": [],
    "image": {
        "id": 242904,
        "guid": "qV2UinVhSchxgPGo",
        "mini": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.thumbnail",
        "140x105": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.140x105",
        "200x150": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.200x150",
        "standard": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.standard",
        "440x330": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.440x330",
        "medium": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.medium",
        "large": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.large",
        "huge": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.huge",
        "original": "https:\/\/www.ifixit.com\/igi\/qV2UinVhSchxgPGo.full"
    },
    "documents": [
        {
            "documentid": 762,
            "guid": "GoGoGOWORRLn3s2d",
            "date": 1330832772,
            "size": 842275,
            "pages": 1,
            "filename": "iphone4gsmscrewtemp.pdf",
            "title": "iphone4gsmscrewtemp.pdf",
            "document_extension": "pdf",
            "image": {
                "id": 153658,
                "guid": "wVGpFWNjqJtkAGVE",
                "mini": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.large",
                "original": "https:\/\/www.ifixit.com\/igi\/wVGpFWNjqJtkAGVE.full"
            },
            "url": "\/Document\/GoGoGOWORRLn3s2d\/iphone4gsmscrewtemp.pdf",
            "download_url": "https:\/\/www.ifixit.com\/doc\/GoGoGOWORRLn3s2d.pdf",
            "display": null
        },
        {
            "documentid": 777,
            "guid": "TtSBvZeFdrgPZSTM",
            "date": 1337045119,
            "size": 364962,
            "pages": 30,
            "filename": "iPhone_4_Schematics.pdf",
            "title": "iPhone_4_Schematics.pdf",
            "document_extension": "pdf",
            "image": {
                "id": 165916,
                "guid": "iQGvUxaQAyZDPiUm",
                "mini": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.200x150",
                "standard": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.standard",
                "440x330": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.440x330",
                "medium": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.large",
                "huge": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.huge",
                "original": "https:\/\/www.ifixit.com\/igi\/iQGvUxaQAyZDPiUm.full"
            },
            "url": "\/Document\/TtSBvZeFdrgPZSTM\/iPhone_4_Schematics.pdf",
            "download_url": "https:\/\/www.ifixit.com\/doc\/TtSBvZeFdrgPZSTM.pdf",
            "display": null
        }
    ],
    "display_title": "iPhone 4 Repair",
    "ancestors": [
        {
            "dataType": "wiki",
            "wikiid": 63,
            "title": "iPhone",
            "display_title": "Apple iPhone",
            "namespace": "CATEGORY",
            "summary": "Everything you need to repair your iPhone yourself! iFixit has free repair guides and disassembly information for every single iPhone, as well as the best replacement parts and tools in the galaxy.",
            "url": "https:\/\/www.ifixit.com\/Device\/iPhone",
            "text": "Everything you need to repair your iPhone yourself! iFixit has free repair guides and disassembly information for every single iPhone, as well as the best replacement parts and tools in the galaxy.",
            "image": {
                "id": 1252960,
                "guid": "QYJaAjRxokZfsvJt",
                "mini": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.thumbnail",
                "140x105": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.140x105",
                "200x150": "https:\/\/www.ifixit.com\/igi\/QYJaAjRxokZfsvJt.200x150",
```
```
