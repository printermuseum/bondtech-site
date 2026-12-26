<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200806130315/https://support.bondtech.se/api/2.0/doc/Content_Hierarchy from 2020-08-06. Text and pictures belong to Bondtech AB.

# API v2.0 - Content Hierarchy Documentation - Step By Step Guides

# Content Hierarchy

The content hierarchy endpoints allow you to browse the site's [content hierarchy](../../../../Help/Category_Manager/README.md) to find information about a category. Categories are nested to create a hierarchy and organize content.

### GET /categories

List all category titles in the hierarchy structure except for stubs.

#### Query Parameters

requireGuides — Optional — *boolean*
:   Return only categories that contain published guides. Defaults to false.

includeStubs — Optional — *boolean*
:   Include categories that are missing an image or summary in the response. Defaults to false, but is set to true if the parameter is used (the value is thrown out).

machineTranslateLangid — Optional — *string*
:   langid of the language to machine translate display titles into (one of: en,de,it,fr,...). If not specified, the display titles will not be machine translated. (Note, this parameter only affects the response if the 'withDisplayTitles' query parameter is also included, since only display titles are translated.

#### Response

```
Status: 200 OK
```

```
```
{
    "Camera": {
        "Canon Camera": {
            "Canon AE-1": [],
            "Canon EOS 30": [],
            "Canon EOS 5D Mark II": [],
            "Canon EOS 7D": [],
            "Canon EOS A2": [],
            "Canon EOS Digital Rebel (300D)": [],
            "Canon EOS Rebel G": [],
            "Canon EOS Rebel T2i": [],
            "Canon EOS Rebel XS": [],
            "Canon PowerShot 1200": [],
            "Canon PowerShot A200": [],
            "Canon PowerShot A460": [],
            "Canon PowerShot A470": [],
            "Canon PowerShot A520": [],
            "Canon PowerShot A550": [],
            "Canon PowerShot A590 IS": [],
            "Canon PowerShot A610": [],
            "Canon Powershot A70": [],
            "Canon PowerShot A75": [],
            "Canon PowerShot A80": [],
            "Canon Powershot S200": [],
            "Canon PowerShot S230": [],
            "Canon Powershot S3 IS": [],
            "Canon PowerShot S400": [],
            "Canon PowerShot S410": [],
            "Canon PowerShot S50": [],
            "Canon PowerShot S500": [],
            "Canon PowerShot S80": [],
            "Canon PowerShot SD1000": [],
            "Canon PowerShot SD1100 IS": [],
            "Canon PowerShot SD200": [],
            "Canon PowerShot SD400": [],
            "Canon PowerShot SD450": [],
            "Canon Powershot SD550": [],
            "Canon PowerShot SD700": [],
            "Canon PowerShot SD750": [],
            "Canon Powershot SD790 IS": [],
            "Canon PowerShot SD800 IS": [],
            "Canon PowerShot SD850 IS": [],
            "Canon PowerShot SD870 IS": [],
            "Canon Powershot SD880": []
        },
        "Fujifilm Camera": {
            "Fujifilm Endeavor 100ix": [],
            "Fujifilm FinePix 4700zoom": [],
            "Fujifilm FinePix A340": []
        },
        "Kodak Camera": {
            "Kodak EasyShare C142": [],
            "Kodak Easyshare C183": [],
            "Kodak EasyShare C195": [],
            "Kodak EasyShare C713": [],
            "Kodak Easyshare C813": [],
            "Kodak EasyShare C913": [],
            "Kodak EasyShare CD82": [],
            "Kodak EasyShare LS743": [],
            "Kodak EasyShare Z1015 IS": [],
            "Kodak EasyShare Z1275": [],
            "Kodak S100 EF": []
        },
        "Nikon Camera": {
            "Nikon Coolpix 3500": [],
            "Nikon Coolpix 4600": [],
            "Nikon Coolpix 7900": [],
            "Nikon Coolpix 995": [],
            "Nikon Coolpix E5700": [],
            "Nikon Coolpix L16": [],
            "Nikon Coolpix L18": [],
            "Nikon COOLPIX P2": [],
            "Nikon Coolpix P4": [],
            "Nikon Coolpix S1000pj": [],
            "Nikon Coolpix S210": [],
            "Nikon Coolpix S220": [],
            "Nikon Coolpix S51c": [],
            "Nikon CoolPix S600": [],
            "Nikon COOLPIX S610c": [],
            "Nikon D5100": [],
            "Nikon D70": [],
            "Nikon D80": [],
            "Nikon N2000 (F301)": [],
            "Nikon SB600 Speedlight": []
        },
        "Olympus Camera": {
            "Olympus C-765": [],
            "Olympus D590": [],
            "Olympus FE-210": [],
            "Olympus Stylus 1010": [],
            "Olympus Stylus 300": [],
            "Olympus Stylus 410": [],
            "Olympus Stylus 725 SW": []
        },
        "Panasonic Camera": {
            "Panasonic Lumix DMC-F7": [],
            "Panasonic Lumix DMC-FX01": [],
            "Panasonic Lumix DMC-FX07": [],
            "Panasonic Lumix DMC-TZ5": []
        },
        "Polaroid Camera": {
            "Polaroid a520": [],
            "Polaroid i533": [],
            "Polaroid i835": [],
            "Polaroid One-Step 600": [],
            "Polaroid Sun 600 LMS": []
        },
        "Samsung Camera": {
            "Samsung Digimax L83T": [],
            "Samsung L100": [],
            "Samsung PL20": [],
            "Samsung S630": [],
            "Samsung S860": []
        },
        "Sanyo Camera": {
            "Sanyo S1414": [],
            "Sanyo VPC S1275": [],
            "Sanyo VPC-S1415": [],
            "Sanyo VPC-T700": [],
            "Sanyo VPC-T850": [],
            "Sanyo VPC-X1200": []
        },
        "Sony Camera": {
            "Sony bloggie 3d player": [],
            "Sony Cyber-shot 5.1 mega pixel DSC-P100": [],
            "Sony Cyber-shot DSC W150": [],
            "Sony Cyber-shot DSC-H2": [],
            "Sony Cyber-shot DSC-P10": [],
            "Sony Cyber-shot DSC-P9": [],
            "Sony Cyber-shot DSC-S2100": [],
            "Sony Cyber-shot DSC-S650": [],
            "Sony Cyber-shot DSC-T1": [],
            "Sony Cyber-Shot DSC-W120": [],
            "Sony Cyber-shot DSC-W230": [],
            "Sony Cyber-shot DSC-W290": [],
            "Sony Cyber-shot DSC-W5": [],
            "Sony Cyber-shot DSC-W55": [],
            "Sony Cybershot DSC-P52": [],
            "Sony Cybershot DSC-T1": [],
            "Sony Handycam DCR-DVD103": []
        },
        "Casio Exilim EX-Z70": [],
        "Casio Exilim EX-Z850": [],
        "HP Photosmart 935 Digital Camera": [],
        "Leica Z2X": [],
        "Minolta X-370": [],
        "Yashica TL-Super": []
    },
    "Game Console": {
        "Microsoft Game Console": {
            "Microsoft Game Console Accessory": {
                "Mad Catz Street Fighter IV FightPad": [],
                "Microsoft Kinect": [],
                "Turtle Beach Ear Force X11": [],
                "Xbox 360 Wireless Controller": []
            },
            "Microsoft TV Console": {
                "Xbox": [],
                "Xbox 360": [],
                "Xbox 360 S": []
            }
        },
        "Nintendo Game Console": {
            "Nintendo Game Console Accessory": {
                "Nintendo GameCube Controller": [],
                "Nintendo WaveBird Wireless Controller": []
            },
            "Nintendo Handheld Console": {
                "Game Boy": [],
                "Game Boy Advance": [],
                "Game Boy Color": [],
                "Game Boy Micro": [],
                "Nintendo 3DS": [],
                "Nintendo DS": [],
                "Nintendo DS Lite": [],
                "Nintendo DSi": [],
                "Nintendo DSi XL": [],
                "Nintendo Game Boy Advance SP": []
            },
            "Nintendo TV Console": {
                "Nintendo 64": [],
                "Nintendo Entertainment System": [],
                "Nintendo GameCube": [],
                "Nintendo Wii": [],
                "Nintendo Wii U": [],
                "Super Nintendo": []
            }
        },
        "Retro Game Console": {
            "Atari 2600": [],
            "Magnavox Odyssey 100": [],
            "Nintendo Family Computer (Famicom)": [],
            "Nintendo Virtual Boy": [],
            "RCA Studio II": [],
            "Vectrex": []
        },
        "Sega Game Console": {
            "Sega CD": [],
            "Sega Dreamcast": [],
            "Sega Game Gear": [],
            "Sega Genesis": [],
            "Sega Saturn": []
        },
        "Sony Game Console": {
            "Sony Accessories": {
                "DualShock 3": [],
                "PlayStation Move": [],
                "Playstation Move Navigation Controller": []
            },
            "Sony Handheld Console": {
                "PSP 3000": {
                    "PSP 300x": [],
                    "PSP 300xc": []
                },
                "PlayStation Vita": [],
                "PSP 1000": [],
                "PSP 2000": [],
                "PSP E1000": [],
                "PSP Go": []
            },
            "Sony TV Console": {
                "PlayStation": [],
                "PlayStation 2": [],
                "PlayStation 2 Slimline": [],
                "PlayStation 3": [],
                "PlayStation 3 Slim": [],
                "PlayStation 3 Super Slim": [],
                "Sony DVP-SR200P": []
            }
        }
    },
    "Home Stereo and Theater": {
        "DVD Player": {
            "Magnavox MWD200F": [],
            "Panasonic DVD-RV31 Player": [],
            "Philips DVP642": [],
            "Samsung DVD-P230": [],
            "Samsung P241": [],
            "Sony 7\" DVP-FX730 Portable DVD Player": [],
            "Toshiba SD-K740": []
        },
        "Hafler": {
            "Hafler DH-200": [],
            "Hafler DH-220": []
        },
        "Home Audio Amplifier": {
            "Cambridge Audio A3i": [],
            "Onkyo TX-800": []
        },
        "Home Audio Receiver": {
            "Kenwood Eleven III Reciever": [],
            "Kenwood Receiver KR-V7070": []
        },
        "Set-Top Box": {
            "Apple TV 1st Generation": [],
            "Apple TV 2nd Generation": [],
            "Apple TV 3rd Generation": [],
            "Boxee Box": [],
            "Logitech Revue": [],
            "Nexus Q": [],
            "TiVo Series 2 TCD540080": [],
            "Vizio Co-Star": []
        },
        "Television": {
            "LG 17LX1R": [],
            "Mitsubishi WD57734": [],
            "Sanyo dp50747 Plasma TV": [],
            "Sharp Aquos LC13B2UA": []
        },
        "Boston Acoustics Micro90pv": [],
        "Meyer Sound MM-4 Ultra Compact Wide-Range Loudspeaker": [],
        "Panasonic SA-HT810V": [],
        "Panasonic SA-PM17": [],
        "TiVo Series 2 TCD24008A Digital Video Recorder": []
    },
    "Household": {
        "Appliance": {
            "Kitchen Appliance": {
                "Blender": {
                    "Blendtec Total Blender": []
                },
                "Black and Decker Toast R Oven": [],
                "Breville BKC600XL": [],
                "GE Microwave Oven": [],
                "Keurig B70 Platinum": [],
                "Keurig B77": [],
                "Keurig Elite": [],
                "Keurig Platinum": [],
                "Microwave Oven": [],
                "Nostalgia Electrics RHP-310": [],
                "Rival 16131 Toaster": [],
                "Starbucks Barista": [],
                "Toaster": []
            },
            "Vacuum Cleaner": {
                "Dyson DC14": [],
                "iRobot Roomba 4100": [],
                "iRobot Roomba 5xx Series": [],
                "Sanitaire SC684": []
            },
            "Water Dispenser": {
                "GE Profile Tri Temperature Water dispenser": []
            },
            "Baby Lock Ellegante 2": [],
            "Black and Decker BL3000S": [],
            "Dishwasher": [],
            "Farberware FSTO100": [],
            "GD Midea FT30-3D": [],
            "Hairdryer": [],
            "Kenmore 110 Series Washing Machine": [],
            "Kenmore 90 Series Washing Machine": [],
            "Kenmore Elite HE3 Dryer": [],
            "Kenmore Elite HE3 Washer": [],
            "Quasar Microwave": [],
            "Revlon 473": [],
            "Seville Classics MSC10166": [],
            "Sewing Machine": [],
            "Vulcan Gas Stove": [],
            "Westpointe Dehumidifier MDC 45AE": []
        },
        "Clothing": {
            "Jeans": [],
            "Shoe": []
        },
        "Electronics": {
            "Calculator": {
                "Hewlett Packard 48GX": [],
                "Texas Instruments TI-82": [],
                "Texas Instruments TI-83 Plus": [],
                "Texas Instruments TI-92": [],
                "TI-Nspire": []
            },
            "Camcorder": {
                "Aiptek DZO-V58N": [],
                "Canon Optura 100MC": [],
                "Flip MinoHD": [],
                "Flip Ultra HD": [],
                "Flip Video": [],
                "GoPro HD Hero 2": [],
                "GoPro Hero3": [],
                "Jazz HDV178 Camcorder": [],
                "JVC GR-D290U": [],
                "Kodak Zi8": [],
                "Panasonic D-snap SV-AV50": [],
                "Panasonic PV-GS9": [],
                "RCA CC310": [],
                "RCA Small Wonders Camcorder CC176": [],
                "Sony CCD-TR81": [],
                "Sony Handycam CCD-TR5": []
            },
            "Car Audio": {
                "Kenwood KDC-X789": [],
                "Sony CDX-L480X": []
            },
            "Miscellaneous Electronics": {
                "GPS": {
                    "Garmin eTrex Vista H": [],
                    "Garmin GPS V": [],
                    "Garmin Nuvi 1200": [],
                    "Garmin Nuvi 200": [],
                    "Garmin Nuvi 255W": [],
                    "Garmin Nuvi 680": [],
                    "Garmin StreetPilot c320": [],
                    "Garmin StreetPilot c330": [],
                    "Magellan RoadMate 1200": [],
                    "TomTom Go 910": [],
                    "TomTom ONE": [],
                    "TomTom XL": []
                },
                "PDA": {
                    "BlackBerry R900M": [],
                    "Casio Cassiopeia E-125": [],
                    "Handspring Visor Deluxe PDA": [],
                    "Handspring Visor Edge": [],
                    "HP iPAQ H2200": [],
                    "HP iPAQ h4155": [],
                    "HP iPAQ HW6515": [],
                    "IBM WorkPad c3": [],
                    "Newton MessagePad 2000": [],
                    "Palm IIIc": [],
                    "Palm IIIx": [],
                    "Palm IIIxe": [],
                    "Palm m 100": [],
                    "Palm m105": [],
                    "Palm m500": [],
                    "Palm Pilot Professional 3com": [],
                    "Palm TX": [],
                    "Palm V": [],
                    "Palm Vx": [],
                    "Palm Zire 31": [],
                    "Palm Zire 72v1": [],
                    "Sony Clie PEG-SL10": [],
                    "Sony Clie PEG-TG50": [],
                    "Tapwave T2907US Zodiac 2": [],
                    "Tungsten E": [],
                    "Tungsten T3": []
                },
                "CASIO E-A400 Electronic Dictionary": [],
                "CB Radio": [],
                "Chumby One": [],
                "Eventide ModFactor": [],
                "Eventide TimeFactor": [],
                "Yamaha DM1000": []
            },
            "Midland X-tra Talk Radio LXT118": [],
            "Numark TT1600": [],
            "Plantronics CS50 Headset": [],
            "Sony M-430 Microcassette-Corder": [],
            "Speakers": [],
            "TRS-80 Color Computer": []
        },
        "Household Item": {
            "Banana": [],
            "Ceramic Knife": [],
            "Compact Fluorescent Lightbulb": [],
            "Floor Lamp": [],
            "Fluorescent Light": [],
            "Incandescent Light": [],
            "LED Christmas Lights": [],
            "Mayan Hammock": [],
            "Orange": [],
            "Steel Knife": [],
            "Toilet": []
        },
        "Lawn and Garden": {
            "Lawn Mower": {
                "Craftsman Riding Mower": [],
                "Lawn Mower Craftsman ZTS 7500": [],
                "Self Propelled Mower - Troy Built 22\"": []
            }
        },
        "Tool": {
            "iOpener": [],
            "RIDGID R84015 X2": [],
            "Skil 88": [],
            "Toolmate 800W Jig Saw": []
        }
    },
    "Mac": {
        "Mac Desktops": {
            "Classic Mac": {
                "Apple IIc": [],
                "Apple Lisa": [],
                "Macintosh IIsi": []
            },
            "iMac": {
                "iMac G3": {
                    "iMac G3 EMC 1821": [],
                    "iMac G3 Model M4984": [],
                    "iMac G3 Model M5521": []
                },
                "iMac G4": {
                    "iMac G4 15\" 700 MHz EMC 1873": [],
                    "iMac G4 17 800 MHz EMC 1936": [],
                    "iMac G4 17\" 800MHz M8812LLA": [],
                    "iMac G4 17\" Model M9168LLA": []
                },
                "iMac G5": {
                    "iMac G5 17\" Model A1058": [],
                    "iMac G5 17\" Model A1144": [],
                    "iMac G5 20\" Model A1076": [],
                    "iMac G5 20\" Model A1145": []
                },
                "iMac Intel": {
                    "iMac Intel 17\"": [],
                    "iMac Intel 20\" EMC 2105 and 2118": [],
                    "iMac Intel 20\" EMC 2133 and 2210": [],
                    "iMac Intel 20\" EMC 2266": [],
                    "iMac Intel 21.5\" EMC 2308": [],
                    "iMac Intel 21.5\" EMC 2389": [],
                    "iMac Intel 21.5\" EMC 2428": [],
                    "iMac Intel 21.5\" EMC 2544": [],
                    "iMac Intel 24\" EMC 2111": [],
                    "iMac Intel 24\" EMC 2134 and 2211": [],
                    "iMac Intel 24\" EMC 2267": [],
                    "iMac Intel 27\" EMC 2309 and 2374": [],
                    "iMac Intel 27\" EMC 2390": [],
                    "iMac Intel 27\" EMC 2429": []
                }
            },
            "Mac Mini": {
                "dkfjalwefadfwefawfe": [],
                "Mac mini (PowerPC)": [],
                "Mac Mini Late 2012": [],
                "Mac Mini Mid 2010": [],
                "Mac Mini Mid 2011": [],
                "Mac Mini Model A1176": [],
                "Mac Mini Model A1283": []
            },
            "Power Mac": {
                "Power Mac G4 Cube": [],
                "Power Mac G4 M5183": [],
                "Power Mac G4 MDD": [],
                "Power Mac G4 Quicksilver": [],
                "Power Mac G5": [],
                "Power Mac G5 Late 2005": [],
                "Power Macintosh 8600(250)": [],
                "Power Macintosh G3 Blue and White": []
            },
            "Apple XServe": [],
            "eMac": [],
            "Mac Pro": []
        },
        "Mac Laptops": {
            "iBook": {
                "iBook G3": {
                    "iBook G3 12\"": [],
                    "iBook G3 14\"": [],
                    "iBook G3 Clamshell": []
                },
                "iBook G4": {
                    "iBook G4 12\" 1.33 GHz": [],
                    "iBook G4 12\" 800 MHz-1.2 GHz": [],
                    "iBook G4 14\" 1.42 GHz": [],
                    "iBook G4 14\" 933 MHz-1.33 GHz": []
                }
            },
            "MacBook": {
                "MacBook Core 2 Duo": [],
                "MacBook Core Duo": [],
                "MacBook Unibody Model A1278": [],
                "MacBook Unibody Model A1342": []
            },
            "MacBook Air": {
                "MacBook Air 11\"": {
                    "MacBook Air 11\" Late 2010": [],
                    "MacBook Air 11\" Mid 2011": [],
                    "MacBook Air 11\" Mid 2012": []
                },
                "MacBook Air 13\"": {
                    "MacBook Air 13\" Late 2010": [],
                    "MacBook Air 13\" Mid 2011": [],
                    "MacBook Air 13\" Mid 2012": [],
                    "MacBook Air Models A1237 and A1304": []
                }
            },
            "MacBook Pro": {
                "MacBook Pro 13\"": {
                    "MacBook Pro 13\" Retina Display Late 2012": [],
                    "MacBook Pro 13\" Unibody Early 2011": [],
                    "MacBook Pro 13\" Unibody Late 2011": [],
                    "MacBook Pro 13\" Unibody Mid 2009": [],
                    "MacBook Pro 13\" Unibody Mid 2010": [],
                    "MacBook Pro 13\" Unibody Mid 2012": []
                },
                "MacBook Pro 15\"": {
                    "MacBook Pro 15\" Core 2 Duo Model A1211": [],
                    "MacBook Pro 15\" Core 2 Duo Models A1226 and A1260": [],
                    "MacBook Pro 15\" Core Duo Model A1150": [],
                    "MacBook Pro 15\" Retina Display Mid 2012": [],
                    "MacBook Pro 15\" Unibody 2.53 GHz Mid 2009": [],
                    "MacBook Pro 15\" Unibody Early 2011": [],
                    "MacBook Pro 15\" Unibody Late 2008 and Early 2009": [],
                    "MacBook Pro 15\" Unibody Late 2011": [],
                    "MacBook Pro 15\" Unibody Mid 2009": [],
                    "MacBook Pro 15\" Unibody Mid 2010": [],
                    "MacBook Pro 15\" Unibody Mid 2012": []
                },
                "MacBook Pro 17\"": {
                    "MacBook Pro 17\" Models A1151 A1212 A1229 and A1261": [],
                    "MacBook Pro 17\" Unibody": [],
                    "MacBook Pro 17\" Unibody Early 2011": []
                }
            },
            "PowerBook": {
                "PowerBook 100 Series": {
                    "Macintosh PowerBook 165c": [],
                    "PowerBook 180c": [],
                    "PowerBook 190": []
                },
                "PowerBook 500 Series": {
                    "Apple Powerbook 520": []
                },
                "PowerBook 5300 Series": {
                    "Apple Powerbook 5300": [],
                    "Macintosh Powerbook 5300cs": [],
                    "PowerBook 5300c": []
                },
                "PowerBook Duo Series": {
                    "PowerBook Duo 230": []
                },
                "PowerBook G3 Series": {
                    "Apple PowerBook G3 400": [],
                    "PowerBook G3 Lombard": [],
                    "PowerBook G3 Pismo": [],
                    "PowerBook G3 Wallstreet": []
                },
                "PowerBook G4 Aluminum Series": {
                    "PowerBook G4 Aluminum 12\"": {
                        "PowerBook G4 Aluminum 12\" 1-1.5 GHz": [],
                        "PowerBook G4 Aluminum 12\" 867 MHz": []
                    },
                    "PowerBook G4 Aluminum 15\"": {
                        "PowerBook G4 Aluminum 15\" 1-1.5 GHz": [],
                        "PowerBook G4 Aluminum 15\" 1.5-1.67 GHz": [],
                        "PowerBook G4 Aluminum 15\" 1.67 GHz": []
                    },
                    "PowerBook G4 Aluminum 17\"": {
                        "PowerBook G4 Aluminum 17\" 1-1.67 GHz": [],
                        "PowerBook G4 Aluminum 17\" 1.67 GHz (High-Res)": []
                    }
                },
                "PowerBook G4 Titanium Series": {
                    "PowerBook G4 Titanium DVI": [],
                    "PowerBook G4 Titanium Mercury": [],
                    "PowerBook G4 Titanium Onyx": []
                },
                "Macintosh PowerBook 1400 Series": [],
                "PowerBook 3400 M3553": []
            }
        },
        "Twentieth Anniversary Mac": []
    },
    "Media Player": {
        "CD Player": {
            "Sony Walkman NW-E107": [],
            "Sony Walkman NWZ-E436F": [],
            "Tascam CD Player CD-01U": [],
            "Teac DC-D2831": []
        },
        "Media Player Accessory": {
            "Apple Earphones with Remote and Mic": [],
            "Apple EarPods": [],
            "iDog MP3 toy": [],
            "iHome iH27B": [],
            "iPod In-Ear Headphones": [],
            "Nextplay NP109CR": [],
            "Panasonic RP-HTX7": [],
            "Sennheiser RS120": []
        },
        "MP3 Player": {
            "iPod": {
                "iPod Nano": {
                    "iPod Nano 1st Generation": [],
                    "iPod Nano 2nd Generation": [],
                    "iPod Nano 3rd Generation": [],
                    "iPod Nano 4th Generation": [],
                    "iPod Nano 5th Generation": [],
                    "iPod Nano 6th Generation": [],
                    "iPod Nano 7th Generation": []
                },
                "iPod Original": {
                    "iPod 1st Generation": [],
                    "iPod 2nd Generation": [],
                    "iPod 3rd Generation": [],
                    "iPod 4th Generation or Photo": [],
                    "iPod 5th Generation (Video)": [],
                    "iPod Classic": []
                },
                "iPod Shuffle": {
                    "iPod Shuffle 1st Generation": [],
                    "iPod Shuffle 2nd Generation": [],
                    "iPod Shuffle 3rd Generation": [],
                    "iPod Shuffle 4th Generation": []
                },
                "iPod Touch": {
                    "iPod Touch 1st Generation": [],
                    "iPod Touch 2nd Generation": [],
                    "iPod Touch 3rd Generation": [],
                    "iPod Touch 4th Generation": [],
                    "iPod Touch 5th Generation": []
                },
                "iPod Mini": []
            },
            "Zune": {
                "Microsoft Zune 30 GB": [],
                "Microsoft Zune 80": [],
                "Microsoft Zune HD": [],
                "Zune Flash 2nd Generation": []
            },
            "Creative ZEN": [],
            "Dell DJ 2nd Generation": [],
            "Digital MP3 Player HDMP3 (128 MB)": [],
            "SAMSUNG YP-K3": [],
            "SanDisk Sansa C250": [],
            "Sansa Fuze": []
        },
        "Archos 605 WiFi": [],
        "Cirago M9030": [],
        "Creative NOMAD II Media Player": [],
        "Delphi XM2GO SA-10113": [],
        "Sansa e260R": [],
        "Sirius Stiletto 100": [],
        "Sony NW HD5": []
    },
    "Musical Instrument": {
        "A Guitar": [],
        "Akai MPK25": [],
        "Casio CTK-501 Digital Keyboard": [],
        "Epiphone SG Guitar": [],
        "Fender Frontman 15r": [],
        "Ibanez 5 String Bass Model SR405QM": [],
        "Shure SM58": [],
        "Squier Strat Guitar": []
    },
    "PC": {
        "Computer Hardware": {
            "Display": {
                "Acer AL1916": [],
                "Apple Cinema Display M8149": [],
                "Apple Cinema HD Display": [],
                "Apple LED Cinema Display": [],
                "Apple Studio Display M2454": [],
                "Apple Studio Display M7649": [],
                "Apple Thunderbolt Display": [],
                "LCD monitor": [],
                "Matrox TripleHead2Go": [],
                "Polaroid LCD-0700P": [],
                "Sceptre X9 Komodo VII": []
            },
            "Docking Station": {
                "OLPC XO Dock": [],
                "Palm Touchstone Charger": []
            },
            "External Storage": {
                "Apple Time Capsule": [],
                "Time Capsule": [],
                "Western Digital Essentials HD": [],
                "Western Digital My Passport External HD 500GB": []
            },
            "Keyboard": {
                "Apple Keyboard": [],
                "Apple Keyboard MB110": [],
                "Apple Wireless Keyboard": [],
                "Yamaha YPG-225": []
            },
            "Motherboard": {
                "XFX 680i LT SLI": []
            },
            "Mouse": {
                "Apple Mighty Mouse": [],
                "Logitech v470": [],
                "Magic Mouse": [],
                "Magic Trackpad": [],
                "Microsoft Wireless Laser Mouse 6000": []
            },
            "Networking Hardware": {
                "Router": {
                    "Apple AirPort Extreme 802.11n (4th Generation)": [],
                    "Linksys BEFSR41": [],
                    "Linksys WAP 11": [],
                    "Linksys WRT54GS v2": [],
                    "NETGEAR WGT624 v3": []
                },
                "56K modem": [],
                "Apple AirPort Express Base Station": [],
                "Apple AirPort Extreme Base Station Model A1034": [],
                "Linksys WAP54g": [],
                "Linksys WRT54G": [],
                "Netgear WGR614v9": []
            },
            "Optical Drive": {
                "APS Tech 101629": []
            },
            "Printer": {
                "Apple LaserWriter 16 600 PS": [],
                "Brother HL-5240 Laser Printer": [],
                "Brother MFC-240C All-In-One Printer": [],
                "Canon Bubblejet I80": [],
                "Canon Pixma MP480": [],
                "Dell Photo Printer 540": [],
                "Epson R2400 printer": [],
                "Epson Stylus Photo 1400": [],
                "Epson Stylus Photo 820": [],
                "HP Color LaserJet CP1215": [],
                "HP Deskjet 1055": [],
                "HP Deskjet 712c": [],
                "HP Deskjet 842C": [],
                "HP Deskjet F4480": [],
                "HP Officejet 4500 Wireless": [],
                "HP PhotoSmart 2575 All-in-One Printer": [],
                "HP Photosmart c3180": [],
                "HP Photosmart c4780": [],
                "HP Photosmart D110a": [],
                "HP Photosmart Plus": [],
                "HP Photosmart Premium": [],
                "HP Photosmart Premium Fax C309a": [],
                "HP PSC 2410 Photosmart All In One Printer": [],
                "Laser printer": [],
                "Lexmark Intuition S505": [],
                "Samsung ML2510": []
            },
            "Projector": {
                "BlackBerry Presenter": [],
                "InFocus LP435Z": [],
                "WowWee Cinemin Swivel": []
            },
            "Scanner": {
                "CanoScan LIDE 90": [],
                "Microtek ScanMaker 5900": []
            },
            "ATI Radeon X1900 XTX": [],
            "Computer Speakers": [],
            "Dell E193FPc": [],
            "Engage Wired Optical Mouse": [],
            "Graphics Card for PC": [],
            "Intel Socket 1366": [],
            "Iomega Z100S2": [],
            "Lite-On LightScribe SHM-165H6S": [],
            "Logitech MBJ58 Mouse": [],
            "Oculus Rift": []
        },
        "PC Desktop": {
            "Dell Desktop": {
                "Dell 4300S": [],
                "Dell 4500S": [],
                "Dell Dimension 4600": [],
                "Dell Inspiron 530": [],
                "Dell Inspiron 531s": [],
                "Dell Inspiron Zino HD": [],
                "Dell OptiPlex GX260": [],
                "Dell Optiplex SX280": []
            },
            "eMachines Desktop": {
                "eMachines 2220": []
            },
            "HP Desktop": {
                "HP Compaq dx2000MT": [],
                "HP Pavilion 700": [],
                "HP Z1": []
            },
            "Sony VAIO Desktop": {
                "Sony Vaio PCV-RZ14G": []
            }
        },
        "PC Laptop": {
            "Acer Laptop": {
                "Acer Aspire 3050": [],
                "Acer Aspire 4730": [],
                "Acer Aspire 5100": [],
                "Acer Aspire 8920g": [],
                "Acer Aspire One A0751h": [],
                "Acer Aspire One D150": [],
                "Acer Aspire One ZG5": [],
                "Acer Timeline 4810T": [],
                "Acer Travelmate 220": []
            },
            "Asus Laptop": {
                "ASUS Eee PC 1001PX": [],
                "Asus Eee PC 1005HA": [],
                "ASUS Eee PC 1018P": [],
                "Asus EEEPC 1215B": [],
                "Asus N61J": [],
                "Asus V6800V": [],
                "Asus Zenbook UX32VD": [],
                "Disney Netpal": []
            },
            "Compaq Laptop": {
                "Compaq Evo N1000v": [],
                "Compaq Mini 110": [],
                "Compaq Presario v2000": []
            },
            "Dell Laptop": {
                "Alienware M11x": [],
                "Alienware M11xR2": [],
                "Dell Adamo": [],
                "Dell Inspiron 1100": [],
                "Dell Inspiron 1150": [],
                "Dell Inspiron 1420": [],
                "Dell Inspiron 1500": [],
                "Dell Inspiron 1521": [],
                "Dell Inspiron 1525": [],
                "Dell Inspiron 1526": [],
                "Dell Inspiron 6000": [],
                "Dell Inspiron 600m": [],
                "Dell Inspiron 6400": [],
                "Dell Inspiron 8600": [],
                "Dell Inspiron 910": [],
                "Dell Inspiron 9100": [],
                "Dell Inspiron Duo": [],
                "Dell Inspiron E1705": [],
                "Dell Inspiron PP1150": [],
                "Dell Latitude CS": [],
                "Dell Latitude D520": [],
                "Dell Latitude D610": [],
                "Dell Latitude D620": [],
                "Dell Latitude E6400": [],
                "Dell Latitude E6500": [],
                "Dell Latitude X300": [],
                "Dell PP07L": [],
                "Dell Precision M20": [],
                "Dell Studio 15": [],
                "Dell XPS M1210": [],
                "Dell XPS M1530": []
            },
            "Fujitsu Laptop": {
                "Fujitsu LifeBook N3510": [],
                "Fujitsu LIFEBOOK P7010D": []
            },
            "Gateway Laptop": {
                "Gateway 600YG2": [],
                "Gateway MD2614u": [],
                "Gateway MT3707 Laptop": [],
                "Gateway SA1": []
            },
            "HP Laptop": {
                "HP EliteBook 8530w": [],
                "HP G60 LAPTOP": [],
                "HP G60-230US": [],
                "HP G60-535DX": [],
                "HP G71": [],
                "HP Pavilion dv1000": [],
                "HP Pavilion dv2000": [],
                "HP Pavilion dv2601tx": [],
                "HP Pavilion dv4t": [],
                "HP Pavilion dv5000": [],
                "HP Pavilion dv6000": [],
                "HP Pavilion dv9000": [],
                "HP Pavilion ZD7000": [],
                "HP Pavilion zd8000": []
            },
            "IBM Laptop": {
                "IBM ThinkPad 560z": [],
                "IBM ThinkPad A30": [],
                "IBM ThinkPad T30": [],
                "IBM ThinkPad T41": [],
                "IBM ThinkPad T42": [],
                "IBM Thinkpad T60": []
            },
            "Medion Laptop": {
                "Medion Akoya MD 96420": []
            },
            "OLPC": {
                "OLPC XO-1": []
            },
            "Panasonic Laptop": {
                "Panasonic Toughbook CF-29": []
            },
            "Samsung Laptop": {
                "Samsung Series 5 3G Chromebook": []
            },
            "Sony Laptop": {
                "Sony VAIO P": [],
                "Sony Vaio PCG-4K1L": [],
                "Sony VAIO PCG-6J2L": [],
                "Sony VAIO PCG-7A2L": [],
                "Sony VAIO PCG-91111M": [],
                "Sony VAIO PCG-933A": [],
                "Sony VAIO PCG-981L": [],
                "Sony VAIO PCG-F360": [],
                "Sony VAIO PCG-F420": [],
                "Sony VAIO VGN T140P": [],
                "Sony VAIO VGN-FE880E": [],
                "Sony VAIO VGN-FW 590": [],
                "Sony VAIO VGN-FZ290": [],
                "Sony VAIO VGN-S260": [],
                "Sony VAIO VGN-UX27GN": [],
                "Sony VAIO VPC-EB33FM": []
            },
            "Toshiba Laptop": {
                "Toshiba Equium A210": [],
                "Toshiba Satellite A75-S226": [],
                "Toshiba Satellite E105-S1602": [],
                "Toshiba Satellite L300 Laptop": [],
                "Toshiba Satellite L305-S5875": [],
                "Toshiba Satellite L655D-S5095": [],
                "Toshiba Satellite M305D-S4829": [],
                "Toshiba Satellite M45": [],
                "Toshiba Satellite M55-S135": [],
                "Toshiba Satellite U405D-S2902": [],
                "Toshiba Tecra M3": []
            },
            "Averatec 3200 Laptop": [],
            "ThinkPad W500": []
        },
        "PC Netbook": {
            "HP Netbook": {
                "HP Mini 1000": [],
                "HP Mini 210": [],
                "HP Mini 210-2070NR": [],
                "HP Mini 311": [],
                "HP Mini 311 1000NR": []
            },
            "Asus Eee PC 900 Laptop": []
        }
    },
    "Phone": {
        "Asus Phone": {
            "Garmin - Asus Nuvifone G60": []
        },
        "Audiovox Phone": {
            "Audiovox CDM-8900": [],
            "Audiovox CDM-8910": []
        },
        "BlackBerry Phone": {
            "BlackBerry 7100g": [],
            "BlackBerry 7105t": [],
            "BlackBerry 7130e": [],
            "BlackBerry 7290": [],
            "BlackBerry 7510": [],
            "BlackBerry 7520": [],
            "BlackBerry 8700c": [],
            "BlackBerry 8703e": [],
            "BlackBerry 8830": [],
            "Blackberry Bold 9000": [],
            "Blackberry Bold 9650": [],
            "BlackBerry Bold 9700": [],
            "BlackBerry Curve 8310": [],
            "Blackberry Curve 8320": [],
            "Blackberry Curve 8330": [],
            "BlackBerry Curve 8520": [],
            "BlackBerry Curve 8530": [],
            "BlackBerry Curve 8900": [],
            "BlackBerry Pearl 8100": [],
            "BlackBerry Storm": [],
            "BlackBerry Tour 9630": [],
            "BlackBerry World Edition 8830": [],
            "BlackBerry Z10": []
        },
        "HTC Phone": {
            "HTC Aria": [],
            "HTC Desire": [],
            "HTC Desire HD": [],
            "HTC Droid Incredible": [],
            "HTC Evo 3D": [],
            "HTC Evo 4G": [],
            "HTC Evo 4G LTE": [],
            "HTC Excalibur": [],
            "HTC Fuze": [],
            "HTC HD2 PB81120": [],
            "HTC HD7": [],
            "HTC Hero 200": [],
            "HTC Magic": [],
            "HTC Maple 100": [],
            "HTC myTouch 3G": [],
            "HTC One": [],
            "HTC SMT 6175": [],
            "HTC Surround": [],
            "HTC Thunderbolt": [],
            "HTC Touch": [],
            "HTC Touch Pro 2": [],
            "HTC Touch Pro CDMA": [],
            "HTC Touch Pro CDMA Verizon": [],
            "HTC TouchPro MP6950": [],
            "HTC Warhawk": [],
            "HTC Wizard 100": [],
            "HTC Wizard 200": [],
            "Nexus One": [],
            "T-Mobile G1": [],
            "T-Mobile G2": [],
            "T-Mobile SDA (HTC Tornado)": []
        },
        "Huawei Phone": {
            "Huawei u8150": []
        },
        "iPhone": {
            "iPhone 1st Generation": [],
            "iPhone 3G": [],
            "iPhone 3GS": [],
            "iPhone 4": [],
            "iPhone 4 Verizon": [],
            "iPhone 4S": [],
            "iPhone 5": []
        },
        "Kyocera Phone": {
            "KDDI Kyocera A5521K": [],
            "Kyocera Opal S14": [],
            "Kyocera Oystr": []
        },
        "LG Phone": {
            "LG 1010": [],
            "LG CG180": [],
            "LG Chocolate": [],
            "LG Chocolate Touch VX-8575": [],
            "LG Dare": [],
            "LG EnV VX9900": [],
            "LG env2 vx9100": [],
            "LG GT505": [],
            "LG kg 195": [],
            "LG KP100": [],
            "LG KP500 Cookie": [],
            "LG L1200": [],
            "LG Lotus (LX600)": [],
            "LG LX150": [],
            "LG LX160": [],
            "LG Muziq LX570": [],
            "LG Rumor (LX260)": [],
            "LG TP 1100": [],
            "LG Versa": [],
            "LG Voyager": [],
            "LG Voyager (VX10000)": [],
            "LG Voyager VX10000": [],
            "LG VX3100": [],
            "LG VX3200": [],
            "LG VX4400": [],
            "LG VX4500": [],
            "LG VX5200": [],
            "LG VX5400": [],
            "LG VX5500": [],
            "LG VX6000": [],
            "LG VX6100": [],
            "LG VX7000": [],
            "LG VX8550": [],
            "LG VX8700": [],
            "LG VX9800": [],
            "LG Xenon": [],
            "Nexus 4": []
        },
        "Motorola Phone": {
            "Motorola 120c": [],
            "Motorola Atrix 4G": [],
            "Motorola C139 Phone": [],
            "Motorola C168": [],
            "Motorola C290": [],
            "Motorola California Mobile Phone": [],
            "Motorola Clutch i465": [],
            "Motorola Droid": [],
            "Motorola Droid 2": [],
            "Motorola Droid 3": [],
            "Motorola Droid 4": [],
            "Motorola Droid Bionic": [],
            "Motorola Droid RAZR": [],
            "Motorola Droid RAZR Maxx": [],
            "Motorola Droid X (MB810)": [],
            "Motorola E815": [],
            "Motorola Flipside": [],
            "Motorola i265": [],
            "Motorola i450 Boost Mobile": [],
            "Motorola i710": [],
            "Motorola i850": [],
            "Motorola Krzr K1m": [],
            "Motorola Moto Q": [],
            "Motorola MOTO W755 Cell Phone": [],
            "Motorola Q Global": [],
            "Motorola Razr V3c": [],
            "Motorola RIZR Z3": [],
            "Motorola SLVR L7": [],
            "Motorola V180": [],
            "Motorola V188": [],
            "Motorola V276": [],
            "Motorola V325": [],
            "Motorola V3i": [],
            "Motorola V551": [],
            "Motorola V557": [],
            "Motorola V60c": [],
            "Motorola V60i": [],
            "Motorola V60s": [],
            "Motorola V710": [],
            "Motorola W385": [],
            "Motorola W490": []
        },
        "Nokia Phone": {
            "Nokia 1110": [],
            "Nokia 2115i": [],
            "Nokia 2128i": [],
            "Nokia 2366i": [],
            "Nokia 2610": [],
            "Nokia 2630b": [],
            "Nokia 3300B": [],
            "Nokia 3360": [],
            "Nokia 3395": [],
            "Nokia 3560": [],
            "Nokia 5130 XpressMusic": [],
            "Nokia 5310b XpressMusic": [],
            "Nokia 6010": [],
            "Nokia 6030": [],
            "Nokia 6085h": [],
            "Nokia 6086": [],
            "Nokia 6102i": [],
            "Nokia 6133": [],
            "Nokia 6230b": [],
            "Nokia 6236i": [],
            "Nokia 6300": [],
            "Nokia 6310i": [],
            "Nokia 6560": [],
            "Nokia 6590i": [],
            "Nokia 6760 slide": [],
            "Nokia 8260": [],
            "Nokia 8265 Cell Phone": [],
            "Nokia 8290": [],
            "Nokia C5-03": [],
            "Nokia E61i": [],
            "Nokia E62": [],
            "Nokia E63": [],
            "Nokia E71": [],
            "Nokia E71x": [],
            "Nokia E72": [],
            "Nokia E90": [],
            "Nokia N70": [],
            "Nokia N73": [],
            "Nokia N8": [],
            "Nokia N800": [],
            "Nokia N9": [],
            "Nokia N900": [],
            "Nokia N95 ": [],
            "Nokia N95 8GB": [],
            "Nokia Phone 2690": []
        },
        "Palm Phone": {
            "Palm Centro": [],
            "Palm Pre": [],
            "Palm Treo 600": [],
            "Palm Treo 650": [],
            "Palm Treo 680": [],
            "Palm Treo 700w": [],
            "Palm Treo 755p": [],
            "PalmOne Zire 72": []
        },
        "Panasonic Phone": {
            "Panasonic EB TX320ASW": [],
            "Panasonic GU87": []
        },
        "Samsung Phone": {
            "Nexus S": [],
            "Samsung Ace SPH-i325": [],
            "Samsung Alias 2": [],
            "Samsung BlackJack II": [],
            "Samsung Blackjack SGH-i607": [],
            "Samsung Brightside": [],
            "Samsung Captivate": [],
            "Samsung Droid Charge": [],
            "Samsung Epic 4G": [],
            "Samsung Epic 4G Touch": [],
            "Samsung Epix": [],
            "Samsung Eternity": [],
            "Samsung Galaxy Nexus": [],
            "Samsung Galaxy S 4G": [],
            "Samsung Galaxy S II": [],
            "Samsung Galaxy S III": [],
            "Samsung Galaxy S Vibrant": [],
            "Samsung Galaxy S4": [],
            "Samsung Glyde": [],
            "Samsung GT-C3300K champ": [],
            "Samsung GT-E2120": [],
            "Samsung Impression": [],
            "Samsung Instinct": [],
            "Samsung Intercept": [],
            "Samsung Jack": [],
            "Samsung Juke": [],
            "Samsung Propel": [],
            "Samsung Rant": [],
            "Samsung Rogue SCH-u960": [],
            "Samsung SCH-3500": [],
            "Samsung SCH-8500": [],
            "Samsung SCH-A310": [],
            "Samsung SCH-A670": [],
            "Samsung SCH-A890": [],
            "Samsung SCH-A950": [],
            "Samsung SCH-U340": [],
            "Samsung SGH A707": [],
            "Samsung SGH-A237": [],
            "Samsung SGH-C417": [],
            "Samsung SGH-E317": [],
            "Samsung SGH-E880": [],
            "Samsung SGH-M620": [],
            "Samsung SGH-X105": [],
            "Samsung SGH-X495": [],
            "Samsung SPH-A500": [],
            "Samsung SPH-A660": [],
            "Samsung SPH-A760": [],
            "Samsung Star": []
        },
        "Sharp Phone": {
            "Microsoft Kin Two": [],
            "Sharp FX": []
        },
        "Sidekick Phone": {
            "Sidekick II": []
        },
        "Sony Ericsson Phone": {
            "Sony Ericsson  Vivaz (U5)": [],
            "Sony Ericsson 760a": [],
            "Sony Ericsson J22Oi": [],
            "Sony Ericsson K750i": [],
            "Sony Ericsson K810i": [],
            "Sony Ericsson s710a": [],
            "Sony Ericsson T68i": [],
            "Sony Ericsson TM506": [],
            "Sony Ericsson W200i": [],
            "Sony Ericsson W350a": [],
            "Sony Ericsson W518a": [],
            "Sony Ericsson W580i": [],
            "Sony Ericsson w600i": [],
            "Sony Ericsson W810I": [],
            "Sony Ericsson XPERIA X1": [],
            "Sony Ericsson Xperia X10": [],
            "Sony Ericsson Xperia X10 Mini E10i": [],
            "Sony Ericsson z300": [],
            "Sony Ericsson Z500a": [],
            "Sony W910i": [],
            "Sony Xperia Play": [],
            "W810i": []
        },
        "Toshiba Phone": {
            "Toshiba A1304T": []
        },
        "UTStarcom Phone": {
            "UTStarcom CDM8945vw": [],
            "Verizon Wireless CDM 7075": []
        },
        "General Electric Telephone 2-9710A": []
    },
    "Skills": {
        "Soldering": {
            "Through-Hole Soldering": []
        }
    },
    "Sporting Goods": {
        "Alpine Skis": [],
        "SG 552-1 Commando": [],
        "Skateboards": [],
        "SolaDyne LED Lantern": [],
        "Zeal Optics iON": []
    },
    "Tablet": {
        "Dell Tablet": {
            "Dell Streak": [],
            "Dell XPS 10": []
        },
        "HP Tablet": {
            "HP TouchPad": []
        },
        "iPad": {
            "iPad 2 CDMA": [],
            "iPad 2 GSM": [],
            "iPad 2 Smart Cover": [],
            "iPad 2 Wi-Fi EMC 2415": [],
            "iPad 2 Wi-Fi EMC 2560": [],
            "iPad 3 4G": [],
            "iPad 3 Wi-Fi": [],
            "iPad 3G": [],
            "iPad 4 CDMA": [],
            "iPad 4 GSM": [],
            "iPad 4 Wi-Fi": [],
            "iPad Mini": [],
            "iPad Mini CDMA": [],
            "iPad Wi-Fi": []
        },
        "Kindle Tablet": {
            "Kindle 2": [],
            "Kindle DX": [],
            "Kindle Fire": [],
            "Kindle Fire HD": [],
            "Kindle Fire HD 8.9": [],
            "Kindle Fire HD 8.9\"": [],
            "Kindle First Generation": [],
            "Kindle Paperwhite": []
        },
        "Motorola Tablet": {
            "Motorola Xoom": []
        },
        "RIM Tablet": {
            "BlackBerry PlayBook": []
        },
        "Samsung Tablet": {
            "Samsung E60 eReader": [],
            "Samsung Galaxy Note 10.1": [],
            "Samsung Galaxy Tab": [],
            "Samsung Galaxy Tab 2 7.0": []
        },
        "Microsoft Surface": [],
        "Microsoft Surface Pro": [],
        "Motion Computing LE1600": [],
        "Nexus 10": [],
        "Nexus 7": [],
        "Nook Simple Touch with GlowLight": [],
        "Nook Tablet": []
    },
    "Toy": {
        "ArduCopter": [],
        "Beanie Baby": [],
        "Big Trak": [],
        "Big Wheel": [],
        "Cabbage Patch Kid": [],
        "Care Bear": [],
        "Easy-Bake Oven": [],
        "Etch A Sketch": [],
        "Furby": [],
        "Inline Skates": [],
        "Jack-In-The-Box": [],
        "Kite": [],
        "Lionel Train": [],
        "Lite-Brite": [],
        "Mr. Potato Head": [],
        "My Little Pony": [],
        "Nerf Blaster": [],
        "Nerf N-Strike Maverick": [],
        "Parrot AR.Drone": [],
        "Pet Rock": [],
        "Pleo": [],
        "Pogo Stick": [],
        "Radio Flyer Wagon": [],
        "Raggedy Ann": [],
        "Razor Scooter": [],
        "RCX 1.0": [],
        "Red Ryder BB Gun": [],
        "Rubik's Cube": [],
        "Skateboard": [],
        "Slinky": [],
        "Speak And Spell": [],
        "Tamagotchi": [],
        "Teddy Ruxpin": [],
        "Tonka Truck": [],
        "TRON Legacy Identity Disk": [],
        "View-Master": [],
        "Water Gun": [],
        "Wooden Toy": [],
        "Yo-Yo": []
    },
    "Vehicle": {
        "Aircraft Part": {
            "Bendix Magneto": []
        },
        "Bicycle": {
            "Mountain Bike": {
                "Specialized Expedition": []
            },
            "Cruiser Bike": [],
            "Giant Reign 2": [],
            "Raleigh M20 Mountain Bike": [],
            "Road Bike": [],
            "Trek 820": []
        },
        "Motorcycle": {
            "1977 Columbia Commuter": [],
            "1987-1993 Kawasaki Ninja 500": [],
            "1994-2009 Kawasaki Ninja 500": [],
            "1999-2002 Suzuki SV650": [],
            "2004-2009 Yamaha Vino 125": [],
            "49 CC Gas Scooter": [],
            "Harley-Davidson Sportster Evolution": [],
            "Piaggio X9 500": [],
            "Suzuki FA50 Moped": [],
            "Vespa Large Frame": []
        },
        "Tractor": {
            "John Deere 870": []
        },
        "Razor A": []
    }
}
```
```

### GET /categories/{categoryname}

Returns a comprehensive list of attributes about a category, including the full text of the main category page and a list of all guides. The category name must be URL encoded.

#### Query Parameters

type — Optional — *string*
:   Possible values: JSON or XML. The XML format differs somewhat from the JSON representation. Both encapsulate the same data, but JSON is optimized for web use while XML is similar to [oManual format](http://oManual.com). Defaults to JSON.

#### Response

```
Status: 200 OK
```

```
```
{
    "ancestors": [
        "MacBook",
        "Mac Laptop",
        "Mac",
        "Root"
    ],
    "children": [],
    "contents_raw": "[title|MacBook Unibody Model A1278 Repair]\n\n[summary]2.0 or 2.4 GHz Core 2 Duo processor[\/summary]\n\n[summary_image|9157]\n\n[info | device\n|introduced_date = 10\/14\/2008\n]\n\n== Troubleshooting ==\n\nTrack down a number of hardware problems using the [[MacBook Unibody Model A1278 Troubleshooting|MacBook Unibody Model A1278 Troubleshooting Guide]].\n\n== Upgrades ==\n\nThere are a number of components in the MacBook Unibody that can be cost effectively upgraded.\n\n* '''Memory:''' The MacBook Unibody comes with [product|IF111-030|2 GB] RAM standard. If your MacBook is still running with only the stock RAM, upgrading will provide a dramatic performance boost. [guide|757|Upgrading] to the maximum of 8 GB ( One [product|IF111-036|4 GB] stick and one [product|IF111-036|4 GB] stick) can be done very easily.\n* '''Hard Drive:''' 160 or 250 GB hard drives came standard with the MacBook Unibody. You can [guide|816|upgrade] the drive up to [product|IF107-099|750 GB].\n* '''Battery:''' Replacing the battery no longer requires a coin or a flat-edge tool to release the battery latch, which can be opened with a finger. The [product|IF160-005|battery] can be [guide|754|replaced] in less than 30 seconds.\n\n== Identification and Background ==\n\nIt updated the look of the MacBook laptop line by mimicking the look of the more expensive, aluminum-cased MacBook Pro. Apple released the new design on October 14, 2008, about two and a half years after the MacBook line was introduced.\n\nSignificant changes to the MacBook line occurred with the introduction of the MacBook Unibody. A new Nvidia chipset and GeForce 9400M graphics provided much faster video processing capability. The polycarbonate MacBook's mini-DVI port was replaced with Mini DisplayPort. Apple also switched to LED-backlit LCDs to the MacBook Unibody. An innovative glass trackpad replaced the stock trackpad and enabled the tracking area itself to function as a mouse button. Apple also removed the FireWire 400 port, unfortunately eliminating the useful Target Disk Mode feature. Target Disk Mode allowed you to mount the laptop as an external drive in another computer, and was extremely useful for troubleshooting older MacBooks. There is no equivalent technique with the MacBook Unibody.\n\nThe MacBook Unibody is clearly differentiated from other MacBooks by its aluminum case. However, it does resemble its larger siblings, the [[Topic:MacBook Pro 15\" Unibody|MacBook Pro 15\" Unibody]] and the [[Topic:MacBook Pro 17\" Unibody|MacBook Pro 17\" Unibody]]. You can find out for sure whether you have the MacBook or MacBook Pro by looking at the writing below your laptop's screen.\n\nUse the [link|\/info\/ID-your-Mac|laptop identification system] to help you identify your machine. MacBooks tend to look very similar, and it's important to know which machine you have before ordering any replacement parts.\n\n== Additional Information ==\n\n* [[Troubleshoot|iFixit: List of Troubleshooting Guides]]\n* [[Mac OS X HD Reinstallation Tips|iFixit: Mac OS X HD Reinstallation Tips]]\n* [[DIY Laptop Upgrades|iFixit: DIY Laptop Upgrades]]\n* [http:\/\/en.wikipedia.org\/wiki\/MacBook|Wikipedia: MacBook]\n* [http:\/\/mactracker.dreamhosters.com\/|Mactracker: Application with Apple Product Specs]\n* [http:\/\/www.everymac.com\/|EveryMac: Online Apple Product Specs]\n* [http:\/\/www.ifixit.com\/blog\/2008\/10\/we-took-apart-the-macbook-unibody\/|iFixit Blog: MacBook Unibody Model A1278 Teardown]\n* [http:\/\/www.ifixit.com\/blog\/2009\/03\/macbook-unibody-backlit-keyboard-upgrade\/|iFixit Blog: MacBook Unibody Backlit Keyboard Upgrade]",
    "contents_rendered": "<h2 id=\"Section_Troubleshooting\"><span class=\"editLink headerLink\"><a href=\"#edit\" rel=\"nofollow\" data-offset=\"1\" class=\"editSectionLink muted\">Edit<\/a><\/span>Troubleshooting<a class=\"anchor\" href=\"#Section_Troubleshooting\" title=\"Link to this section\">&nbsp;&para;&nbsp;<\/a><\/h2>\n\n<p>Track down a number of hardware problems using the <a href=\"\/Wiki\/MacBook_Unibody_Model_A1278_Troubleshooting\">MacBook Unibody Model A1278 Troubleshooting Guide<\/a>.<\/p>\n\n<h2 id=\"Section_Upgrades\"><span class=\"editLink headerLink\"><a href=\"#edit\" rel=\"nofollow\" data-offset=\"2\" class=\"editSectionLink muted\">Edit<\/a><\/span>Upgrades<a class=\"anchor\" href=\"#Section_Upgrades\" title=\"Link to this section\">&nbsp;&para;&nbsp;<\/a><\/h2>\n\n<p>There are a number of components in the MacBook Unibody that can be cost effectively upgraded.<\/p>\n\n<ul><li><strong>Memory:<\/strong> The MacBook Unibody comes with <a href=\"\/Apple-Parts\/PC3-8500-1-GB-RAM-Chip\/IF111-030?utm_source=ifixit_guide&amp;utm_medium=wiki_text&amp;utm_term=111030&amp;utm_content=product_link\">2 GB<\/a> RAM standard. If your MacBook is still running with only the stock RAM, upgrading will provide a dramatic performance boost. <a href=\"\/Guide\/Installing+MacBook+Unibody+Model+A1278+RAM\/757\">Upgrading<\/a> to the maximum of 8 GB ( One <a href=\"\/Apple-Parts\/PC3-8500-4-GB-RAM-Chip\/IF111-036?utm_source=ifixit_guide&amp;utm_medium=wiki_text&amp;utm_term=111036&amp;utm_content=product_link\">4 GB<\/a> stick and one <a href=\"\/Apple-Parts\/PC3-8500-4-GB-RAM-Chip\/IF111-036?utm_source=ifixit_guide&amp;utm_medium=wiki_text&amp;utm_term=111036&amp;utm_content=product_link\">4 GB<\/a> stick) can be done very easily.<\/li><li><strong>Hard Drive:<\/strong> 160 or 250 GB hard drives came standard with the MacBook Unibody. You can <a href=\"\/Guide\/MacBook+Unibody+Model+A1278+Hard+Drive+Replacement\/816\">upgrade<\/a> the drive up to <a href=\"\/Apple-Parts\/750-GB-7200-RPM-Seagate-SATA-Hard-Drive-New\/IF107-099?utm_source=ifixit_guide&amp;utm_medium=wiki_text&amp;utm_term=107099&amp;utm_content=product_link\">750 GB<\/a>.<\/li><li><strong>Battery:<\/strong> Replacing the battery no longer requires a coin or a flat-edge tool to release the battery latch, which can be opened with a finger. The <a href=\"\/MacBook-Parts\/MacBook-Unibody-Model-No-A1278-Battery\/IF160-005?utm_source=ifixit_guide&amp;utm_medium=wiki_text&amp;utm_term=160005&amp;utm_content=product_link\">battery<\/a> can be <a href=\"\/Guide\/Installing+MacBook+Unibody+Model+A1278+Battery\/754\">replaced<\/a> in less than 30 seconds.<\/li><\/ul>\n\n<h2 id=\"Section_Identification_and_Background\"><span class=\"editLink headerLink\"><a href=\"#edit\" rel=\"nofollow\" data-offset=\"3\" class=\"editSectionLink muted\">Edit<\/a><\/span>Identification and Background<a class=\"anchor\" href=\"#Section_Identification_and_Background\" title=\"Link to this section\">&nbsp;&para;&nbsp;<\/a><\/h2>\n\n<p>It updated the look of the MacBook laptop line by mimicking the look of the more expensive, aluminum-cased MacBook Pro. Apple released the new design on October 14, 2008, about two and a half years after the MacBook line was introduced.<\/p>\n\n<p>Significant changes to the MacBook line occurred with the introduction of the MacBook Unibody. A new Nvidia chipset and GeForce 9400M graphics provided much faster video processing capability. The polycarbonate MacBook's mini-DVI port was replaced with Mini DisplayPort. Apple also switched to LED-backlit LCDs to the MacBook Unibody. An innovative glass trackpad replaced the stock trackpad and enabled the tracking area itself to function as a mouse button. Apple also removed the FireWire 400 port, unfortunately eliminating the useful Target Disk Mode feature. Target Disk Mode allowed you to mount the laptop as an external drive in another computer, and was extremely useful for troubleshooting older MacBooks. There is no equivalent technique with the MacBook Unibody.<\/p>\n\n<p>The MacBook Unibody is clearly differentiated from other MacBooks by its aluminum case. However, it does resemble its larger siblings, the <a href=\"\/Topic\/MacBook_Pro_15%22_Unibody\">MacBook Pro 15&quot; Unibody<\/a> and the <a href=\"\/Topic\/MacBook_Pro_17%22_Unibody\">MacBook Pro 17&quot; Unibody<\/a>. You can find out for sure whether you have the MacBook or MacBook Pro by looking at the writing below your laptop's screen.<\/p>\n\n<p>Use the <a href=\"\/info\/ID-your-Mac\">laptop identification system<\/a> to help you identify your machine. MacBooks tend to look very similar, and it's important to know which machine you have before ordering any replacement parts.<\/p>\n\n<h2 id=\"Section_Additional_Information\"><span class=\"editLink headerLink\"><a href=\"#edit\" rel=\"nofollow\" data-offset=\"4\" class=\"editSectionLink muted\">Edit<\/a><\/span>Additional Information<a class=\"anchor\" href=\"#Section_Additional_Information\" title=\"Link to this section\">&nbsp;&para;&nbsp;<\/a><\/h2>\n\n<ul><li><a href=\"\/Wiki\/Troubleshoot\">iFixit: List of Troubleshooting Guides<\/a><\/li><li><a href=\"\/Wiki\/Mac_OS_X_HD_Reinstallation_Tips\">iFixit: Mac OS X HD Reinstallation Tips<\/a><\/li><li><a href=\"\/Wiki\/DIY_Laptop_Upgrades\">iFixit: DIY Laptop Upgrades<\/a><\/li><li><a href=\"http:\/\/en.wikipedia.org\/wiki\/MacBook\">Wikipedia: MacBook<\/a><\/li><li><a href=\"http:\/\/mactracker.dreamhosters.com\/\" rel=\"nofollow\">Mactracker: Application with Apple Product Specs<\/a><\/li><li><a href=\"http:\/\/www.everymac.com\/\" rel=\"nofollow\">EveryMac: Online Apple Product Specs<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2008\/10\/we-took-apart-the-macbook-unibody\/\" rel=\"nofollow\">iFixit Blog: MacBook Unibody Model A1278 Teardown<\/a><\/li><li><a href=\"http:\/\/www.ifixit.com\/blog\/2009\/03\/macbook-unibody-backlit-keyboard-upgrade\/\" rel=\"nofollow\">iFixit Blog: MacBook Unibody Backlit Keyboard Upgrade<\/a><\/li><\/ul>",
    "description": "2.0 or 2.4 GHz Core 2 Duo processor",
    "display_title": "MacBook Unibody Model A1278 Repair",
    "flags": [],
    "guides": [
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 589,
            "image": {
                "id": 3203,
                "large": "https:\/\/www.ifixit.com\/igi\/V1nTFJcctGxIq1Ia.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/V1nTFJcctGxIq1Ia.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/V1nTFJcctGxIq1Ia.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/V1nTFJcctGxIq1Ia",
                "standard": "https:\/\/www.ifixit.com\/igi\/V1nTFJcctGxIq1Ia.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/V1nTFJcctGxIq1Ia.thumbnail"
            },
            "locale": "en",
            "modified_date": 1295983682.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 4714,
            "subject": "",
            "title": "MacBook Unibody Model A1278 Teardown",
            "type": "teardown",
            "url": "http:\/\/www.ifixit.com\/Teardown\/MacBook+Unibody+Model+A1278+Teardown\/589",
            "userid": 4,
            "username": "Luke Soules"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 771,
            "image": {
                "id": 53945,
                "large": "https:\/\/www.ifixit.com\/igi\/wKgD5y4cWcQhrrke.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/wKgD5y4cWcQhrrke.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/wKgD5y4cWcQhrrke.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/wKgD5y4cWcQhrrke",
                "standard": "https:\/\/www.ifixit.com\/igi\/wKgD5y4cWcQhrrke.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/wKgD5y4cWcQhrrke.thumbnail"
            },
            "locale": "en",
            "modified_date": 1335216339.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 93422,
            "subject": "Access Door",
            "title": "Installing MacBook Unibody Model A1278 Access Door",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Access+Door\/771",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 8987,
            "image": {
                "id": 164125,
                "large": "https:\/\/www.ifixit.com\/igi\/MPclT4MEhSKm1rLd.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/MPclT4MEhSKm1rLd.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/MPclT4MEhSKm1rLd.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/MPclT4MEhSKm1rLd",
                "standard": "https:\/\/www.ifixit.com\/igi\/MPclT4MEhSKm1rLd.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/MPclT4MEhSKm1rLd.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338323325.53,
            "prereq_modified_date": 1350067876.53,
            "public": true,
            "revisionid": 99364,
            "subject": "AirPort Card",
            "title": "Installing MacBook Unibody Model A1278 AirPort Card",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+AirPort+Card\/8987",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 754,
            "image": {
                "id": 7925,
                "large": "https:\/\/www.ifixit.com\/igi\/WkwQip2DfR1iJLMX.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/WkwQip2DfR1iJLMX.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/WkwQip2DfR1iJLMX.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/WkwQip2DfR1iJLMX",
                "standard": "https:\/\/www.ifixit.com\/igi\/WkwQip2DfR1iJLMX.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/WkwQip2DfR1iJLMX.thumbnail"
            },
            "locale": "en",
            "modified_date": 1253855712.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 4871,
            "subject": "Battery",
            "title": "Installing MacBook Unibody Model A1278 Battery",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Battery\/754",
            "userid": 19,
            "username": "Andrew Bookholt"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 762,
            "image": {
                "id": 53946,
                "large": "https:\/\/www.ifixit.com\/igi\/jUPQ1FENAtBHffUO.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/jUPQ1FENAtBHffUO.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/jUPQ1FENAtBHffUO.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/jUPQ1FENAtBHffUO",
                "standard": "https:\/\/www.ifixit.com\/igi\/jUPQ1FENAtBHffUO.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/jUPQ1FENAtBHffUO.thumbnail"
            },
            "locale": "en",
            "modified_date": 1275094998.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 33658,
            "subject": "Battery Connector",
            "title": "Installing MacBook Unibody Model A1278 Battery Connector",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Battery+Connector\/762",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 8986,
            "image": {
                "id": 163117,
                "large": "https:\/\/www.ifixit.com\/igi\/Zekd1cUEGm5Cv15Q.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/Zekd1cUEGm5Cv15Q.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/Zekd1cUEGm5Cv15Q.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/Zekd1cUEGm5Cv15Q",
                "standard": "https:\/\/www.ifixit.com\/igi\/Zekd1cUEGm5Cv15Q.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/Zekd1cUEGm5Cv15Q.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338325446.53,
            "prereq_modified_date": 1338329432.53,
            "public": true,
            "revisionid": 99372,
            "subject": "Bluetooth Board",
            "title": "Installing MacBook Unibody Model A1278 Bluetooth Board",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Bluetooth+Board\/8986",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 9092,
            "image": {
                "id": 165893,
                "large": "https:\/\/www.ifixit.com\/igi\/oQQAstHM6QsuK5xR.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/oQQAstHM6QsuK5xR.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/oQQAstHM6QsuK5xR.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/oQQAstHM6QsuK5xR",
                "standard": "https:\/\/www.ifixit.com\/igi\/oQQAstHM6QsuK5xR.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/oQQAstHM6QsuK5xR.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338329477.53,
            "prereq_modified_date": 1338329432.53,
            "public": true,
            "revisionid": 99386,
            "subject": "Camera Board",
            "title": "Installing MacBook Unibody Model A1278 Camera Board",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Camera+Board\/9092",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 768,
            "image": {
                "id": 8734,
                "large": "https:\/\/www.ifixit.com\/igi\/mOI2xQ3VMuwBnxMk.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/mOI2xQ3VMuwBnxMk.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/mOI2xQ3VMuwBnxMk.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/mOI2xQ3VMuwBnxMk",
                "standard": "https:\/\/www.ifixit.com\/igi\/mOI2xQ3VMuwBnxMk.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/mOI2xQ3VMuwBnxMk.thumbnail"
            },
            "locale": "en",
            "modified_date": 1299719058.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 59201,
            "subject": "DC-In Board",
            "title": "Installing MacBook Unibody Model A1278 DC-In Board",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+DC-In+Board\/768",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 781,
            "image": {
                "id": 53948,
                "large": "https:\/\/www.ifixit.com\/igi\/xApGTopkULMQ1jax.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/xApGTopkULMQ1jax.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/xApGTopkULMQ1jax.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/xApGTopkULMQ1jax",
                "standard": "https:\/\/www.ifixit.com\/igi\/xApGTopkULMQ1jax.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/xApGTopkULMQ1jax.thumbnail"
            },
            "locale": "en",
            "modified_date": 1328734040.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 33659,
            "subject": "Display Assembly",
            "title": "Installing MacBook Unibody Model A1278 Display Assembly",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Display+Assembly\/781",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 8515,
            "image": {
                "id": 157489,
                "large": "https:\/\/www.ifixit.com\/igi\/HnbcCsDJfVkIe16M.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/HnbcCsDJfVkIe16M.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/HnbcCsDJfVkIe16M.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/HnbcCsDJfVkIe16M",
                "standard": "https:\/\/www.ifixit.com\/igi\/HnbcCsDJfVkIe16M.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/HnbcCsDJfVkIe16M.thumbnail"
            },
            "locale": "en",
            "modified_date": 1368041063.53,
            "prereq_modified_date": 1366657084.53,
            "public": true,
            "revisionid": 145345,
            "subject": "Dual Hard Drive",
            "title": "Installing MacBook Unibody Model A1278 Dual Hard Drive",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Dual+Hard+Drive\/8515",
            "userid": 315778,
            "username": "Jake Devincenzi"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 763,
            "image": {
                "id": 53949,
                "large": "https:\/\/www.ifixit.com\/igi\/YdJAGWMqOXptYuF5.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/YdJAGWMqOXptYuF5.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/YdJAGWMqOXptYuF5.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/YdJAGWMqOXptYuF5",
                "standard": "https:\/\/www.ifixit.com\/igi\/YdJAGWMqOXptYuF5.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/YdJAGWMqOXptYuF5.thumbnail"
            },
            "locale": "en",
            "modified_date": 1311790682.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 33660,
            "subject": "Fan",
            "title": "Installing MacBook Unibody Model A1278 Fan",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Fan\/763",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 1427,
            "image": {
                "id": 20702,
                "large": "https:\/\/www.ifixit.com\/igi\/LMwiXX5MmKHXTmae.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/LMwiXX5MmKHXTmae.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/LMwiXX5MmKHXTmae.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/LMwiXX5MmKHXTmae",
                "standard": "https:\/\/www.ifixit.com\/igi\/LMwiXX5MmKHXTmae.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/LMwiXX5MmKHXTmae.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338329432.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 35693,
            "subject": "Front Display Glass",
            "title": "Installing MacBook Unibody Model A1278 Front Display Glass",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Front+Display+Glass\/1427",
            "userid": 19,
            "username": "Andrew Bookholt"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 759,
            "image": {
                "id": 8686,
                "large": "https:\/\/www.ifixit.com\/igi\/rIGjSeHfkyYkAoLo.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/rIGjSeHfkyYkAoLo.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/rIGjSeHfkyYkAoLo.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/rIGjSeHfkyYkAoLo",
                "standard": "https:\/\/www.ifixit.com\/igi\/rIGjSeHfkyYkAoLo.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/rIGjSeHfkyYkAoLo.thumbnail"
            },
            "locale": "en",
            "modified_date": 1253855715.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 4876,
            "subject": "Hard Drive Cable",
            "title": "Installing MacBook Unibody Model A1278 Hard Drive Cable",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Hard+Drive+Cable\/759",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 816,
            "image": {
                "id": 9277,
                "large": "https:\/\/www.ifixit.com\/igi\/Dlw2pxsuHjMrwCmN.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/Dlw2pxsuHjMrwCmN.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/Dlw2pxsuHjMrwCmN.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/Dlw2pxsuHjMrwCmN",
                "standard": "https:\/\/www.ifixit.com\/igi\/Dlw2pxsuHjMrwCmN.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/Dlw2pxsuHjMrwCmN.thumbnail"
            },
            "locale": "en",
            "modified_date": 1368041055.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 145344,
            "subject": "Hard Drive Replacement",
            "title": "MacBook Unibody Model A1278 Hard Drive Replacement",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/MacBook+Unibody+Model+A1278+Hard+Drive+Replacement\/816",
            "userid": 19,
            "username": "Andrew Bookholt"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 769,
            "image": {
                "id": 8744,
                "large": "https:\/\/www.ifixit.com\/igi\/AgxcTsotMOOlMBuM.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/AgxcTsotMOOlMBuM.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/AgxcTsotMOOlMBuM.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/AgxcTsotMOOlMBuM",
                "standard": "https:\/\/www.ifixit.com\/igi\/AgxcTsotMOOlMBuM.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/AgxcTsotMOOlMBuM.thumbnail"
            },
            "locale": "en",
            "modified_date": 1361485682.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 134212,
            "subject": "Heat Sink",
            "title": "Installing MacBook Unibody Model A1278 Heat Sink",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Heat+Sink\/769",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [
                "GUIDE_IN_PROGRESS",
                "GUIDE_MISSING_IMAGES",
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 2898,
            "image": {
                "id": 39476,
                "large": "https:\/\/www.ifixit.com\/igi\/T1Ys5ovgfknEjRTD.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/T1Ys5ovgfknEjRTD.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/T1Ys5ovgfknEjRTD.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/T1Ys5ovgfknEjRTD",
                "standard": "https:\/\/www.ifixit.com\/igi\/T1Ys5ovgfknEjRTD.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/T1Ys5ovgfknEjRTD.thumbnail"
            },
            "locale": "en",
            "modified_date": 1357242286.53,
            "prereq_modified_date": 1311790666.53,
            "public": true,
            "revisionid": 128059,
            "subject": "Installing the Backlit Keyboard",
            "title": "Upgrading your 2.0Ghz 13&quot; Aluminum Unibody Macbook to a Backlit keyboard",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Upgrading+your+2.0Ghz+13-Inch+Aluminum+Unibody+Macbook+to+a+Backlit+keyboard\/2898",
            "userid": 211251,
            "username": "Nathanael"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 8988,
            "image": {
                "id": 165905,
                "large": "https:\/\/www.ifixit.com\/igi\/mDDTRoXnoWV5ggDa.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/mDDTRoXnoWV5ggDa.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/mDDTRoXnoWV5ggDa.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/mDDTRoXnoWV5ggDa",
                "standard": "https:\/\/www.ifixit.com\/igi\/mDDTRoXnoWV5ggDa.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/mDDTRoXnoWV5ggDa.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338329645.53,
            "prereq_modified_date": 1338329432.53,
            "public": true,
            "revisionid": 99388,
            "subject": "iSight Camera",
            "title": "Installing MacBook Unibody Model A1278 iSight Camera",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+iSight+Camera\/8988",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 1428,
            "image": {
                "id": 20704,
                "large": "https:\/\/www.ifixit.com\/igi\/sglxlKPfLVHQdbWr.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/sglxlKPfLVHQdbWr.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/sglxlKPfLVHQdbWr.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/sglxlKPfLVHQdbWr",
                "standard": "https:\/\/www.ifixit.com\/igi\/sglxlKPfLVHQdbWr.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/sglxlKPfLVHQdbWr.thumbnail"
            },
            "locale": "en",
            "modified_date": 1287422555.53,
            "prereq_modified_date": 1338329432.53,
            "public": true,
            "revisionid": 43448,
            "subject": "LCD Panel",
            "title": "Installing MacBook Unibody Model A1278 LCD Panel",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+LCD+Panel\/1428",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 9164,
            "image": {
                "id": 164926,
                "large": "https:\/\/www.ifixit.com\/igi\/qr2BLGNNsDbXJISQ.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/qr2BLGNNsDbXJISQ.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/qr2BLGNNsDbXJISQ.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/qr2BLGNNsDbXJISQ",
                "standard": "https:\/\/www.ifixit.com\/igi\/qr2BLGNNsDbXJISQ.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/qr2BLGNNsDbXJISQ.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338324093.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 99366,
            "subject": "Left Clutch Hinge",
            "title": "Installing MacBook Unibody Model A1278 Left Clutch Hinge",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Left+Clutch+Hinge\/9164",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 767,
            "image": {
                "id": 8740,
                "large": "https:\/\/www.ifixit.com\/igi\/RZtn3Nr16aGUMoLn.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/RZtn3Nr16aGUMoLn.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/RZtn3Nr16aGUMoLn.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/RZtn3Nr16aGUMoLn",
                "standard": "https:\/\/www.ifixit.com\/igi\/RZtn3Nr16aGUMoLn.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/RZtn3Nr16aGUMoLn.thumbnail"
            },
            "locale": "en",
            "modified_date": 1299719158.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 59206,
            "subject": "Left Speaker",
            "title": "Installing MacBook Unibody Model A1278 Left Speaker",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Left+Speaker\/767",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 765,
            "image": {
                "id": 8746,
                "large": "https:\/\/www.ifixit.com\/igi\/QIleYAXFbTJWBm36.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/QIleYAXFbTJWBm36.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/QIleYAXFbTJWBm36.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/QIleYAXFbTJWBm36",
                "standard": "https:\/\/www.ifixit.com\/igi\/QIleYAXFbTJWBm36.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/QIleYAXFbTJWBm36.thumbnail"
            },
            "locale": "en",
            "modified_date": 1361485660.53,
            "prereq_modified_date": 1361485682.53,
            "public": true,
            "revisionid": 134211,
            "subject": "Logic Board Replacement",
            "title": "MacBook Unibody Model A1278 Logic Board Replacement",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/MacBook+Unibody+Model+A1278+Logic+Board+Replacement\/765",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 756,
            "image": {
                "id": 8432,
                "large": "https:\/\/www.ifixit.com\/igi\/mgYUuNTR1BjI1A6i.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/mgYUuNTR1BjI1A6i.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/mgYUuNTR1BjI1A6i.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/mgYUuNTR1BjI1A6i",
                "standard": "https:\/\/www.ifixit.com\/igi\/mgYUuNTR1BjI1A6i.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/mgYUuNTR1BjI1A6i.thumbnail"
            },
            "locale": "en",
            "modified_date": 1253855713.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 4873,
            "subject": "Lower Case",
            "title": "Installing MacBook Unibody Model A1278 Lower Case",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Lower+Case\/756",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 8985,
            "image": {
                "id": 170327,
                "large": "https:\/\/www.ifixit.com\/igi\/DSDBVcNWMgKUxIiK.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/DSDBVcNWMgKUxIiK.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/DSDBVcNWMgKUxIiK.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/DSDBVcNWMgKUxIiK",
                "standard": "https:\/\/www.ifixit.com\/igi\/DSDBVcNWMgKUxIiK.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/DSDBVcNWMgKUxIiK.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338412283.53,
            "prereq_modified_date": 1338329432.53,
            "public": true,
            "revisionid": 99572,
            "subject": "LVDS Display Cable",
            "title": "Installing MacBook Unibody Model A1278 LVDS Display Cable",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+LVDS+Display+Cable\/8985",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 770,
            "image": {
                "id": 8735,
                "large": "https:\/\/www.ifixit.com\/igi\/1Om3piL1SWCZsAcd.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/1Om3piL1SWCZsAcd.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/1Om3piL1SWCZsAcd.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/1Om3piL1SWCZsAcd",
                "standard": "https:\/\/www.ifixit.com\/igi\/1Om3piL1SWCZsAcd.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/1Om3piL1SWCZsAcd.thumbnail"
            },
            "locale": "en",
            "modified_date": 1299719219.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 59223,
            "subject": "Microphone",
            "title": "Installing MacBook Unibody Model A1278 Microphone",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Microphone\/770",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 760,
            "image": {
                "id": 8691,
                "large": "https:\/\/www.ifixit.com\/igi\/ZDpbs3QyQKNgqvSk.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/ZDpbs3QyQKNgqvSk.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/ZDpbs3QyQKNgqvSk.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/ZDpbs3QyQKNgqvSk",
                "standard": "https:\/\/www.ifixit.com\/igi\/ZDpbs3QyQKNgqvSk.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/ZDpbs3QyQKNgqvSk.thumbnail"
            },
            "locale": "en",
            "modified_date": 1253855715.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 4877,
            "subject": "Mid Wall",
            "title": "Installing MacBook Unibody Model A1278 Mid Wall",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Mid+Wall\/760",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 761,
            "image": {
                "id": 7980,
                "large": "https:\/\/www.ifixit.com\/igi\/Dw1uhCFKSJdrW3nl.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/Dw1uhCFKSJdrW3nl.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/Dw1uhCFKSJdrW3nl.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/Dw1uhCFKSJdrW3nl",
                "standard": "https:\/\/www.ifixit.com\/igi\/Dw1uhCFKSJdrW3nl.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/Dw1uhCFKSJdrW3nl.thumbnail"
            },
            "locale": "en",
            "modified_date": 1366415915.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 141733,
            "subject": "Optical Drive Replacement",
            "title": "MacBook Unibody Model A1278 Optical Drive Replacement",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/MacBook+Unibody+Model+A1278+Optical+Drive+Replacement\/761",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 757,
            "image": {
                "id": 7948,
                "large": "https:\/\/www.ifixit.com\/igi\/3IEk5vm1REYUHjWD.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/3IEk5vm1REYUHjWD.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/3IEk5vm1REYUHjWD.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/3IEk5vm1REYUHjWD",
                "standard": "https:\/\/www.ifixit.com\/igi\/3IEk5vm1REYUHjWD.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/3IEk5vm1REYUHjWD.thumbnail"
            },
            "locale": "en",
            "modified_date": 1253855714.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 4874,
            "subject": "RAM",
            "title": "Installing MacBook Unibody Model A1278 RAM",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+RAM\/757",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 9163,
            "image": {
                "id": 164906,
                "large": "https:\/\/www.ifixit.com\/igi\/GUXtqvkQF5I6iuo6.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/GUXtqvkQF5I6iuo6.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/GUXtqvkQF5I6iuo6.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/GUXtqvkQF5I6iuo6",
                "standard": "https:\/\/www.ifixit.com\/igi\/GUXtqvkQF5I6iuo6.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/GUXtqvkQF5I6iuo6.thumbnail"
            },
            "locale": "en",
            "modified_date": 1338324121.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 99368,
            "subject": "Right Clutch Hinge",
            "title": "Installing MacBook Unibody Model A1278 Right Clutch Hinge",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Right+Clutch+Hinge\/9163",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 766,
            "image": {
                "id": 8762,
                "large": "https:\/\/www.ifixit.com\/igi\/xHFZr2VNomLCRDQ2.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/xHFZr2VNomLCRDQ2.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/xHFZr2VNomLCRDQ2.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/xHFZr2VNomLCRDQ2",
                "standard": "https:\/\/www.ifixit.com\/igi\/xHFZr2VNomLCRDQ2.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/xHFZr2VNomLCRDQ2.thumbnail"
            },
            "locale": "en",
            "modified_date": 1299718974.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 59197,
            "subject": "Subwoofer & Right Speaker",
            "title": "Installing MacBook Unibody Model A1278 Subwoofer &amp; Right Speaker",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Subwoofer+%26+Right+Speaker\/766",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 6898,
            "image": {
                "id": 133136,
                "large": "https:\/\/www.ifixit.com\/igi\/IDK4wJwAvOGMDC6K.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/IDK4wJwAvOGMDC6K.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/IDK4wJwAvOGMDC6K.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/IDK4wJwAvOGMDC6K",
                "standard": "https:\/\/www.ifixit.com\/igi\/IDK4wJwAvOGMDC6K.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/IDK4wJwAvOGMDC6K.thumbnail"
            },
            "locale": "en",
            "modified_date": 1363047819.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 137208,
            "subject": "Trackpad",
            "title": "Installing MacBook Unibody Model A1278 Trackpad",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+MacBook+Unibody+Model+A1278+Trackpad\/6898",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "MacBook Unibody Model A1278",
            "dataType": "guide",
            "flags": [],
            "guideid": 6029,
            "image": {
                "id": 112144,
                "large": "https:\/\/www.ifixit.com\/igi\/XCTgNhmZibokwND4.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/XCTgNhmZibokwND4.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/XCTgNhmZibokwND4.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/XCTgNhmZibokwND4",
                "standard": "https:\/\/www.ifixit.com\/igi\/XCTgNhmZibokwND4.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/XCTgNhmZibokwND4.thumbnail"
            },
            "locale": "en",
            "modified_date": 1363046534.53,
            "prereq_modified_date": 1335216339.53,
            "public": true,
            "revisionid": 137199,
            "subject": "Upper Case Replacement",
            "title": "MacBook Unibody Model A1278 Upper Case Replacement",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/MacBook+Unibody+Model+A1278+Upper+Case+Replacement\/6029",
            "userid": 19,
            "username": "Andrew Bookholt"
        }
    ],
    "image": {
        "id": 9157,
        "large": "https:\/\/www.ifixit.com\/igi\/RZA4ycMEKEWkohYJ.large",
        "medium": "https:\/\/www.ifixit.com\/igi\/RZA4ycMEKEWkohYJ.medium",
        "mini": "https:\/\/www.ifixit.com\/igi\/RZA4ycMEKEWkohYJ.mini",
        "original": "https:\/\/www.ifixit.com\/igi\/RZA4ycMEKEWkohYJ",
        "standard": "https:\/\/www.ifixit.com\/igi\/RZA4ycMEKEWkohYJ.standard",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/RZA4ycMEKEWkohYJ.thumbnail"
    },
    "locale": "en",
    "parts": {
        "categories": [
            {
                "count": 4,
                "tag": "AC Adapters",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-AC+Adapters"
            },
            {
                "count": 3,
                "tag": "Accessories",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Accessories"
            },
            {
                "count": 2,
                "tag": "Batteries",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Batteries"
            },
            {
                "count": 8,
                "tag": "Cables",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Cables"
            },
            {
                "count": 2,
                "tag": "Cameras",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Cameras"
            },
            {
                "count": 6,
                "tag": "Case Components",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Case+Components"
            },
            {
                "count": 3,
                "tag": "Display Components",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Display+Components"
            },
            {
                "count": 1,
                "tag": "Fans",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Fans"
            },
            {
                "count": 1,
                "tag": "Hard Drive Brackets",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Hard+Drive+Brackets"
            },
            {
                "count": 3,
                "tag": "Hard Drive Enclosures",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Hard+Drive+Enclosures"
            },
            {
                "count": 2,
                "tag": "Hard Drive Kits",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Hard+Drive+Kits"
            },
            {
                "count": 1,
                "tag": "Hard Drives",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Hard+Drives"
            },
            {
                "count": 16,
                "tag": "Hard Drives (SATA)",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Hard+Drives+SATA+"
            },
            {
                "count": 1,
                "tag": "Heat Sinks",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Heat+Sinks"
            },
            {
                "count": 2,
                "tag": "Hinges",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Hinges"
            },
            {
                "count": 2,
                "tag": "Keyboards",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Keyboards"
            },
            {
                "count": 2,
                "tag": "LCDs",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-LCDs"
            },
            {
                "count": 1,
                "tag": "Logic Boards",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Logic+Boards"
            },
            {
                "count": 1,
                "tag": "MagSafe Boards",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-MagSafe+Boards"
            },
            {
                "count": 1,
                "tag": "Microphones",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Microphones"
            },
            {
                "count": 4,
                "tag": "Optical Drives",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Optical+Drives"
            },
            {
                "count": 3,
                "tag": "RAM",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-RAM"
            },
            {
                "count": 1,
                "tag": "Screws",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Screws"
            },
            {
                "count": 1,
                "tag": "Software",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Software"
            },
            {
                "count": 2,
                "tag": "Speakers",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Speakers"
            },
            {
                "count": 4,
                "tag": "SSDs",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-SSDs"
            },
            {
                "count": 2,
                "tag": "Thermal Paste",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Thermal+Paste"
            },
            {
                "count": 1,
                "tag": "Trackpad",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Trackpad"
            },
            {
                "count": 1,
                "tag": "USB Ethernet Adapters",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-USB+Ethernet+Adapters"
            },
            {
                "count": 1,
                "tag": "Wireless Cards",
                "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody#0-Wireless+Cards"
            }
        ],
        "url": "http:\/\/www.ifixit.com\/Mac-Parts\/MacBook-13%22-Unibody"
    },
    "solutions": {
        "count": 353,
        "url": "http:\/\/www.ifixit.com\/Answers\/Device\/macbook+unibody+model+a1278"
    },
    "tools": [
        {
            "text": "Phillips #00 Screwdriver",
            "url": "http:\/\/www.ifixit.com\/Tools\/Phillips-00-Screwdriver\/IF145-006"
        },
        {
            "text": "Spudger",
            "url": "http:\/\/www.ifixit.com\/Tools\/Spudger\/IF145-002"
        },
        {
            "text": "T6 Torx Screwdriver",
            "url": "http:\/\/www.ifixit.com\/Tools\/T6-Torx-Screwdriver\/IF145-004"
        },
        {
            "text": "Heat Gun",
            "url": "http:\/\/www.ifixit.com\/Tools\/Heat-Gun\/IF145-031"
        },
        {
            "text": "Heavy-duty Suction Cups (Pair)",
            "url": "http:\/\/www.ifixit.com\/Tools\/Heavy-duty-Suction-Cups-Pair\/IF145-023"
        },
        {
            "text": "Arctic Silver Thermal Paste",
            "url": "http:\/\/www.ifixit.com\/Tools\/Arctic-Silver-Thermal-Paste\/IF179-010"
        },
        {
            "text": "Arctic Silver ArctiClean",
            "url": "http:\/\/www.ifixit.com\/Tools\/Arctic-Silver-ArctiClean\/IF179-023"
        },
        {
            "text": "Tri-wing Y1 Screwdriver",
            "url": "http:\/\/www.ifixit.com\/Tools\/Tri-wing-Y1-Screwdriver\/IF145-107"
        },
        {
            "text": "Anti-Static Wrist Strap",
            "url": "http:\/\/www.ifixit.com\/Tools\/Anti-Static-Wrist-Strap\/IF145-071"
        }
    ],
    "topic_info": {
        "discontinued": "",
        "introduced": "",
        "manufacturer": "",
        "name": "MacBook Unibody Model A1278"
    },
    "wiki_title": "MacBook Unibody Model A1278"
}
```
```

### GET /categories/all

Returns a flat list of the category names on the site.

#### Query Parameters

offset — Optional — *integer*
:   The number of categories to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of categories to include in the response. Range: [1, 200]. Defaults to 20.

#### Response

```
Status: 200 OK
```

```
```
[
    "1911A1 45 Cal",
    "1959 Vespa 150",
    "1965-1969 Chevrolet Corvair",
    "1977 Columbia Commuter",
    "1984-1988 Toyota Pickup",
    "1984-1989 Toyota Pickup",
    "1984-1991 BMW 3-Series",
    "1985-1988 Volvo 740",
    "1986-1993 Volvo 240",
    "1987-1993 Kawasaki Ninja 500",
    "1988-1991 Honda Civic",
    "1988-1994 Toyota Pickup",
    "1988-1998 Chevrolet Pickup",
    "1988-1998 Chevy Pickup",
    "1989-1994 Subaru Legacy",
    "1989-1994 Toyota Pickup",
    "1990 BMW 325i",
    "1990-1995 Toyota 4Runner",
    "1990-1997 Mazda Miata",
    "1991-1996 Toyota Camry",
    "1991-1999 BMW 3-Series E36",
    "1992-1995 Honda Civic",
    "1992-1999 Chevrolet Tahoe",
    "1992-1999 Chevy Tahoe",
    "1992-1999 Pontiac Bonneville",
    "1992-2002 Cadillac Eldorado",
    "1993 Chevrolet Cavalier",
    "1993-1996 Cadillac Fleetwood",
    "1993-1997 Volvo 850",
    "1994-2001 Acura Integra",
    "1994-2009 Kawasaki Ninja 500",
    "1995-1999 Dodge Neon",
    "1995-1999 Plymouth Neon",
    "1995-2001 BMW 7 Series E38",
    "1995-2001 Honda CRV",
    "1995-2005 Chevrolet Cavalier",
    "1995-2005 Chevy Cavalier",
    "1996-1998 Acura TL",
    "1997-2001 Jeep Cherokee",
    "1997-2001 Toyota Camry",
    "1997-2003 BMW E39 5 Series",
    "1997-2003 Chevrolet Malibu",
    "1997-2004 Dodge Dakota",
    "1998 Honda Accord",
    "1998-2002 Honda Accord",
    "1998-2002 Mazda 626",
    "1998-2002 Toyota Corolla",
    "1998-2003 Mazda Protege",
    "1998-2006 BMW 3 Series E46",
    "1999-2002 Suzuki SV650",
    "1999-2004 Honda Odyssey",
    "1999-2004 Volkswagen Golf",
    "1999-2004 Volkswagen Jetta",
    "1999-2005 Pontiac Grand Am",
    "1999-2006 BMW X5 E53",
    "2000-2005 Audi A4",
    "2000-2006 GMC Yukon",
    "2001-2005 Honda Civic",
    "2001-2005 Kia Optima",
    "2001-2005 Volkswagen Passat",
    "2001-2006 Mini Cooper",
    "2001-2007 Dodge Caravan",
    "2001-2007 Ford Escape",
    "2002-2006 Nissan Altima",
    "2002-2007 Mitsubishi Lancer",
    "2002-2008 BMW 7-Series",
    "2002-2008 Dodge Ram 1500",
    "2003-2007 Honda Accord",
    "2003-2008 Toyota Corolla",
    "2004-2008 Ford F-150",
    "2004-2009 Mazda 3",
    "2004-2009 Yamaha Vino 125",
    "2004-2010 Volkswagen Touareg",
    "2005 Mini Cooper",
    "2005-2007 Ford Focus",
    "2005-2007 Saturn Relay",
    "2005-2009 Chevrolet Equinox",
    "2005-2009 Chevy Equinox",
    "2005-2010 Hummer H3",
    "2006-2011 Honda Civic",
    "2007-2012 Jeep Wrangler",
    "2007-Present Cadillac Escalade",
    "2007-Present Lexus ES 350",
    "2008-2011 Ford Focus",
    "2008-Present Scion xB",
    "2010-Present Ford Mustang",
    "2GB memory card",
    "2nd Generation iPod Touch",
    "4 Function Diamond Microdermabrasion Unit SLY-08XLT. NV-07D",
    "49 CC Gas Scooter",
    "49cc gas scooter",
    "56K modem",
    "700R4 transmission",
    "A Guitar",
    "A Private Category",
    "AAXA P1 Jr Pocket Projector",
    "aaxa p1 jr.",
    "Acer AL1916",
    "Acer Aspire 3050",
    "Acer Aspire 4730"
]
```
```
