<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200810082726/https://support.bondtech.se/api/2.0/doc/Guides from 2020-08-10. Text and pictures belong to Bondtech AB.

# API v2.0 - Guides Documentation - Step By Step Guides

# Guides

Create, edit, delete and list guides and guide steps

### GET /guides

Returns a list of all public guides, sorted by guideid.

#### Query Parameters

guideids — Optional — *array*
:   Comma-delimited list of guideids identifying the guides to return.

filter — Optional — *enum*
:   Return only guides of the specified type.

    **Possible Values:**

    * replacement
    * installation
    * repair
    * disassembly
    * teardown
    * technique
    * maintenance

order — Optional — *enum*
:   Return the guides in ascending or descending order by guideid.

    **Possible Values:**

    * ASC
    * DESC

offset — Optional — *integer*
:   The number of guides to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of guides to include in the response. Range: [1, 200]. Defaults to 20.

modifiedSince — Optional — *integer*
:   The earliest modified date for a guide to include in a response. Corresponds to a UNIX timestamp.

includePrivate — Optional — *boolean* —
:   If set, and Admin authentication is provided, return all guides, public and private.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 1,
        "image": {
            "id": 233435,
            "large": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He",
            "standard": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.thumbnail"
        },
        "locale": "en",
        "modified_date": 1364409983.53,
        "prereq_modified_date": 0,
        "public": true,
        "revisionid": 138783,
        "subject": "Keyboard",
        "title": "Installing PowerBook G3 Wallstreet Keyboard",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Keyboard\/1",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 2,
        "image": {
            "id": 67930,
            "large": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn",
            "standard": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.thumbnail"
        },
        "locale": "en",
        "modified_date": 1313383858.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42920,
        "subject": "Heat Shield",
        "title": "Installing PowerBook G3 Wallstreet Heat Shield",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Heat+Shield\/2",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [
            "GUIDE_PREREQ_ONLY"
        ],
        "guideid": 3,
        "image": {
            "id": 9,
            "large": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe",
            "standard": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.thumbnail"
        },
        "locale": "en",
        "modified_date": 1296248669.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 53354,
        "subject": "Hard Drive",
        "title": "Installing PowerBook G3 Wallstreet Hard Drive",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Hard+Drive\/3",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 4,
        "image": {
            "id": 12,
            "large": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS",
            "standard": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.thumbnail"
        },
        "locale": "en",
        "modified_date": 1300313343.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 59689,
        "subject": "Hard Drive Replacement",
        "title": "PowerBook G3 Wallstreet Hard Drive Replacement",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/PowerBook+G3+Wallstreet+Hard+Drive+Replacement\/4",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 5,
        "image": {
            "id": 14,
            "large": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg",
            "standard": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287171215.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42928,
        "subject": "Processor",
        "title": "Installing PowerBook G3 Wallstreet Processor",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Processor\/5",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 6,
        "image": {
            "id": 15,
            "large": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww",
            "standard": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287171247.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42929,
        "subject": "RAM",
        "title": "Installing PowerBook G3 Wallstreet RAM",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+RAM\/6",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 7,
        "image": {
            "id": 16,
            "large": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1",
            "standard": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287170821.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42923,
        "subject": "Modem",
        "title": "Installing PowerBook G3 Wallstreet Modem",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Modem\/7",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 8,
        "image": {
            "id": 19,
            "large": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL",
            "standard": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287170476.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42914,
        "subject": "Clutch Cover",
        "title": "Installing PowerBook G3 Wallstreet Clutch Cover",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Clutch+Cover\/8",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 9,
        "image": {
            "id": 21,
            "large": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc",
            "standard": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.thumbnail"
        },
        "locale": "en",
        "modified_date": 1307719206.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42916,
        "subject": "Display",
        "title": "Installing PowerBook G3 Wallstreet Display",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Display\/9",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 10,
        "image": {
            "id": 26,
            "large": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB",
            "standard": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287171283.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42930,
        "subject": "Upper Case",
        "title": "Installing PowerBook G3 Wallstreet Upper Case",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Upper+Case\/10",
        "userid": 1,
        "username": "iRobot"
    }
]
```
```

### GET /guides/featured

Returns a list of featured guides. Featured guides are determined by the GUIDE\_STARRED and GUIDE\_FEATURED\_STUDENT flags.

#### Query Parameters

offset — Optional — *integer*
:   The number of guides to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of guides to include in the response. Range: [1, 200]. Defaults to 20.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 1,
        "image": {
            "id": 233435,
            "large": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He",
            "standard": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/ZVym3xZncXLlv6He.thumbnail"
        },
        "locale": "en",
        "modified_date": 1364409983.53,
        "prereq_modified_date": 0,
        "public": true,
        "revisionid": 138783,
        "subject": "Keyboard",
        "title": "Installing PowerBook G3 Wallstreet Keyboard",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Keyboard\/1",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 2,
        "image": {
            "id": 67930,
            "large": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn",
            "standard": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/fUrcSFLNFxKNZSrn.thumbnail"
        },
        "locale": "en",
        "modified_date": 1313383858.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42920,
        "subject": "Heat Shield",
        "title": "Installing PowerBook G3 Wallstreet Heat Shield",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Heat+Shield\/2",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [
            "GUIDE_PREREQ_ONLY"
        ],
        "guideid": 3,
        "image": {
            "id": 9,
            "large": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe",
            "standard": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/hpPYFfAnj3ZPnfbe.thumbnail"
        },
        "locale": "en",
        "modified_date": 1296248669.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 53354,
        "subject": "Hard Drive",
        "title": "Installing PowerBook G3 Wallstreet Hard Drive",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Hard+Drive\/3",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 4,
        "image": {
            "id": 12,
            "large": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS",
            "standard": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/m31EkTX1RMnUPWqS.thumbnail"
        },
        "locale": "en",
        "modified_date": 1300313343.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 59689,
        "subject": "Hard Drive Replacement",
        "title": "PowerBook G3 Wallstreet Hard Drive Replacement",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/PowerBook+G3+Wallstreet+Hard+Drive+Replacement\/4",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 5,
        "image": {
            "id": 14,
            "large": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg",
            "standard": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/whhqVo1IJxLAghCg.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287171215.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42928,
        "subject": "Processor",
        "title": "Installing PowerBook G3 Wallstreet Processor",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Processor\/5",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 6,
        "image": {
            "id": 15,
            "large": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww",
            "standard": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/5SnglcrpkIQTWpww.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287171247.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42929,
        "subject": "RAM",
        "title": "Installing PowerBook G3 Wallstreet RAM",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+RAM\/6",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 7,
        "image": {
            "id": 16,
            "large": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1",
            "standard": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/dN2wCAGSMDTfGLO1.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287170821.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42923,
        "subject": "Modem",
        "title": "Installing PowerBook G3 Wallstreet Modem",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Modem\/7",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 8,
        "image": {
            "id": 19,
            "large": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL",
            "standard": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/Ts1mwcxxAFYYEjHL.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287170476.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42914,
        "subject": "Clutch Cover",
        "title": "Installing PowerBook G3 Wallstreet Clutch Cover",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Clutch+Cover\/8",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 9,
        "image": {
            "id": 21,
            "large": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc",
            "standard": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/GnRhP4wvMpOmcaWc.thumbnail"
        },
        "locale": "en",
        "modified_date": 1307719206.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42916,
        "subject": "Display",
        "title": "Installing PowerBook G3 Wallstreet Display",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Display\/9",
        "userid": 1,
        "username": "iRobot"
    },
    {
        "category": "PowerBook G3 Wallstreet",
        "dataType": "guide",
        "flags": [],
        "guideid": 10,
        "image": {
            "id": 26,
            "large": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB",
            "standard": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/26Z4oolA3kFDePoB.thumbnail"
        },
        "locale": "en",
        "modified_date": 1287171283.53,
        "prereq_modified_date": 1364409983.53,
        "public": true,
        "revisionid": 42930,
        "subject": "Upper Case",
        "title": "Installing PowerBook G3 Wallstreet Upper Case",
        "type": "installation",
        "url": "http:\/\/www.ifixit.com\/Guide\/Installing+PowerBook+G3+Wallstreet+Upper+Case\/10",
        "userid": 1,
        "username": "iRobot"
    }
]
```
```

### GET /guides/{guideid}

Returns a comprehensive list of attributes about a guide.

#### Route Parameters

guideid — Required — *integer*
:   Unique identifier of the guide to return.

#### Query Parameters

excludePrerequisiteSteps — Optional — *boolean*
:   If set, the response will not include steps from prerequisite guides. By default prerequisite guides' steps are inlined with the current guide's steps.

unpatrolled — Optional — *boolean*
:   If set, the guide will include unpatrolled edits if any exist. Edits must be performed using this version of the guide. Defaults to false.

type — Optional — *string*
:   Possible values: JSON or XML. Both encapsulate the same data, but JSON is optimized for web use while XML is similar to [oManual format](http://oManual.com/documentation.php). Defaults to JSON.

langid — Optional — *string* —
:   langid of the language to retrieve (default's to site's default language, one of: en,de,it,fr,...)

machineTranslateLangid — Optional — *string*
:   langid of the language to machine translate into (one of: en,de,it,fr,...). If not specified, the guide will not be machine translated.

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

### POST /guides

Create a new guide

#### Request Body

category — Required — *string*
:   The category of the guide. A list of categories can be retrieved from the categories endpoints. Case sensitive.

type — Required — *enum*
:   The type of procedure the guide explains. Acceptable values are based on the site's guide-types setting.

    **Possible Values:**

    * replacement
    * installation
    * repair
    * disassembly
    * teardown
    * technique
    * maintenance

subject — Optional — *string*
:   The subject of the guide. This field is only used for some guide types.

title — Optional — *string*
:   Custom guide title. If not set, a default title is generated using the guide type, category, and subject.

summary — Optional — *string*
:   Short description of the guide. Must be less than 156 characters.

introduction — Optional — *string*
:   Introduction text for the guide. Must be less than 50 lines.

flags — Optional — *array*
:   List of flagids to apply to the guide e.g. GUIDE\_IN\_PROGRESS. See the [Flags page](../../../../Info/Flags/README.md#Section_Guide_Flags) for a list of acceptable values as well as our [flags documentation](https://help.dozuki.com/Help/About_Flags) for more information. The [user flags endpoint](../Users/README.md#get-flags-this-user-can-modify.) can be used to retrieve a list of flags the current user can add and remove. Note: Some flags are automatically added to guides upon creation.

conclusion — Optional — *string*
:   Conclusion text of the guide.

time\_required\_min — Optional — *int*
:   Estimated minimum amount of time required to complete the guide.

time\_required\_max — Optional — *int*
:   Estimated maximum amount of time required to complete the guide.

difficulty — Optional — *enum*
:   Estimated difficulty of the guide.

    **Possible Values:**

    * Very easy
    * Easy
    * Moderate
    * Difficult
    * Very difficult

image — Optional — *int*
:   imageid to set as the main image for this guide. The image must be available in the user's [media manager](../Users/README.md#get-user's-images).

prerequisites — Optional — *array*
:   Array of guideids to make prerequisites for this guide.

prerequisite\_releases — Optional — *array of objects*
:   Array of guideids and releaseids to use as prerequisites for this guide. This is only available if the Release Versions feature is enabled.

    * **guideid**— Required int. The guideid.
    * **releaseid**— Required int. The releaseid for the guide. null indicates to always use the most recent release.

documents — Optional — *array*
:   Array of documentids to attach to this guide. All new documents must be in the [media manager](https://support.bondtech.se/Help/Uploading_Media).

featured\_documentid — Optional — *int*
:   The documentid of a document to be inlined on a guide. Must be included in the list of documents for a given guide.

public — Optional — *boolean*
:   Set the guide to public or private. Can also be set through PUT /guide/{guideid}/public and DELETE /guide/{guideid}/public

parts — Optional — *array of objects*
:   Array of parts used on this guide.

    * **name**— Required string. The part name e.g. "IR LED".
    * **type**— Optional string. The type of part e.g. "Red".
    * **quantity**— Optional integer. How many of this part are needed for the guide. Must be positive.
    * **notes**— Optional string. Additional notes that are specific to the part's use on this guide.
    * **featured**— Optional boolean. The first part in the list can be featured which results in it being displayed more prominently.
    * **summary**— Optional string. If an item page doesn't exist for this part, it is created with this as the summary.
    * **url**— Optional string. If an item page doesn't exist for this part, it is created with this as the purchase URL.

tools — Optional — *array of objects*
:   Array of tools used on this guide.

    * **name**— Required string. The tool name e.g. "Tweezers".
    * **type**— Optional string. The type of tool e.g. "ESD, Angled".
    * **quantity**— Optional integer. How many of this tool are needed for the guide. Must be positive.
    * **notes**— Optional string. Additional notes that are specific to the tool's use on this guide.
    * **featured**— Optional boolean. The first tool in the list can be featured which results in it being displayed more prominently.
    * **summary**— Optional string. If an item page doesn't exist for this tool, it is created with this as the summary.
    * **url**— Optional string. If an item page doesn't exist for this tool, it is created with this as the purchase URL.

langid — Optional — *string* —
:   langid of the guide (defaults to site's default language, one of: "en", "de", "it", "fr"...)

#### Response

```
Status: 201 Created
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

### PATCH /guides/{guideid}

Updates only the provided fields of an existing guide.

#### Route Parameters

guideid — Required — *integer*
:   Guide to update.

#### Query Parameters

revisionid — Required — *integer*
:   Current revisionid of the guide.

#### Request Body

category — Optional — *string*
:   The category of the guide. A list of categories can be retrieved from the categories endpoints. Case sensitive.

type — Optional — *enum*
:   The type of procedure the guide explains. Acceptable values are based on the site's guide-types setting.

    **Possible Values:**

    * replacement
    * installation
    * repair
    * disassembly
    * teardown
    * technique
    * maintenance

subject — Optional — *string*
:   The subject of the guide. This field is only used for some guide types.

title — Optional — *string*
:   Custom guide title. If not set, a default title is generated using the guide type, category, and subject.

summary — Optional — *string*
:   Short description of the guide. Must be less than 156 characters.

introduction — Optional — *string*
:   Introduction text for the guide. Must be less than 50 lines.

flags — Optional — *array*
:   List of flagids to apply to the guide e.g. GUIDE\_IN\_PROGRESS. See the [Flags page](../../../../Info/Flags/README.md#Section_Guide_Flags) for a list of acceptable values as well as our [flags documentation](https://help.dozuki.com/Help/About_Flags) for more information. The [user flags endpoint](../Users/README.md#get-flags-this-user-can-modify.) can be used to retrieve a list of flags the current user can add and remove.

conclusion — Optional — *string*
:   Conclusion text of the guide.

time\_required — Optional — *string*
:   Estimated amount of time required to complete the guide. The maximum allowed length is 128 characters.

difficulty — Optional — *enum*
:   Estimated difficulty of the guide.

    **Possible Values:**

    * Very easy
    * Easy
    * Moderate
    * Difficult
    * Very difficult

image — Optional — *int*
:   imageid to set as the main image for this guide. The image must be available in the user's [media manager](../Users/README.md#get-user's-images).

prerequisites — Optional — *array*
:   Array of guideids to make prerequisites for this guide.

prerequisite\_releases — Optional — *array of objects*
:   Array of guideids and releaseids to use as prerequisites for this guide. This is only available if the Release Versions feature is enabled.

    * **guideid**— Required int. The guideid.
    * **releaseid**— Required int. The releaseid for the guide. null indicates to always use the most recent release.

documents — Optional — *array*
:   Array of documentids to attach to this guide. All new documents must be in the [media manager](https://support.bondtech.se/Help/Uploading_Media).

featured\_documentid — Optional — *int*
:   The documentid of a document to be inlined on a guide. Must be included in the list of documents for a given guide.

public — Optional — *boolean*
:   Set the guide to public or private. Can also be set through PUT /guide/{guideid}/public and DELETE /guide/{guideid}/public

parts — Optional — *array of objects*
:   Array of parts used on this guide.

    * **name**— Required string. The part name e.g. "IR LED".
    * **type**— Optional string. The type of part e.g. "Red".
    * **quantity**— Optional integer. How many of this part are needed for the guide. Must be positive.
    * **notes**— Optional string. Additional notes that are specific to the part's use on this guide.
    * **featured**— Optional boolean. The first part in the list can be featured which results in it being displayed more prominently.
    * **summary**— Optional string. If an item page doesn't exist for this part, it is created with this as the summary.
    * **url**— Optional string. If an item page doesn't exist for this part, it is created with this as the purchase URL.

tools — Optional — *array of objects*
:   Array of tools used on this guide.

    * **name**— Required string. The tool name e.g. "Tweezers".
    * **type**— Optional string. The type of tool e.g. "ESD, Angled".
    * **quantity**— Optional integer. How many of this tool are needed for the guide. Must be positive.
    * **notes**— Optional string. Additional notes that are specific to the tool's use on this guide.
    * **featured**— Optional boolean. The first tool in the list can be featured which results in it being displayed more prominently.
    * **summary**— Optional string. If an item page doesn't exist for this tool, it is created with this as the summary.
    * **url**— Optional string. If an item page doesn't exist for this tool, it is created with this as the purchase URL.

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

### DELETE /guides/{guideid}

Permanently delete a guide

#### Route Parameters

guideid — Required — *integer*
:   The guideid of the guide to delete.

#### Query Parameters

revisionid — Required — *integer*
:   Current revisionid of the guide.

#### Response

```
Status: 204 No Content
```

### PUT /guides/{guideid}/completed

Mark a guide as completed for the currently authenticated user. This action gives reputation to the primary author of this guide. This action can only be performed once per guide and is rate limited to prevent spamming.

#### Route Parameters

guideid — Required — *integer*
:   The guideid of the guide to complete.

#### Request Body

langid — Optional — *string*
:   langid of the guide (defaults to source language), one of: "en", "de", "it", "fr"...)

#### Response

```
Status: 204 No Content
```

### DELETE /guides/{guideid}/completed

Uncomplete a previously completed guide.

#### Route Parameters

guideid — Required — *integer*
:   The guideid of the guide to uncomplete.

#### Response

```
Status: 204 No Content
```

### PUT /guides/{guideid}/public

Make a guide public

#### Route Parameters

guideid — Required — *integer*
:   The guideid of the guide to make public.

#### Query Parameters

revisionid — Required — *integer*
:   Current revisionid of the guide.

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

### DELETE /guides/{guideid}/public

Make a guide private

#### Route Parameters

guideid — Required — *integer*
:   The guideid of the guide to make private.

#### Query Parameters

revisionid — Required — *integer*
:   Current revisionid of the guide.

#### Response

```
Status: 200 Success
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

### POST /guides/{guideid}/steps

Add a step to an existing guide.

#### Route Parameters

guideid — Required — *integer*
:   Add a step to this guide.

#### Request Body

lines — Required — *array of objects*
:   Array of line objects that make up the text content of the step. Must be at least 1 line and at most 8 lines per step. Each line object contains:

    * **text**— Step content. Each line must have at least one character and at most 350 characters.
    * **bullet**— Bullet color or special icon. Special icons are used to denote the line as containing special or important information. Possible values: black, red, orange, yellow, light\_blue, blue, green, violet, icon\_note, icon\_caution, icon\_reminder.
    * **level**— Line indentation level. Each line can be indented at most one more level than the previous line. Minimum of 0 and maximum of 2.

orderby — Required — *int*
:   Position of the step within the guide. Steps are 1-indexed so possible values are between 1 and COUNT(steps) + 1. Inserting a step in the middle of other steps automatically changes the later steps' orderby values.

media — Optional — *object*
:   Media for this step.

    * **type**— Type of media contained in this step. Can be IMAGE or VIDEO.
    * **data**— If the media type is IMAGE, this must be an array of imageids. If the media type is VIDEO, this must be a single videoid. All new media being attached must be present in the /user/media/images or /user/media/videos endpoint for the current user. This ensures that the user is the owner of the media and that they are not attached to any other steps. Non 4:3 ratio images are cropped upon saving. As a result, a different imageid is saved on the step than the one that is provided if the image does not have a 4:3 aspect ratio.

    Example

    ```
    ```
    {
        "type": "IMAGE",
        "data": [
            1,
            234,
            552552
        ]
    }
    ```
    ```

title — Optional — *string*
:   Optional custom title for the step. Defaults to an empty string which is displayed as "Step #{orderby}".

#### Response

```
Status: 201 Created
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

### PATCH /guides/{guideid}/steps/{stepid}

Edit a guide step

#### Route Parameters

guideid — Required — *integer*
:   Guide that the step belongs to.

stepid — Required — *integer*
:   Step to edit.

#### Query Parameters

revisionid — Required — *integer*
:   Current **step** revisionid.

#### Request Body

lines — Optional — *array of objects*
:   Array of line objects that make up the text content of the step. Must be at least 1 line and at most 8 lines per step. Each line object contains:

    * **text**— Step content. Each line must have at least one character and at most 350 characters.
    * **bullet**— Bullet color or special icon. Special icons are used to denote the line as containing special or important information. Possible values: black, red, orange, yellow, light\_blue, blue, green, violet, icon\_note, icon\_caution, icon\_reminder.
    * **level**— Line indentation level. Each line can be indented at most one more level than the previous line. Minimum of 0 and maximum of 2.

media — Optional — *object*
:   Media for this step.

    * **type**— Type of media contained in this step. Can be IMAGE or VIDEO.
    * **data**— If the media type is IMAGE, this must be an array of imageids. If the media type is VIDEO, this must be a single videoid. All new media being attached must be present in the /user/media/images or /user/media/videos endpoint for the current user. This ensures that the user is the owner of the media and that they are not attached to any other steps. Non 4:3 ratio images are cropped upon saving. As a result, a different imageid is saved on the step than the one that is provided if the image does not have a 4:3 aspect ratio.

    Example

    ```
    ```
    {
        "type": "IMAGE",
        "data": [
            1,
            234,
            552552
        ]
    }
    ```
    ```

title — Optional — *string*
:   Optional custom title for the step. Defaults to an empty string which is displayed as "Step #{orderby}".

#### Response

```
Status: 200 OK
```

```
```
{
    "guideid": 3550,
    "lines": [
        {
            "bullet": "black",
            "level": 0,
            "lineid": 153663,
            "text_raw": "Stick the thermal pads down against the RAM chips on the bottom of the board.",
            "text_rendered": "Stick the thermal pads down against the RAM chips on the bottom of the board."
        },
        {
            "bullet": "icon_note",
            "level": 1,
            "lineid": 153664,
            "text_raw": "The thermal pads included in your kit might be slightly different colors than those pictured.",
            "text_rendered": "The thermal pads included in your kit might be slightly different colors than those pictured."
        },
        {
            "bullet": "black",
            "level": 0,
            "lineid": 153665,
            "text_raw": "Reinstall the motherboard back into the chassis and reassemble your Xbox 360.",
            "text_rendered": "Reinstall the motherboard back into the chassis and reassemble your Xbox 360."
        }
    ],
    "media": {
        "data": [
            {
                "id": 65245,
                "large": "https:\/\/www.ifixit.com\/igi\/bXQbTKTEZWw4Ji3M.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/bXQbTKTEZWw4Ji3M.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/bXQbTKTEZWw4Ji3M.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/bXQbTKTEZWw4Ji3M",
                "standard": "https:\/\/www.ifixit.com\/igi\/bXQbTKTEZWw4Ji3M.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/bXQbTKTEZWw4Ji3M.thumbnail"
            },
            {
                "id": 65058,
                "large": "https:\/\/www.ifixit.com\/igi\/WHG5MVHuOFHYCVi5.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/WHG5MVHuOFHYCVi5.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/WHG5MVHuOFHYCVi5.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/WHG5MVHuOFHYCVi5",
                "standard": "https:\/\/www.ifixit.com\/igi\/WHG5MVHuOFHYCVi5.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/WHG5MVHuOFHYCVi5.thumbnail"
            },
            {
                "id": 111504,
                "large": "https:\/\/www.ifixit.com\/igi\/5asNXlV3uriBgaPW.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/5asNXlV3uriBgaPW.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/5asNXlV3uriBgaPW.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/5asNXlV3uriBgaPW",
                "standard": "https:\/\/www.ifixit.com\/igi\/5asNXlV3uriBgaPW.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/5asNXlV3uriBgaPW.thumbnail"
            }
        ],
        "type": "image"
    },
    "orderby": 10,
    "revisionid": 96390,
    "stepid": 16991,
    "title": ""
}
```
```

### DELETE /guides/{guideid}/steps/{stepid}

Remove a guide step

#### Route Parameters

guideid — Required — *integer*
:   Guide that the step belongs to.

stepid — Required — *integer*
:   Step to delete.

#### Query Parameters

revisionid — Required — *integer*
:   Current **step** revisionid.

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

### PUT /guides/{guideid}/steporder

Reorder guide steps.

#### Route Parameters

guideid — Required — *integer*
:   Guide whose steps should be reordered.

#### Query Parameters

revisionid — Required — *integer*
:   Current revisionid of the guide.

#### Request Body

stepids — Required — *array*
:   Array of stepids in the order to set them to. Cannot add or remove steps - must be the same set as the current set of stepids. **Note:** cannot reorder steps from a prerequisite guide. You can get the list of steps for the given guide without prerequisite steps by providing the excludePrerequisiteSteps query param.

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

### GET /guides/{guideid}/users

List users allowed to view a private guide.

#### Route Parameters

guideid — Required — *integer*
:   Private guide for which to get users.

#### Response

```
Status: 200 OK
```

```
```
{
    "users": [
        {
            "userid": 84700,
            "username": "Sterling Hirsh",
            "join_date": null,
            "image": {
                "id": 279256,
                "guid": "H3reiZJU5qcqYDss",
                "mini": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.thumbnail",
                "medium": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.medium",
                "original": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss"
            },
            "teams": [
                1345,
                1
            ],
            "reputation": 3172,
            "url": "https:\/\/www.ifixit.com\/User\/84700\/Sterling+Hirsh"
        },
        {
            "userid": 102027,
            "username": "rab777hp",
            "join_date": 1258450962,
            "image": {
                "id": 4337,
                "guid": "hS6gfN6HuDRFggUY",
                "mini": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.thumbnail",
                "original": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY"
            },
            "teams": [
                273
            ],
            "reputation": 17892,
            "url": "https:\/\/www.ifixit.com\/User\/102027\/rab777hp"
        }
    ]
}
```
```

### PUT /guides/{guideid}/users/{userid}

Add a user allowed to view a private guide.

#### Route Parameters

guideid — Required — *integer*
:   Private guide for which to add a user.

userid — Required — *integer*
:   User to add to allowed guide users.

#### Response

```
Status: 201 OK
```

```
```
{
    "users": [
        {
            "userid": 84700,
            "username": "Sterling Hirsh",
            "join_date": null,
            "image": {
                "id": 279256,
                "guid": "H3reiZJU5qcqYDss",
                "mini": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.thumbnail",
                "medium": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.medium",
                "original": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss"
            },
            "teams": [
                1345,
                1
            ],
            "reputation": 3172,
            "url": "https:\/\/www.ifixit.com\/User\/84700\/Sterling+Hirsh"
        },
        {
            "userid": 102027,
            "username": "rab777hp",
            "join_date": 1258450962,
            "image": {
                "id": 4337,
                "guid": "hS6gfN6HuDRFggUY",
                "mini": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.thumbnail",
                "original": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY"
            },
            "teams": [
                273
            ],
            "reputation": 17892,
            "url": "https:\/\/www.ifixit.com\/User\/102027\/rab777hp"
        }
    ]
}
```
```

### DELETE /guides/{guideid}/users/{userid}

Remove a user allowed to view a private guide.

#### Route Parameters

guideid — Required — *integer*
:   Private guide for which to remove a user.

userid — Required — *integer*
:   User to remove from allowed guide users.

#### Response

```
Status: 200 OK
```

```
```
{
    "users": [
        {
            "userid": 84700,
            "username": "Sterling Hirsh",
            "join_date": null,
            "image": {
                "id": 279256,
                "guid": "H3reiZJU5qcqYDss",
                "mini": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.thumbnail",
                "medium": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss.medium",
                "original": "https:\/\/www.ifixit.com\/igi\/H3reiZJU5qcqYDss"
            },
            "teams": [
                1345,
                1
            ],
            "reputation": 3172,
            "url": "https:\/\/www.ifixit.com\/User\/84700\/Sterling+Hirsh"
        },
        {
            "userid": 102027,
            "username": "rab777hp",
            "join_date": 1258450962,
            "image": {
                "id": 4337,
                "guid": "hS6gfN6HuDRFggUY",
                "mini": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.thumbnail",
                "original": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY"
            },
            "teams": [
                273
            ],
            "reputation": 17892,
            "url": "https:\/\/www.ifixit.com\/User\/102027\/rab777hp"
        }
    ]
}
```
```

### GET /guides/{guideid}/teams

Get a list of teams that can view this guide. If a guide is private, teams added by authorized users can view the guide.

#### Route Parameters

guideid — Required — *integer*
:   Guide for which to get teams.

#### Response

```
Status: 200 OK
```

```
```
{
    "guideTeams": [
        {
            "teamid": 1,
            "image": {
                "id": 282532,
                "guid": "TS66OmLjO4QAsbrB",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.mini",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.thumbnail",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.standard",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.medium",
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.large",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB"
            },
            "name": "iFixit",
            "description": "We're just some folks with repair on our minds...",
            "owner": 2,
            "location": "35.26852,-120.669644",
            "reputation": 868050,
            "member_count": 73
        }
    ],
    "canIViewGuide": true,
    "canIEditGuide": true,
    "canIChangeGuidePrivacy": true
}
```
```

### PUT /guides/{guideid}/teams/{teamid}

Add a team that is allowed to view this private guide.

#### Route Parameters

guideid — Required — *integer*
:   Private guide for which to add a team.

teamid — Required — *integer*
:   Team to add to allowed guide teams.

#### Response

```
Status: 201 Created
```

```
```
{
    "guideTeams": [
        {
            "teamid": 1,
            "image": {
                "id": 282532,
                "guid": "TS66OmLjO4QAsbrB",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.mini",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.thumbnail",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.standard",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.medium",
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.large",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB"
            },
            "name": "iFixit",
            "description": "We're just some folks with repair on our minds...",
            "owner": 2,
            "location": "35.26852,-120.669644",
            "reputation": 868050,
            "member_count": 73
        }
    ],
    "canIViewGuide": true,
    "canIEditGuide": true,
    "canIChangeGuidePrivacy": true
}
```
```

### DELETE /guides/{guideid}/teams/{teamid}

No longer allow a specified team to view a guide.

#### Route Parameters

guideid — Required — *integer*
:   Private guide for which to remove a team.

teamid — Required — *integer*
:   Team to remove from allowed guide teams.

#### Response

```
Status: 200 OK
```

```
```
{
    "guideTeams": [
        {
            "teamid": 1,
            "image": {
                "id": 282532,
                "guid": "TS66OmLjO4QAsbrB",
                "mini": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.mini",
                "thumbnail": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.thumbnail",
                "standard": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.standard",
                "medium": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.medium",
                "large": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB.large",
                "original": "https:\/\/d3nevzfk7ii3be.cloudfront.net\/igi\/TS66OmLjO4QAsbrB"
            },
            "name": "iFixit",
            "description": "We're just some folks with repair on our minds...",
            "owner": 2,
            "location": "35.26852,-120.669644",
            "reputation": 868050,
            "member_count": 73
        }
    ],
    "canIViewGuide": true,
    "canIEditGuide": true,
    "canIChangeGuidePrivacy": true
}
```
```

### GET /guides/releases

Show all release versions sorted by creation date.

#### Query Parameters

order — Optional — *enum*
:   Return the releases in ascending or descending creation date order. Defaults to 'ASC'.

    **Possible Values:**

    * ASC
    * DESC

offset — Optional — *integer*
:   The number of releases to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of releases to include in the response. Range: [1, 200]. Defaults to 20.

releasedSince — Optional — *integer*
:   Earliest release date to include in the response. Correlates to a UNIX timestamp. Defaults to 0.

createdSince — Optional — *integer*
:   Earliest created date to include in the response. Correlates to a UNIX timestamp. Defaults to 0.

#### Response

```
Status: 200 OK
```

```
```
{
    "releases": [
        {
            "releaseid": 3,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21591,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Scooty",
            "init_date": 1412625850,
            "release_date": 1412625850,
            "notes": "Notes 1",
            "type": "minor"
        },
        {
            "releaseid": 8,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21583,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Biscuit",
            "init_date": 1412726036,
            "release_date": 1412726036,
            "notes": "MAJOR",
            "type": "major"
        },
        {
            "releaseid": 9,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21563,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Nobody",
            "init_date": 1412726057,
            "release_date": 1412827200,
            "notes": "Nothing new.",
            "type": "major"
        },
        {
            "releaseid": 10,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21590,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Scooty 2",
            "init_date": 1412901552,
            "release_date": 1412901552,
            "notes": "These are the next notes.",
            "type": "major"
        },
        {
            "releaseid": 11,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21589,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Title 3",
            "init_date": 1412901872,
            "release_date": 1412901872,
            "notes": "The notes are notes.",
            "type": "minor"
        }
    ]
}
```
```

### DELETE /guides/releases/{releaseid}

Cancel a pending release version. Must be author of release or have admin privileges.

#### Route Parameters

releaseid — Required — *integer*
:   Identifier for release being cancelled.

#### Response

```
Status: 200 OK
```

```
```
{
    "releaseid": 3,
    "guideid": 218,
    "langid": "en",
    "revisionid": 21591,
    "user": {
        "userid": 48,
        "username": "Sterling Hirsh",
        "join_date": 1382567012,
        "image": {
            "id": 10453,
            "guid": "OYOAs11jFhZx6Zll",
            "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
            "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
            "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
            "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
            "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
        },
        "reputation": 1,
        "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
        "teams": []
    },
    "status": "released",
    "title": "Scooty",
    "init_date": 1412625850,
    "release_date": 1412625850,
    "notes": "Notes 1",
    "type": "minor"
}
```
```

### GET /guides/{guideid}/releases

Show all of a guide's release versions in descending release date order.

#### Route Parameters

guideid — Required — *integer*
:   Guide for which to list release versions.

#### Query Parameters

order — Optional — *enum*
:   Return the releases in ascending or descending release date order. Defaults to 'DESC'.

    **Possible Values:**

    * ASC
    * DESC

offset — Optional — *integer*
:   The number of releases to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of releases to include in the response. Range: [1, 200]. Defaults to 20.

#### Response

```
Status: 200 OK
```

```
```
{
    "releases": [
        {
            "releaseid": 3,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21591,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Scooty",
            "init_date": 1412625850,
            "release_date": 1412625850,
            "notes": "Notes 1",
            "type": "minor"
        },
        {
            "releaseid": 8,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21583,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Biscuit",
            "init_date": 1412726036,
            "release_date": 1412726036,
            "notes": "MAJOR",
            "type": "major"
        },
        {
            "releaseid": 9,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21563,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Nobody",
            "init_date": 1412726057,
            "release_date": 1412827200,
            "notes": "Nothing new.",
            "type": "major"
        },
        {
            "releaseid": 10,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21590,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Scooty 2",
            "init_date": 1412901552,
            "release_date": 1412901552,
            "notes": "These are the next notes.",
            "type": "major"
        },
        {
            "releaseid": 11,
            "guideid": 218,
            "langid": "en",
            "revisionid": 21589,
            "user": {
                "userid": 48,
                "username": "Sterling Hirsh",
                "join_date": 1382567012,
                "image": {
                    "id": 10453,
                    "guid": "OYOAs11jFhZx6Zll",
                    "mini": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.mini",
                    "thumbnail": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.thumbnail",
                    "standard": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.standard",
                    "medium": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll.medium",
                    "original": "https:\/\/slo.dozuki.com\/igi\/slo\/OYOAs11jFhZx6Zll"
                },
                "reputation": 1,
                "url": "https:\/\/slo.dozuki.com\/User\/48\/Sterling+Hirsh",
                "teams": []
            },
            "status": "released",
            "title": "Title 3",
            "init_date": 1412901872,
            "release_date": 1412901872,
            "notes": "The notes are notes.",
            "type": "minor"
        }
    ]
}
```
```

### POST /guides/releases

Add a new release version for a guide.

#### Request Body

guideid — Required — *integer*
:   Guide for which to add a release version.

title — Required — *string*
:   Title for the release version. Title must be less than or equal to 48 characters long. No other release version on this guide may have the same title.

revisionid — Optional — *int*
:   Revision released by this version. Defaults to the current revisionid.

notes — Optional — *string*
:   Release notes for this version.

release\_date — Optional — *int*
:   Unix timestamp indicating when this version should be released. Versions are released immediately by default.
