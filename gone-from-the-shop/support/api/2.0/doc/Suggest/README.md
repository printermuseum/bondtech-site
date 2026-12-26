<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200921001341/https://support.bondtech.se/api/2.0/doc/Suggest from 2020-09-21. Text and pictures belong to Bondtech AB.

# API v2.0 - Suggest Documentation - Step By Step Guides

# Suggest

Suggest results based on a partially-entered query and optionally a subset of valid document types. An empty query yields empty results.

### GET /suggest/{query}?doctypes={guide,device,category,all}

Return a list of 10 results for content matching the provided query

#### Query Parameters

doctypes — Optional — *String*
:   Comma-separated list of filters to specify which type of objects to return. Valid types: guide, device, category, all. Defaults to 'all'.

#### Response

```
Status: 200 OK
```

```
```
{
    "query": "iPh",
    "results": [
        {
            "category": "iPhone 1st Generation",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 449,
            "image": {
                "guid": "nJpFYvyEdJXeSBLE",
                "id": 20811,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/nJpFYvyEdJXeSBLE.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/nJpFYvyEdJXeSBLE.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/nJpFYvyEdJXeSBLE.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/nJpFYvyEdJXeSBLE",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/nJpFYvyEdJXeSBLE.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/nJpFYvyEdJXeSBLE.thumbnail"
            },
            "locale": "en",
            "modified_date": 1444778181,
            "prereq_modified_date": 1444776645,
            "public": true,
            "revisionid": 176245,
            "subject": "Display Assembly",
            "summary": "",
            "title": "iPhone 1st Generation Display Assembly Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+1st+Generation+Display+Assembly+Replacement\/449",
            "userid": 1,
            "username": "iRobot"
        },
        {
            "dataType": "wiki",
            "display_title": "iPhone 4 CDMA Repair",
            "image": {
                "guid": "dF6DITZNDVYNEGRh",
                "huge": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/dF6DITZNDVYNEGRh.huge",
                "id": 242908,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/dF6DITZNDVYNEGRh.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/dF6DITZNDVYNEGRh.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/dF6DITZNDVYNEGRh.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/dF6DITZNDVYNEGRh",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/dF6DITZNDVYNEGRh.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/dF6DITZNDVYNEGRh.thumbnail"
            },
            "namespace": "CATEGORY",
            "summary": "CDMA version of the fourth generation iPhone. Repair is straightforward, but the front glass and LCD must be replaced as a unit. 16 or 32 GB \/ Model A1349 \/ CDMA compatibility.",
            "text": "CDMA version of the fourth generation iPhone. Repair is straightforward, but the front glass and LCD must be replaced as a unit. 16 or 32 GB \/ Model A1349 \/ CDMA compatibility.",
            "title": "iPhone 4 Verizon",
            "url": "https:\/\/www.ifixit.com\/Device\/iPhone_4_Verizon",
            "wikiid": 6757
        },
        {
            "category": "iPhone 4S",
            "dataType": "guide",
            "flags": [],
            "guideid": 7277,
            "image": {
                "guid": "qg3PXFS6CKOxV4mL",
                "huge": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qg3PXFS6CKOxV4mL.huge",
                "id": 243342,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qg3PXFS6CKOxV4mL.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qg3PXFS6CKOxV4mL.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qg3PXFS6CKOxV4mL.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qg3PXFS6CKOxV4mL",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qg3PXFS6CKOxV4mL.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qg3PXFS6CKOxV4mL.thumbnail"
            },
            "locale": "en",
            "modified_date": 1454539401,
            "prereq_modified_date": 1447087087,
            "public": true,
            "revisionid": 392929,
            "subject": "Display Assembly",
            "summary": "Replace a cracked front panel or a broken screen on your iPhone 4S.",
            "title": "iPhone 4S Display Assembly Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4S+Display+Assembly+Replacement\/7277",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "iPhone 4",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 4493,
            "image": {
                "guid": "43RXIVa3yxcBMZoV",
                "huge": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/43RXIVa3yxcBMZoV.huge",
                "id": 370733,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/43RXIVa3yxcBMZoV.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/43RXIVa3yxcBMZoV.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/43RXIVa3yxcBMZoV.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/43RXIVa3yxcBMZoV",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/43RXIVa3yxcBMZoV.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/43RXIVa3yxcBMZoV.thumbnail"
            },
            "locale": "en",
            "modified_date": 1447088531,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 385089,
            "subject": "Pentalobe Screws",
            "summary": "5-point Pentalobe screws replacement.",
            "title": "iPhone 4 Pentalobe Screws Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Pentalobe+Screws+Replacement\/4493",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "iPhone 4",
            "dataType": "guide",
            "flags": [],
            "guideid": 4359,
            "image": {
                "guid": "LcuqfoHDh5pxKqat",
                "huge": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/LcuqfoHDh5pxKqat.huge",
                "id": 81840,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/LcuqfoHDh5pxKqat.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/LcuqfoHDh5pxKqat.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/LcuqfoHDh5pxKqat.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/LcuqfoHDh5pxKqat",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/LcuqfoHDh5pxKqat.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/LcuqfoHDh5pxKqat.thumbnail"
            },
            "locale": "en",
            "modified_date": 1424134328,
            "prereq_modified_date": 1449049119,
            "public": true,
            "revisionid": 299451,
            "subject": "Cellular Antenna",
            "summary": "Replace your iPhone 4's cellular antenna.",
            "title": "iPhone 4 Cellular Antenna Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4+Cellular+Antenna+Replacement\/4359",
            "userid": 19,
            "username": "Andrew Bookholt"
        },
        {
            "category": "iPhone 4S",
            "dataType": "guide",
            "flags": [],
            "guideid": 7351,
            "image": {
                "guid": "RLUsjJBlrEQ6Elaw",
                "huge": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/RLUsjJBlrEQ6Elaw.huge",
                "id": 142279,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/RLUsjJBlrEQ6Elaw.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/RLUsjJBlrEQ6Elaw.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/RLUsjJBlrEQ6Elaw.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/RLUsjJBlrEQ6Elaw",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/RLUsjJBlrEQ6Elaw.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/RLUsjJBlrEQ6Elaw.thumbnail"
            },
            "locale": "en",
            "modified_date": 1446043848,
            "prereq_modified_date": 1454539401,
            "public": true,
            "revisionid": 385347,
            "subject": "Home Button Ribbon Cable",
            "summary": "Replace a broken home button ribbon cable on your iPhone 4S.",
            "title": "iPhone 4S Home Button Ribbon Cable Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+4S+Home+Button+Ribbon+Cable+Replacement\/7351",
            "userid": 18,
            "username": "Walter Galan"
        },
        {
            "category": "iPhone 1st Generation",
            "dataType": "guide",
            "flags": [],
            "guideid": 619,
            "image": {
                "guid": "aq5biaFe5OKGLGOC",
                "id": 4353,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/aq5biaFe5OKGLGOC.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/aq5biaFe5OKGLGOC.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/aq5biaFe5OKGLGOC.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/aq5biaFe5OKGLGOC",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/aq5biaFe5OKGLGOC.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/aq5biaFe5OKGLGOC.thumbnail"
            },
            "locale": "en",
            "modified_date": 1444776645,
            "prereq_modified_date": 1444770763,
            "public": true,
            "revisionid": 162951,
            "subject": "Case",
            "summary": "",
            "title": "iPhone 1st Generation Case Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+1st+Generation+Case+Replacement\/619",
            "userid": 17,
            "username": "Miroslav Djuric"
        },
        {
            "category": "iPhone 1st Generation",
            "dataType": "guide",
            "flags": [],
            "guideid": 442,
            "image": {
                "guid": "NNixfo6Zm1w31LZB",
                "id": 20812,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/NNixfo6Zm1w31LZB.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/NNixfo6Zm1w31LZB.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/NNixfo6Zm1w31LZB.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/NNixfo6Zm1w31LZB",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/NNixfo6Zm1w31LZB.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/NNixfo6Zm1w31LZB.thumbnail"
            },
            "locale": "en",
            "modified_date": 1444776888,
            "prereq_modified_date": 1444770763,
            "public": true,
            "revisionid": 164825,
            "subject": "Headphone Jack",
            "summary": "",
            "title": "iPhone 1st Generation Headphone Jack Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+1st+Generation+Headphone+Jack+Replacement\/442",
            "userid": 1,
            "username": "iRobot"
        },
        {
            "dataType": "wiki",
            "display_title": "iPhone 4 Repair",
            "image": {
                "guid": "qV2UinVhSchxgPGo",
                "huge": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qV2UinVhSchxgPGo.huge",
                "id": 242904,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qV2UinVhSchxgPGo.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qV2UinVhSchxgPGo.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qV2UinVhSchxgPGo.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qV2UinVhSchxgPGo",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qV2UinVhSchxgPGo.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/qV2UinVhSchxgPGo.thumbnail"
            },
            "namespace": "CATEGORY",
            "summary": "Fourth generation iPhone. Repair is straightforward, but the front glass and LCD must be replaced as a unit. GSM \/ 8, 16, or 32 GB capacity \/ Model A1332 \/ Black and White.",
            "text": "Fourth generation iPhone. Repair is straightforward, but the front glass and LCD must be replaced as a unit. GSM \/ 8, 16, or 32 GB capacity \/ Model A1332 \/ Black and White.",
            "title": "iPhone 4",
            "url": "https:\/\/www.ifixit.com\/Device\/iPhone_4",
            "wikiid": 1198
        },
        {
            "category": "iPhone 1st Generation",
            "dataType": "guide",
            "flags": [],
            "guideid": 446,
            "image": {
                "guid": "EMeTMarC1LOGhNZu",
                "id": 4466,
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/EMeTMarC1LOGhNZu.large",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/EMeTMarC1LOGhNZu.medium",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/EMeTMarC1LOGhNZu.mini",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/EMeTMarC1LOGhNZu",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/EMeTMarC1LOGhNZu.standard",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/EMeTMarC1LOGhNZu.thumbnail"
            },
            "locale": "en",
            "modified_date": 1444775716,
            "prereq_modified_date": 1444776645,
            "public": true,
            "revisionid": 163174,
            "subject": "Communications Board",
            "summary": "",
            "title": "iPhone 1st Generation Communications Board Replacement",
            "type": "replacement",
            "url": "https:\/\/www.ifixit.com\/Guide\/iPhone+1st+Generation+Communications+Board+Replacement\/446",
            "userid": 1,
            "username": "iRobot"
        }
    ]
}
```
```
