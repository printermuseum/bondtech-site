<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200810082910/https://support.bondtech.se/api/2.0/doc/Tags from 2020-08-10. Text and pictures belong to Bondtech AB.

# API v2.0 - Tags Documentation - Step By Step Guides

# Tags

Tags are used to group guides and wikis together.

### GET /tags

List all tags on the site.

#### Query Parameters

offset — Optional — *integer*
:   The number of tags to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of tags to include in the response. Range: [1, 200]. Defaults to 20.

order — Optional — *enum*
:   Return the tags in ascending or descending tagid order.

    **Possible Values:**

    * ASC
    * DESC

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

### GET /guides/{guideid}/tags

Get all tags on a guide

#### Route Parameters

guideid — Required — *integer*
:   Unique identifier of the guide to retrieve tags from.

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

### PUT /guides/{guideid}/tag

Adds a tag to a guide, creating the tag if needed.

#### Route Parameters

guideid — Required — *integer*
:   Unique identifier of the guide to add the tag to.

#### Request Body

tag — Required — *string*
:   The name of the tag to add.

#### Response

```
Status: 200 OK
```

```
```
{
    "author": {
        "image": {
            "guid": "tgXXUNqRSJdsGQuN",
            "id": 74017,
            "large": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN",
            "standard": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.thumbnail"
        },
        "join_date": 1285253372,
        "reputation": 31,
        "teams": [
            276
        ],
        "userid": 261784,
        "username": "Mustafa"
    },
    "can_edit": true,
    "category": "Nokia 6310i",
    "comments": [],
    "conclusion_raw": "To reassemble your device, follow these instructions in reverse order.",
    "conclusion_rendered": "<p>To reassemble your device, follow these instructions in reverse order.<\/p>",
    "created_date": 1288335028,
    "difficulty": "Moderate",
    "documents": [],
    "favorited": false,
    "flags": [
        {
            "flagid": "GUIDE_USER_CONTRIBUTED",
            "text": "An awesome member of our community made this guide. It is not managed by iFixit staff.",
            "title": "Member-Contributed Guide"
        }
    ],
    "guideid": 4000,
    "image": {
        "guid": "FucWIkw2ZEBiIJHk",
        "id": 73556,
        "large": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.large",
        "medium": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.medium",
        "mini": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.mini",
        "original": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk",
        "standard": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.standard",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.thumbnail"
    },
    "introduction_raw": "",
    "introduction_rendered": "",
    "locale": "en",
    "modified_date": 1375316316,
    "parts": [],
    "patrol_threshold": 500,
    "prereq_modified_date": 1376677183,
    "prerequisites": [
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3792,
            "image": {
                "guid": "txdIvrPTE2xIhVqF",
                "id": 69367,
                "large": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF",
                "standard": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.thumbnail"
            },
            "locale": "en",
            "modified_date": 1376677126,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 172435,
            "subject": "Battery",
            "title": "Replacing Nokia 6310i Battery",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Battery\/3792",
            "userid": 263536,
            "username": "Martin Silverio"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3989,
            "image": {
                "guid": "YyQMkWAbIlKOqxPQ",
                "id": 73401,
                "large": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ",
                "standard": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.thumbnail"
            },
            "locale": "en",
            "modified_date": 1375316243,
            "prereq_modified_date": 1376677126,
            "public": true,
            "revisionid": 168474,
            "subject": "SIM card",
            "title": "Replacing Nokia 6310i SIM card",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+SIM+card\/3989",
            "userid": 261784,
            "username": "Mustafa"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3993,
            "image": {
                "guid": "FTQDywlpyR4BMMck",
                "id": 79390,
                "large": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck",
                "standard": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.thumbnail"
            },
            "locale": "en",
            "modified_date": 1376677183,
            "prereq_modified_date": 1376677126,
            "public": true,
            "revisionid": 172438,
            "subject": "Back Cover",
            "title": "Replacing Nokia 6310i Back Cover",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Back+Cover\/3993",
            "userid": 261784,
            "username": "Mustafa"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3843,
            "image": {
                "guid": "RDuPoxCFZAOMYLpM",
                "id": 79317,
                "large": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM",
                "standard": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.thumbnail"
            },
            "locale": "en",
            "modified_date": 1375312664,
            "prereq_modified_date": 1376677183,
            "public": true,
            "revisionid": 161676,
            "subject": "Antenna",
            "title": "Replacing Nokia 6310i Antenna",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Antenna\/3843",
            "userid": 263149,
            "username": "Wilson Tam"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3995,
            "image": {
                "guid": "pOAaDCoYjNM4nIND",
                "id": 79392,
                "large": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND",
                "standard": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.thumbnail"
            },
            "locale": "en",
            "modified_date": 1375315395,
            "prereq_modified_date": 1376677183,
            "public": true,
            "revisionid": 166778,
            "subject": "Motherboard",
            "title": "Replacing Nokia 6310i Motherboard",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Motherboard\/3995",
            "userid": 261784,
            "username": "Mustafa"
        }
    ],
    "public": true,
    "published_date": 1292440371,
    "revisionid": 168624,
    "steps": [
        {
            "comments": [],
            "guideid": 3792,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100136,
                    "text_raw": "Press and hold the battery release button and slide the battery away from the Nokia logo",
                    "text_rendered": "Press and hold the battery release button and slide the battery away from the Nokia logo"
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "MNgCRrABnmpXhGE5",
                        "huge": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.huge",
                        "id": 69368,
                        "large": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5",
                        "standard": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.thumbnail"
                    },
                    {
                        "guid": "NJktwCusJaMJIOwV",
                        "huge": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.huge",
                        "id": 69365,
                        "large": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV",
                        "standard": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69272,
            "stepid": 17939,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3989,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100204,
                    "text_raw": "Slide the SIM card lock away from the SIM card.",
                    "text_rendered": "Slide the SIM card lock away from the SIM card."
                },
                {
                    "bullet": "icon_note",
                    "level": 0,
                    "lineid": 100205,
                    "text_raw": "The SIM card pops out. Remove the SIM card.",
                    "text_rendered": "The SIM card pops out. Remove the SIM card."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "G2KvEGTSEWL5KcR3",
                        "huge": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.huge",
                        "id": 73570,
                        "large": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3",
                        "standard": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.thumbnail"
                    },
                    {
                        "guid": "JZDDU3hQpbfG6ZL6",
                        "huge": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.huge",
                        "id": 79857,
                        "large": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6",
                        "standard": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.thumbnail"
                    },
                    {
                        "guid": "refJ2Tab3SjOpqAW",
                        "huge": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.huge",
                        "id": 79299,
                        "large": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW",
                        "standard": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69316,
            "stepid": 18796,
            "title": ""
        },
        {
            "comments": [
                {
                    "author": {
                        "image": {
                            "guid": "tgXXUNqRSJdsGQuN",
                            "id": 74017,
                            "large": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.large",
                            "medium": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.medium",
                            "mini": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.mini",
                            "original": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN",
                            "standard": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.standard",
                            "thumbnail": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.thumbnail"
                        },
                        "join_date": 1285253372,
                        "reputation": 31,
                        "teams": [
                            276
                        ],
                        "userid": 261784,
                        "username": "Mustafa"
                    },
                    "commentid": 31969,
                    "context": "step",
                    "contextid": 18816,
                    "date": 1288336823,
                    "locale": "en",
                    "modified_date": 0,
                    "parentid": null,
                    "rating": 0,
                    "replies": [],
                    "status": "public",
                    "text_raw": "Needs updating with a picture with no SIM card.",
                    "text_rendered": "<p>Needs updating with a picture with no SIM card.<\/p>",
                    "title": "Disassembling Nokia 6310i Back Cover"
                }
            ],
            "guideid": 3993,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100209,
                    "text_raw": "Unscrew and remove the four T6 Torx screws.",
                    "text_rendered": "Unscrew and remove the four T6 Torx screws."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "ciKpDgoxCuXVXj2c",
                        "huge": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.huge",
                        "id": 79303,
                        "large": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c",
                        "standard": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69319,
            "stepid": 18816,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3993,
            "lines": [
                {
                    "bullet": "black",
                    "level": 0,
                    "lineid": 99556,
                    "text_raw": "Insert a plastic opening tool between the faceplate and the black backplate. Gently pry them apart, working from the lower end to the upper side of the phone.",
                    "text_rendered": "Insert a plastic opening tool between the faceplate and the black backplate. Gently pry them apart, working from the lower end to the upper side of the phone."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "N6wmj661NSSV6V4j",
                        "huge": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.huge",
                        "id": 73485,
                        "large": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j",
                        "standard": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.thumbnail"
                    },
                    {
                        "guid": "kbxQN2VIJhbYAghq",
                        "huge": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.huge",
                        "id": 73486,
                        "large": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq",
                        "standard": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.thumbnail"
                    },
                    {
                        "guid": "ReBOPVv25JIIdCHx",
                        "huge": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.huge",
                        "id": 73487,
                        "large": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx",
                        "standard": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 2,
            "revisionid": 68971,
            "stepid": 18819,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3993,
            "lines": [
                {
                    "bullet": "black",
                    "level": 0,
                    "lineid": 99565,
                    "text_raw": "Use the plastic opening tool to separate the top part of the backplate.",
                    "text_rendered": "Use the plastic opening tool to separate the top part of the backplate."
                },
                {
                    "bullet": "icon_note",
                    "level": 0,
                    "lineid": 99566,
                    "text_raw": "The plastic clips at the top require slightly more force to separate.",
                    "text_rendered": "The plastic clips at the top require slightly more force to separate."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "OgCms2Ig2vpOlcp3",
                        "huge": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.huge",
                        "id": 73488,
                        "large": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3",
                        "standard": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.thumbnail"
                    },
                    {
                        "guid": "1NiLkiaMwAEf4yOJ",
                        "huge": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.huge",
                        "id": 73489,
                        "large": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ",
                        "standard": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.thumbnail"
                    },
                    {
                        "guid": "6seHPcJThOBcEINt",
                        "huge": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.huge",
                        "id": 79310,
                        "large": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt",
                        "standard": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 3,
            "revisionid": 68977,
            "stepid": 18820,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3843,
            "lines": [
                {
                    "bullet": "yellow",
                    "level": 0,
                    "lineid": 100212,
                    "text_raw": "Remove the screw holding the antenna to the circuit board.",
                    "text_rendered": "Remove the screw holding the antenna to the circuit board."
                },
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100213,
                    "text_raw": "Carefully lift off the antenna from the circuit board.",
                    "text_rendered": "Carefully lift off the antenna from the circuit board."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "Bl5pvKaHAEaVQ6y6",
                        "huge": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.huge",
                        "id": 80329,
                        "large": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6",
                        "standard": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.thumbnail"
                    },
                    {
                        "guid": "mdaJgVMiByeumAoY",
                        "huge": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.huge",
                        "id": 80331,
                        "large": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY",
                        "standard": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69321,
            "stepid": 18229,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3995,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100208,
                    "text_raw": "Lift off the motherboard from the faceplate.",
                    "text_rendered": "Lift off the motherboard from the faceplate."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "A2BVKCnLZ2CgnL4Z",
                        "huge": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.huge",
                        "id": 79307,
                        "large": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z",
                        "standard": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69318,
            "stepid": 18825,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 4000,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 99560,
                    "text_raw": "Gently pop out the golden spring in the middle of the speaker. It should come out with little force.",
                    "text_rendered": "Gently pop out the golden spring in the middle of the speaker. It should come out with little force."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "O2YIDmxV2cy4ojPO",
                        "huge": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.huge",
                        "id": 79858,
                        "large": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO",
                        "standard": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.thumbnail"
                    },
                    {
                        "guid": "LmCVJHXaf456HxdI",
                        "huge": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.huge",
                        "id": 79859,
                        "large": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI",
                        "standard": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 68974,
            "stepid": 18839,
            "title": ""
        }
    ],
    "subject": "Speaker",
    "summary": "This guide shows how to remove the speaker.",
    "time_required_min": 15,
    "time_required_max": 30,
    "title": "Replacing Nokia 6310i Speaker",
    "tools": [
        {
            "notes": "",
            "quantity": "1",
            "text": "Plastic Opening Tools",
            "thumbnail": "http:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/kDMlRd6QFSgQpqCw.mini",
            "type": "",
            "url": "http:\/\/www.ifixit.com\/Tools\/Plastic-Opening-Tools\/IF145-000"
        },
        {
            "notes": "",
            "quantity": "1",
            "text": "T6 Torx Screwdriver",
            "thumbnail": "http:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/XSVZvqSnwwmxMvb2.mini",
            "type": "",
            "url": "http:\/\/www.ifixit.com\/Tools\/T6-Torx-Screwdriver\/IF145-004-3"
        }
    ],
    "type": "replacement",
    "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Speaker\/4000"
}
```
```

### DELETE /guides/{guideid}/tag

Remove a tag from a guide.

#### Route Parameters

guideid — Required — *integer*
:   Unique identifier of the guide to remove the tag from.

#### Request Body

tag — Required — *string*
:   The name of the tag to remove.

#### Response

```
Status: 200 OK
```

```
```
{
    "author": {
        "image": {
            "guid": "tgXXUNqRSJdsGQuN",
            "id": 74017,
            "large": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN",
            "standard": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.thumbnail"
        },
        "join_date": 1285253372,
        "reputation": 31,
        "teams": [
            276
        ],
        "userid": 261784,
        "username": "Mustafa"
    },
    "can_edit": true,
    "category": "Nokia 6310i",
    "comments": [],
    "conclusion_raw": "To reassemble your device, follow these instructions in reverse order.",
    "conclusion_rendered": "<p>To reassemble your device, follow these instructions in reverse order.<\/p>",
    "created_date": 1288335028,
    "difficulty": "Moderate",
    "documents": [],
    "favorited": false,
    "flags": [
        {
            "flagid": "GUIDE_USER_CONTRIBUTED",
            "text": "An awesome member of our community made this guide. It is not managed by iFixit staff.",
            "title": "Member-Contributed Guide"
        }
    ],
    "guideid": 4000,
    "image": {
        "guid": "FucWIkw2ZEBiIJHk",
        "id": 73556,
        "large": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.large",
        "medium": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.medium",
        "mini": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.mini",
        "original": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk",
        "standard": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.standard",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/FucWIkw2ZEBiIJHk.thumbnail"
    },
    "introduction_raw": "",
    "introduction_rendered": "",
    "locale": "en",
    "modified_date": 1375316316,
    "parts": [],
    "patrol_threshold": 500,
    "prereq_modified_date": 1376677183,
    "prerequisites": [
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3792,
            "image": {
                "guid": "txdIvrPTE2xIhVqF",
                "id": 69367,
                "large": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF",
                "standard": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/txdIvrPTE2xIhVqF.thumbnail"
            },
            "locale": "en",
            "modified_date": 1376677126,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 172435,
            "subject": "Battery",
            "title": "Replacing Nokia 6310i Battery",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Battery\/3792",
            "userid": 263536,
            "username": "Martin Silverio"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3989,
            "image": {
                "guid": "YyQMkWAbIlKOqxPQ",
                "id": 73401,
                "large": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ",
                "standard": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/YyQMkWAbIlKOqxPQ.thumbnail"
            },
            "locale": "en",
            "modified_date": 1375316243,
            "prereq_modified_date": 1376677126,
            "public": true,
            "revisionid": 168474,
            "subject": "SIM card",
            "title": "Replacing Nokia 6310i SIM card",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+SIM+card\/3989",
            "userid": 261784,
            "username": "Mustafa"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3993,
            "image": {
                "guid": "FTQDywlpyR4BMMck",
                "id": 79390,
                "large": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck",
                "standard": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/FTQDywlpyR4BMMck.thumbnail"
            },
            "locale": "en",
            "modified_date": 1376677183,
            "prereq_modified_date": 1376677126,
            "public": true,
            "revisionid": 172438,
            "subject": "Back Cover",
            "title": "Replacing Nokia 6310i Back Cover",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Back+Cover\/3993",
            "userid": 261784,
            "username": "Mustafa"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3843,
            "image": {
                "guid": "RDuPoxCFZAOMYLpM",
                "id": 79317,
                "large": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM",
                "standard": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/RDuPoxCFZAOMYLpM.thumbnail"
            },
            "locale": "en",
            "modified_date": 1375312664,
            "prereq_modified_date": 1376677183,
            "public": true,
            "revisionid": 161676,
            "subject": "Antenna",
            "title": "Replacing Nokia 6310i Antenna",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Antenna\/3843",
            "userid": 263149,
            "username": "Wilson Tam"
        },
        {
            "category": "Nokia 6310i",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 3995,
            "image": {
                "guid": "pOAaDCoYjNM4nIND",
                "id": 79392,
                "large": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND",
                "standard": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/pOAaDCoYjNM4nIND.thumbnail"
            },
            "locale": "en",
            "modified_date": 1375315395,
            "prereq_modified_date": 1376677183,
            "public": true,
            "revisionid": 166778,
            "subject": "Motherboard",
            "title": "Replacing Nokia 6310i Motherboard",
            "type": "replacement",
            "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Motherboard\/3995",
            "userid": 261784,
            "username": "Mustafa"
        }
    ],
    "public": true,
    "published_date": 1292440371,
    "revisionid": 168624,
    "steps": [
        {
            "comments": [],
            "guideid": 3792,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100136,
                    "text_raw": "Press and hold the battery release button and slide the battery away from the Nokia logo",
                    "text_rendered": "Press and hold the battery release button and slide the battery away from the Nokia logo"
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "MNgCRrABnmpXhGE5",
                        "huge": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.huge",
                        "id": 69368,
                        "large": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5",
                        "standard": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/MNgCRrABnmpXhGE5.thumbnail"
                    },
                    {
                        "guid": "NJktwCusJaMJIOwV",
                        "huge": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.huge",
                        "id": 69365,
                        "large": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV",
                        "standard": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/NJktwCusJaMJIOwV.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69272,
            "stepid": 17939,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3989,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100204,
                    "text_raw": "Slide the SIM card lock away from the SIM card.",
                    "text_rendered": "Slide the SIM card lock away from the SIM card."
                },
                {
                    "bullet": "icon_note",
                    "level": 0,
                    "lineid": 100205,
                    "text_raw": "The SIM card pops out. Remove the SIM card.",
                    "text_rendered": "The SIM card pops out. Remove the SIM card."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "G2KvEGTSEWL5KcR3",
                        "huge": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.huge",
                        "id": 73570,
                        "large": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3",
                        "standard": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/G2KvEGTSEWL5KcR3.thumbnail"
                    },
                    {
                        "guid": "JZDDU3hQpbfG6ZL6",
                        "huge": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.huge",
                        "id": 79857,
                        "large": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6",
                        "standard": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/JZDDU3hQpbfG6ZL6.thumbnail"
                    },
                    {
                        "guid": "refJ2Tab3SjOpqAW",
                        "huge": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.huge",
                        "id": 79299,
                        "large": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW",
                        "standard": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/refJ2Tab3SjOpqAW.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69316,
            "stepid": 18796,
            "title": ""
        },
        {
            "comments": [
                {
                    "author": {
                        "image": {
                            "guid": "tgXXUNqRSJdsGQuN",
                            "id": 74017,
                            "large": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.large",
                            "medium": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.medium",
                            "mini": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.mini",
                            "original": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN",
                            "standard": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.standard",
                            "thumbnail": "https:\/\/www.ifixit.com\/igi\/tgXXUNqRSJdsGQuN.thumbnail"
                        },
                        "join_date": 1285253372,
                        "reputation": 31,
                        "teams": [
                            276
                        ],
                        "userid": 261784,
                        "username": "Mustafa"
                    },
                    "commentid": 31969,
                    "context": "step",
                    "contextid": 18816,
                    "date": 1288336823,
                    "locale": "en",
                    "modified_date": 0,
                    "parentid": null,
                    "rating": 0,
                    "replies": [],
                    "status": "public",
                    "text_raw": "Needs updating with a picture with no SIM card.",
                    "text_rendered": "<p>Needs updating with a picture with no SIM card.<\/p>",
                    "title": "Disassembling Nokia 6310i Back Cover"
                }
            ],
            "guideid": 3993,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100209,
                    "text_raw": "Unscrew and remove the four T6 Torx screws.",
                    "text_rendered": "Unscrew and remove the four T6 Torx screws."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "ciKpDgoxCuXVXj2c",
                        "huge": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.huge",
                        "id": 79303,
                        "large": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c",
                        "standard": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/ciKpDgoxCuXVXj2c.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69319,
            "stepid": 18816,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3993,
            "lines": [
                {
                    "bullet": "black",
                    "level": 0,
                    "lineid": 99556,
                    "text_raw": "Insert a plastic opening tool between the faceplate and the black backplate. Gently pry them apart, working from the lower end to the upper side of the phone.",
                    "text_rendered": "Insert a plastic opening tool between the faceplate and the black backplate. Gently pry them apart, working from the lower end to the upper side of the phone."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "N6wmj661NSSV6V4j",
                        "huge": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.huge",
                        "id": 73485,
                        "large": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j",
                        "standard": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/N6wmj661NSSV6V4j.thumbnail"
                    },
                    {
                        "guid": "kbxQN2VIJhbYAghq",
                        "huge": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.huge",
                        "id": 73486,
                        "large": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq",
                        "standard": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/kbxQN2VIJhbYAghq.thumbnail"
                    },
                    {
                        "guid": "ReBOPVv25JIIdCHx",
                        "huge": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.huge",
                        "id": 73487,
                        "large": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx",
                        "standard": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/ReBOPVv25JIIdCHx.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 2,
            "revisionid": 68971,
            "stepid": 18819,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3993,
            "lines": [
                {
                    "bullet": "black",
                    "level": 0,
                    "lineid": 99565,
                    "text_raw": "Use the plastic opening tool to separate the top part of the backplate.",
                    "text_rendered": "Use the plastic opening tool to separate the top part of the backplate."
                },
                {
                    "bullet": "icon_note",
                    "level": 0,
                    "lineid": 99566,
                    "text_raw": "The plastic clips at the top require slightly more force to separate.",
                    "text_rendered": "The plastic clips at the top require slightly more force to separate."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "OgCms2Ig2vpOlcp3",
                        "huge": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.huge",
                        "id": 73488,
                        "large": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3",
                        "standard": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/OgCms2Ig2vpOlcp3.thumbnail"
                    },
                    {
                        "guid": "1NiLkiaMwAEf4yOJ",
                        "huge": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.huge",
                        "id": 73489,
                        "large": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ",
                        "standard": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/1NiLkiaMwAEf4yOJ.thumbnail"
                    },
                    {
                        "guid": "6seHPcJThOBcEINt",
                        "huge": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.huge",
                        "id": 79310,
                        "large": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt",
                        "standard": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/6seHPcJThOBcEINt.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 3,
            "revisionid": 68977,
            "stepid": 18820,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3843,
            "lines": [
                {
                    "bullet": "yellow",
                    "level": 0,
                    "lineid": 100212,
                    "text_raw": "Remove the screw holding the antenna to the circuit board.",
                    "text_rendered": "Remove the screw holding the antenna to the circuit board."
                },
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100213,
                    "text_raw": "Carefully lift off the antenna from the circuit board.",
                    "text_rendered": "Carefully lift off the antenna from the circuit board."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "Bl5pvKaHAEaVQ6y6",
                        "huge": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.huge",
                        "id": 80329,
                        "large": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6",
                        "standard": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/Bl5pvKaHAEaVQ6y6.thumbnail"
                    },
                    {
                        "guid": "mdaJgVMiByeumAoY",
                        "huge": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.huge",
                        "id": 80331,
                        "large": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY",
                        "standard": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/mdaJgVMiByeumAoY.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69321,
            "stepid": 18229,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 3995,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 100208,
                    "text_raw": "Lift off the motherboard from the faceplate.",
                    "text_rendered": "Lift off the motherboard from the faceplate."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "A2BVKCnLZ2CgnL4Z",
                        "huge": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.huge",
                        "id": 79307,
                        "large": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z",
                        "standard": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/A2BVKCnLZ2CgnL4Z.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 69318,
            "stepid": 18825,
            "title": ""
        },
        {
            "comments": [],
            "guideid": 4000,
            "lines": [
                {
                    "bullet": "red",
                    "level": 0,
                    "lineid": 99560,
                    "text_raw": "Gently pop out the golden spring in the middle of the speaker. It should come out with little force.",
                    "text_rendered": "Gently pop out the golden spring in the middle of the speaker. It should come out with little force."
                }
            ],
            "media": {
                "data": [
                    {
                        "guid": "O2YIDmxV2cy4ojPO",
                        "huge": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.huge",
                        "id": 79858,
                        "large": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO",
                        "standard": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/O2YIDmxV2cy4ojPO.thumbnail"
                    },
                    {
                        "guid": "LmCVJHXaf456HxdI",
                        "huge": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.huge",
                        "id": 79859,
                        "large": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.large",
                        "medium": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.medium",
                        "mini": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.mini",
                        "original": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI",
                        "standard": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.standard",
                        "thumbnail": "https:\/\/www.ifixit.com\/igi\/LmCVJHXaf456HxdI.thumbnail"
                    }
                ],
                "type": "image"
            },
            "orderby": 1,
            "revisionid": 68974,
            "stepid": 18839,
            "title": ""
        }
    ],
    "subject": "Speaker",
    "summary": "This guide shows how to remove the speaker.",
    "time_required_min": 15,
    "time_required_max": 30,
    "title": "Replacing Nokia 6310i Speaker",
    "tools": [
        {
            "notes": "",
            "quantity": "1",
            "text": "Plastic Opening Tools",
            "thumbnail": "http:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/kDMlRd6QFSgQpqCw.mini",
            "type": "",
            "url": "http:\/\/www.ifixit.com\/Tools\/Plastic-Opening-Tools\/IF145-000"
        },
        {
            "notes": "",
            "quantity": "1",
            "text": "T6 Torx Screwdriver",
            "thumbnail": "http:\/\/da2lh5cs8ikqj.cloudfront.net\/cart-products\/XSVZvqSnwwmxMvb2.mini",
            "type": "",
            "url": "http:\/\/www.ifixit.com\/Tools\/T6-Torx-Screwdriver\/IF145-004-3"
        }
    ],
    "type": "replacement",
    "url": "http:\/\/www.ifixit.com\/Guide\/Replacing+Nokia+6310i+Speaker\/4000"
}
```
```

### PUT /wikis/{namespace}/{title}/tag

Adds a tag to a wiki, creating the tag if needed.

#### Route Parameters

namespace — Required — *enum*
:   Namespace of the wiki to add the tag to.

    **Possible Values:**

    * WIKI
    * CATEGORY
    * INFO
    * ITEM
    * USER
    * TEAM

title — Required — *string*
:   Display title of the wiki to add the tag to.

#### Request Body

tag — Required — *string*
:   The name of the tag to add.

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

### DELETE /wikis/{namespace}/{title}/tag

Removes a tag from a wiki.

#### Route Parameters

namespace — Required — *enum*
:   Namespace of the wiki to remove the tag from.

    **Possible Values:**

    * WIKI
    * CATEGORY
    * INFO
    * ITEM
    * USER
    * TEAM

title — Required — *string*
:   Display title of the wiki to remove the tag from.

#### Request Body

tag — Required — *string*
:   The name of the tag to remove.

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
