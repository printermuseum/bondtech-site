<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200810083951/https://support.bondtech.se/api/2.0/doc/Users from 2020-08-10. Text and pictures belong to Bondtech AB.

# API v2.0 - Users Documentation - Step By Step Guides

# Users

These endpoints provide an interface for interacting with the site's users. If a request URL does not include a {userid} parameter, then the response will be for the currently logged in user. This means that you must pass authentication information with your request. More information can be found under [the Authentication Endpoints](../Authentication/README.md).

### GET /users

List registered users.

#### Query Parameters

offset — Optional — *integer*
:   The number of users to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of users to include in the response. Range: [1, 200]. Defaults to 20.

order — Optional — *enum*
:   Return the users in ascending or descending order by userid.

    **Possible Values:**

    * ASC
    * DESC

joinedSince — Optional — *integer*
:   Earliest UNIX timestamp for users' join date to include in the response.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "userid": 18,
        "username": "Walter Galan",
        "unique_username": "wgalan",
        "join_date": null,
        "image": {
            "id": 277252,
            "guid": "REyQW1dJlBZXNIyW",
            "mini": "https:\/\/www.ifixit.com\/igi\/REyQW1dJlBZXNIyW.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/REyQW1dJlBZXNIyW.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/REyQW1dJlBZXNIyW.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/REyQW1dJlBZXNIyW.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/REyQW1dJlBZXNIyW.large",
            "original": "https:\/\/www.ifixit.com\/igi\/REyQW1dJlBZXNIyW"
        },
        "reputation": 317962,
        "url": "https:\/\/www.ifixit.com\/User\/18\/Walter+Galan",
        "teams": [
            1
        ],
        "privileges": [
            "Admin"
        ]
    },
    {
        "userid": 19,
        "username": "Andrew Bookholt",
        "unique_username": "andrewbookholt",
        "join_date": null,
        "image": {
            "id": 9769,
            "guid": "NDlElO4KARk2Ky2X",
            "mini": "https:\/\/www.ifixit.com\/igi\/NDlElO4KARk2Ky2X.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/NDlElO4KARk2Ky2X.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/NDlElO4KARk2Ky2X.standard",
            "original": "https:\/\/www.ifixit.com\/igi\/NDlElO4KARk2Ky2X"
        },
        "reputation": 308367,
        "url": "https:\/\/www.ifixit.com\/User\/19\/Andrew+Bookholt",
        "teams": [],
        "privileges": [
            "Author"
        ]
    },
    {
        "userid": 13051,
        "username": "mayer",
        "unique_username": "mayer",
        "join_date": 1262659498,
        "image": {
            "id": 25530,
            "guid": "OMIrOiMJX2X4eJdJ",
            "mini": "https:\/\/www.ifixit.com\/igi\/OMIrOiMJX2X4eJdJ.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/OMIrOiMJX2X4eJdJ.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/OMIrOiMJX2X4eJdJ.standard",
            "original": "https:\/\/www.ifixit.com\/igi\/OMIrOiMJX2X4eJdJ"
        },
        "reputation": 282881,
        "url": "https:\/\/www.ifixit.com\/User\/13051\/mayer",
        "teams": [
            271,
            3233
        ],
        "privileges": [
            "Moderator"
        ]
    },
    {
        "userid": 263105,
        "username": "oldturkey03",
        "unique_username": "oldturkey03",
        "join_date": 1285803928,
        "image": {
            "id": 384612,
            "guid": "elSR6HaMLUFHluUP",
            "mini": "https:\/\/www.ifixit.com\/igi\/elSR6HaMLUFHluUP.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/elSR6HaMLUFHluUP.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/elSR6HaMLUFHluUP.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/elSR6HaMLUFHluUP.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/elSR6HaMLUFHluUP"
        },
        "reputation": 205883,
        "url": "https:\/\/www.ifixit.com\/User\/263105\/oldturkey03",
        "teams": [],
        "privileges": [
            "Moderator"
        ]
    },
    {
        "userid": 104104,
        "username": "Andrew Optimus Goldberg",
        "unique_username": "agoldberg",
        "join_date": 1255774952,
        "image": {
            "id": 277210,
            "guid": "6A4LLSaUeIxLOyBT",
            "mini": "https:\/\/www.ifixit.com\/igi\/6A4LLSaUeIxLOyBT.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/6A4LLSaUeIxLOyBT.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/6A4LLSaUeIxLOyBT.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/6A4LLSaUeIxLOyBT.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/6A4LLSaUeIxLOyBT.large",
            "original": "https:\/\/www.ifixit.com\/igi\/6A4LLSaUeIxLOyBT"
        },
        "reputation": 152724,
        "url": "https:\/\/www.ifixit.com\/User\/104104\/Andrew+Optimus+Goldberg",
        "teams": [
            1
        ],
        "privileges": [
            "Admin"
        ]
    },
    {
        "userid": 85771,
        "username": "machead3",
        "unique_username": "machead3",
        "join_date": 1257437488,
        "image": {
            "id": 13630,
            "guid": "xHUDDLHQV1HOVh5I",
            "mini": "https:\/\/www.ifixit.com\/igi\/xHUDDLHQV1HOVh5I.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/xHUDDLHQV1HOVh5I.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/xHUDDLHQV1HOVh5I.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/xHUDDLHQV1HOVh5I.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/xHUDDLHQV1HOVh5I"
        },
        "reputation": 98335,
        "url": "https:\/\/www.ifixit.com\/User\/85771\/machead3",
        "teams": [
            271
        ],
        "privileges": []
    },
    {
        "userid": 17,
        "username": "Miroslav Djuric",
        "unique_username": "miroslav",
        "join_date": null,
        "image": {
            "id": 277241,
            "guid": "CRgnKw4upTQn2Emj",
            "mini": "https:\/\/www.ifixit.com\/igi\/CRgnKw4upTQn2Emj.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/CRgnKw4upTQn2Emj.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/CRgnKw4upTQn2Emj.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/CRgnKw4upTQn2Emj.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/CRgnKw4upTQn2Emj.large",
            "original": "https:\/\/www.ifixit.com\/igi\/CRgnKw4upTQn2Emj"
        },
        "reputation": 95737,
        "url": "https:\/\/www.ifixit.com\/User\/17\/Miroslav+Djuric",
        "teams": [
            1
        ],
        "privileges": [
            "Admin"
        ]
    },
    {
        "userid": 225663,
        "username": "David Hodson",
        "unique_username": "dhodson",
        "join_date": 1271205582,
        "image": {
            "id": 220858,
            "guid": "WV1nZyAM26RXHku2",
            "mini": "https:\/\/www.ifixit.com\/igi\/WV1nZyAM26RXHku2.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/WV1nZyAM26RXHku2.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/WV1nZyAM26RXHku2.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/WV1nZyAM26RXHku2.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/WV1nZyAM26RXHku2"
        },
        "reputation": 84470,
        "url": "https:\/\/www.ifixit.com\/User\/225663\/David+Hodson",
        "teams": [],
        "privileges": [
            "Author"
        ]
    },
    {
        "userid": 4,
        "username": "Luke Soules",
        "unique_username": "lsoules",
        "join_date": null,
        "image": {
            "id": 277234,
            "guid": "kYipBhTkDKX4aXIY",
            "mini": "https:\/\/www.ifixit.com\/igi\/kYipBhTkDKX4aXIY.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/kYipBhTkDKX4aXIY.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/kYipBhTkDKX4aXIY.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/kYipBhTkDKX4aXIY.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/kYipBhTkDKX4aXIY.large",
            "original": "https:\/\/www.ifixit.com\/igi\/kYipBhTkDKX4aXIY"
        },
        "reputation": 81419,
        "url": "https:\/\/www.ifixit.com\/User\/4\/Luke+Soules",
        "teams": [
            1
        ],
        "privileges": [
            "Admin"
        ]
    },
    {
        "userid": 524640,
        "username": "Sam Lionheart",
        "unique_username": "samlionheart",
        "join_date": 1350625879,
        "image": {
            "id": 277243,
            "guid": "goWW1KSXtt5RIr4A",
            "mini": "https:\/\/www.ifixit.com\/igi\/goWW1KSXtt5RIr4A.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/goWW1KSXtt5RIr4A.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/goWW1KSXtt5RIr4A.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/goWW1KSXtt5RIr4A.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/goWW1KSXtt5RIr4A.large",
            "original": "https:\/\/www.ifixit.com\/igi\/goWW1KSXtt5RIr4A"
        },
        "reputation": 81006,
        "url": "https:\/\/www.ifixit.com\/User\/524640\/Sam+Lionheart",
        "teams": [
            1
        ],
        "privileges": [
            "Admin"
        ]
    },
    {
        "userid": 408812,
        "username": "Dan",
        "unique_username": "dan123",
        "join_date": 1328141345,
        "image": {
            "id": 258235,
            "guid": "LOjtJQssBlF1TuAv",
            "mini": "https:\/\/www.ifixit.com\/igi\/LOjtJQssBlF1TuAv.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/LOjtJQssBlF1TuAv.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/LOjtJQssBlF1TuAv.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/LOjtJQssBlF1TuAv.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/LOjtJQssBlF1TuAv"
        },
        "reputation": 74191,
        "url": "https:\/\/www.ifixit.com\/User\/408812\/Dan",
        "teams": [
            271
        ],
        "privileges": [
            "Moderator"
        ]
    },
    {
        "userid": 68386,
        "username": "rj713",
        "unique_username": "rj713",
        "join_date": 1257436675,
        "image": {
            "id": 98140,
            "guid": "yePN51xZEWErnJf2",
            "mini": "https:\/\/www.ifixit.com\/igi\/yePN51xZEWErnJf2.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/yePN51xZEWErnJf2.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/yePN51xZEWErnJf2.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/yePN51xZEWErnJf2.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/yePN51xZEWErnJf2.large",
            "original": "https:\/\/www.ifixit.com\/igi\/yePN51xZEWErnJf2"
        },
        "reputation": 73821,
        "url": "https:\/\/www.ifixit.com\/User\/68386\/rj713",
        "teams": [
            271
        ],
        "privileges": []
    },
    {
        "userid": 12,
        "username": "Ben Eisenman",
        "unique_username": null,
        "join_date": null,
        "image": {
            "id": 23662,
            "guid": "ROBLtfk2mGuHWZ2P",
            "mini": "https:\/\/www.ifixit.com\/igi\/ROBLtfk2mGuHWZ2P.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/ROBLtfk2mGuHWZ2P.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/ROBLtfk2mGuHWZ2P.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/ROBLtfk2mGuHWZ2P.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/ROBLtfk2mGuHWZ2P"
        },
        "reputation": 73688,
        "url": "https:\/\/www.ifixit.com\/User\/12\/Ben+Eisenman",
        "teams": [],
        "privileges": [
            "Author"
        ]
    },
    {
        "userid": 315778,
        "username": "Jake Devincenzi",
        "unique_username": "jdevincenzi",
        "join_date": 1303159675,
        "image": {
            "id": 277226,
            "guid": "PUoLQGG6FLNy4X5Q",
            "mini": "https:\/\/www.ifixit.com\/igi\/PUoLQGG6FLNy4X5Q.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/PUoLQGG6FLNy4X5Q.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/PUoLQGG6FLNy4X5Q.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/PUoLQGG6FLNy4X5Q.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/PUoLQGG6FLNy4X5Q.large",
            "original": "https:\/\/www.ifixit.com\/igi\/PUoLQGG6FLNy4X5Q"
        },
        "reputation": 67807,
        "url": "https:\/\/www.ifixit.com\/User\/315778\/Jake+Devincenzi",
        "teams": [],
        "privileges": [
            "Author"
        ]
    },
    {
        "userid": 239647,
        "username": "pollytintop",
        "unique_username": "pollytintop",
        "join_date": 1276103160,
        "image": {
            "id": 80047,
            "guid": "NhixNybLOdLrt4po",
            "mini": "https:\/\/www.ifixit.com\/igi\/NhixNybLOdLrt4po.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/NhixNybLOdLrt4po.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/NhixNybLOdLrt4po.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/NhixNybLOdLrt4po.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/NhixNybLOdLrt4po"
        },
        "reputation": 67151,
        "url": "https:\/\/www.ifixit.com\/User\/239647\/pollytintop",
        "teams": [
            271
        ],
        "privileges": [
            "Moderator"
        ]
    },
    {
        "userid": 225368,
        "username": "Brett Hartt",
        "unique_username": "bhartt",
        "join_date": 1271120071,
        "image": {
            "id": 277212,
            "guid": "y6DqBwOLy5Pv2q5D",
            "mini": "https:\/\/www.ifixit.com\/igi\/y6DqBwOLy5Pv2q5D.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/y6DqBwOLy5Pv2q5D.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/y6DqBwOLy5Pv2q5D.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/y6DqBwOLy5Pv2q5D.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/y6DqBwOLy5Pv2q5D.large",
            "original": "https:\/\/www.ifixit.com\/igi\/y6DqBwOLy5Pv2q5D"
        },
        "reputation": 64837,
        "url": "https:\/\/www.ifixit.com\/User\/225368\/Brett+Hartt",
        "teams": [
            1
        ],
        "privileges": [
            "Admin"
        ]
    },
    {
        "userid": 421760,
        "username": "Brittany McCrigler",
        "unique_username": "bmccrigler",
        "join_date": 1330977224,
        "image": {
            "id": 278832,
            "guid": "EarEVh6UQ1eXafyF",
            "mini": "https:\/\/www.ifixit.com\/igi\/EarEVh6UQ1eXafyF.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/EarEVh6UQ1eXafyF.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/EarEVh6UQ1eXafyF.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/EarEVh6UQ1eXafyF.medium",
            "large": "https:\/\/www.ifixit.com\/igi\/EarEVh6UQ1eXafyF.large",
            "original": "https:\/\/www.ifixit.com\/igi\/EarEVh6UQ1eXafyF"
        },
        "reputation": 49228,
        "url": "https:\/\/www.ifixit.com\/User\/421760\/Brittany+McCrigler",
        "teams": [
            1
        ],
        "privileges": [
            "Admin"
        ]
    },
    {
        "userid": 350455,
        "username": "Phillip Takahashi",
        "unique_username": "takahashi",
        "join_date": 1314032213,
        "image": {
            "id": 124672,
            "guid": "YfTtDmYEwUHWW6av",
            "mini": "https:\/\/www.ifixit.com\/igi\/YfTtDmYEwUHWW6av.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/YfTtDmYEwUHWW6av.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/YfTtDmYEwUHWW6av.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/YfTtDmYEwUHWW6av.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/YfTtDmYEwUHWW6av"
        },
        "reputation": 40246,
        "url": "https:\/\/www.ifixit.com\/User\/350455\/Phillip+Takahashi",
        "teams": [],
        "privileges": []
    },
    {
        "userid": 908,
        "username": "lemerise",
        "unique_username": "lemerise",
        "join_date": 1258098456,
        "image": {
            "id": 21507,
            "guid": "1IBIgSmhnaioMZYw",
            "mini": "https:\/\/www.ifixit.com\/igi\/1IBIgSmhnaioMZYw.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/1IBIgSmhnaioMZYw.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/1IBIgSmhnaioMZYw.standard",
            "original": "https:\/\/www.ifixit.com\/igi\/1IBIgSmhnaioMZYw"
        },
        "reputation": 35771,
        "url": "https:\/\/www.ifixit.com\/User\/908\/lemerise",
        "teams": [
            271
        ],
        "privileges": []
    },
    {
        "userid": 22332,
        "username": "rdklinc",
        "uniquer_username": "rdklinc",
        "join_date": 1258922140,
        "image": {
            "id": 39072,
            "guid": "QDZP6Qdnw41Fy5Rb",
            "mini": "https:\/\/www.ifixit.com\/igi\/QDZP6Qdnw41Fy5Rb.mini",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/QDZP6Qdnw41Fy5Rb.thumbnail",
            "standard": "https:\/\/www.ifixit.com\/igi\/QDZP6Qdnw41Fy5Rb.standard",
            "medium": "https:\/\/www.ifixit.com\/igi\/QDZP6Qdnw41Fy5Rb.medium",
            "original": "https:\/\/www.ifixit.com\/igi\/QDZP6Qdnw41Fy5Rb"
        },
        "reputation": 30318,
        "url": "https:\/\/www.ifixit.com\/User\/22332\/rdklinc",
        "teams": [
            271
        ],
        "privileges": []
    }
]
```
```

### GET /users/search/{search}

Search registered users by userid, username, unique username, or email. Userid searches will return the user with the associated userid. String searches will be ordered with exact unique username matches first, exact username matches second, exact email matches third followed by partial matches for each of these fields.

#### Route Parameters

search — Required — *string*
:   Userid or substring to match. Case insensitive.

#### Query Parameters

uniqueOnly — Optional — *boolean*
:   If set, only include users that have a unique username.

offset — Optional — *integer*
:   The number of users to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of users to include in the response. Range: [1, 200]. Defaults to 20.

#### Response

```
Status: 200 OK
```

```
```
{
    "limit": 20,
    "offset": 0,
    "moreResults": false,
    "search": "84700",
    "totalResults": 5,
    "results": [
        {
            "userid": 84700,
            "username": "Sterling Hirsh",
            "unique_username": "shirsh",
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
            "userid": 861122,
            "username": "84700",
            "unique_username": "84700",
            "join_date": 1397269332,
            "image": {
                "id": 3941,
                "guid": "rjLdmxxwxLINKBsP",
                "mini": "https:\/\/www.ifixit.com\/igi\/rjLdmxxwxLINKBsP.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/rjLdmxxwxLINKBsP.thumbnail",
                "original": "https:\/\/www.ifixit.com\/igi\/rjLdmxxwxLINKBsP"
            },
            "teams": [],
            "reputation": 1,
            "url": "https:\/\/www.ifixit.com\/User\/861122\/84700"
        },
        {
            "userid": 861124,
            "username": "a84700",
            "unique_username": "a84700",
            "join_date": 1397269436,
            "image": {
                "id": 4337,
                "guid": "hS6gfN6HuDRFggUY",
                "mini": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY.thumbnail",
                "original": "https:\/\/www.ifixit.com\/igi\/hS6gfN6HuDRFggUY"
            },
            "teams": [],
            "reputation": 1,
            "url": "https:\/\/www.ifixit.com\/User\/861124\/a84700"
        },
        {
            "userid": 861123,
            "username": "b84700",
            "unique_username": "b84700",
            "join_date": 1397269408,
            "image": {
                "id": 4336,
                "guid": "WXmUGyMZBRpOt3Ff",
                "mini": "https:\/\/www.ifixit.com\/igi\/WXmUGyMZBRpOt3Ff.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/WXmUGyMZBRpOt3Ff.thumbnail",
                "original": "https:\/\/www.ifixit.com\/igi\/WXmUGyMZBRpOt3Ff"
            },
            "teams": [],
            "reputation": 1,
            "url": "https:\/\/www.ifixit.com\/User\/861123\/b84700"
        },
        {
            "userid": 516121,
            "username": "laurent84700",
            "unique_username": "laurent84700",
            "join_date": 1349115355,
            "image": {
                "id": 4335,
                "guid": "yPRmtDXaRPhtErRN",
                "mini": "https:\/\/www.ifixit.com\/igi\/yPRmtDXaRPhtErRN.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/yPRmtDXaRPhtErRN.thumbnail",
                "original": "https:\/\/www.ifixit.com\/igi\/yPRmtDXaRPhtErRN"
            },
            "teams": [],
            "reputation": 1,
            "url": "https:\/\/www.ifixit.com\/User\/516121\/laurent84700"
        }
    ]
}
```
```

### GET /users/searchnames/{search} (Deprecated)

**DEPRECATED -- Please use /users/search/{search} for finding users.**

Search registered users by username or unique username. Exact matches are first, followed by an alphabetical list of partial matches. Returns usernames, unique usernames, and the user's mini avatar image.

#### Route Parameters

search — Required — *string*
:   Substring to match. Case insensitive.

#### Query Parameters

offset — Optional — *integer*
:   The number of users to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of users to include in the response. Range: [1, 200]. Defaults to 20.

#### Response

```
Status: 200 OK
```

```
```
{
    "limit": 20,
    "offset": 0,
    "moreResults": false,
    "search": "asdf",
    "totalResults": 1,
    "results": [
        {
            "username": "John Deer",
            "unique_username": "bigmower5",
            "image": "https:\/\/www.ifixit.com\/static\/images\/avatars\/User\/ifixit\/avatar-2.mini"
        }
    ]
}
```
```

### GET /users/{userid}

Returns public profile information about the user.

#### Route Parameters

userid — Required — *integer*
:   User whose details should be retrieved.

#### Response

```
Status: 200 OK
```

```
```
{
    "userid": 1,
    "username": "iRobot",
    "unique_username": "irobot",
    "image": {
        "id": 146016,
        "guid": "SdCOHYQlSb3GiH1P",
        "mini": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.thumbnail",
        "standard": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.standard",
        "medium": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.medium",
        "original": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P"
    },
    "teams": [],
    "privileges": [
        "Admin"
    ],
    "reputation": 0,
    "join_date": 1253855471,
    "location": "4.8150000572,162.341995239",
    "latitude": 4.8150000572,
    "longitude": 162.341995239,
    "certification_count": 0,
    "badge_counts": {
        "bronze": 3991,
        "silver": 480,
        "gold": 263,
        "total": 4734
    },
    "summary": "I'm a little robot, short and stout. I own the iFixit repair guides from past years, and negative reputation from flagging and deleting spam posts is assigned to me.",
    "about_raw": "[image|66427|size=medium|align=center]",
    "about_rendered": "<div class=\"imageBox imageBox_center\" style=\"width:269px\"><img src=\"https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS.medium\" width=\"267\" height=\"444\" class=\"hasMenu hasLarge\" alt=\"Block Image\" onclick=\"window.open(&quot;https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS&quot;, '', 'width=300,height=500')\" \/><\/div>",
    "langid": "en",
    "machine_translation": false
}
```
```

### GET /users/sso/{sso\_userid}

Returns public profile information about the user.

#### Route Parameters

sso\_userid — Required — *integer*
:   User whose details should be retrieved.

#### Response

```
Status: 200 OK
```

```
```
{
    "userid": 1,
    "username": "iRobot",
    "unique_username": "irobot",
    "image": {
        "id": 146016,
        "guid": "SdCOHYQlSb3GiH1P",
        "mini": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.thumbnail",
        "standard": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.standard",
        "medium": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.medium",
        "original": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P"
    },
    "teams": [],
    "privileges": [
        "Admin"
    ],
    "reputation": 0,
    "join_date": 1253855471,
    "location": "4.8150000572,162.341995239",
    "latitude": 4.8150000572,
    "longitude": 162.341995239,
    "certification_count": 0,
    "badge_counts": {
        "bronze": 3991,
        "silver": 480,
        "gold": 263,
        "total": 4734
    },
    "summary": "I'm a little robot, short and stout. I own the iFixit repair guides from past years, and negative reputation from flagging and deleting spam posts is assigned to me.",
    "about_raw": "[image|66427|size=medium|align=center]",
    "about_rendered": "<div class=\"imageBox imageBox_center\" style=\"width:269px\"><img src=\"https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS.medium\" width=\"267\" height=\"444\" class=\"hasMenu hasLarge\" alt=\"Block Image\" onclick=\"window.open(&quot;https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS&quot;, '', 'width=300,height=500')\" \/><\/div>",
    "langid": "en",
    "machine_translation": false
}
```
```

### GET /users/email/{email}

Returns public profile information about the user.

#### Route Parameters

email — Required — *string*
:   User whose details should be retrieved.

#### Response

```
Status: 200 OK
```

```
```
{
    "userid": 1,
    "username": "iRobot",
    "unique_username": "irobot",
    "image": {
        "id": 146016,
        "guid": "SdCOHYQlSb3GiH1P",
        "mini": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.thumbnail",
        "standard": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.standard",
        "medium": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.medium",
        "original": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P"
    },
    "teams": [],
    "privileges": [
        "Admin"
    ],
    "reputation": 0,
    "join_date": 1253855471,
    "location": "4.8150000572,162.341995239",
    "latitude": 4.8150000572,
    "longitude": 162.341995239,
    "certification_count": 0,
    "badge_counts": {
        "bronze": 3991,
        "silver": 480,
        "gold": 263,
        "total": 4734
    },
    "summary": "I'm a little robot, short and stout. I own the iFixit repair guides from past years, and negative reputation from flagging and deleting spam posts is assigned to me.",
    "about_raw": "[image|66427|size=medium|align=center]",
    "about_rendered": "<div class=\"imageBox imageBox_center\" style=\"width:269px\"><img src=\"https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS.medium\" width=\"267\" height=\"444\" class=\"hasMenu hasLarge\" alt=\"Block Image\" onclick=\"window.open(&quot;https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS&quot;, '', 'width=300,height=500')\" \/><\/div>",
    "langid": "en",
    "machine_translation": false
}
```
```

### GET /users/{userid}/badges

List badges the specified user has earned.

#### Route Parameters

userid — Required — *integer*
:   User whose badges should be retrieved.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "badge": {
            "badgeid": 12,
            "category": "badgeAnswers",
            "description": "Question with 500 views",
            "multiple": true,
            "name": "Popular Question",
            "num_users": 13146,
            "type": "silver"
        },
        "date": 1304842050,
        "times_earned": 4
    },
    {
        "badge": {
            "badgeid": 10,
            "category": "badgeAnswers",
            "description": "Ask a question that gets no answers within 90 days",
            "multiple": true,
            "name": "Inconceivable",
            "num_users": 1805,
            "type": "bronze"
        },
        "date": 1273665705,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 63,
            "category": "badgeGuide",
            "description": "Successfully follow a guide",
            "multiple": false,
            "name": "Novice Repairman",
            "num_users": 28332,
            "type": "bronze"
        },
        "date": 1271911569,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 6,
            "category": "badgeAnswers",
            "description": "First accepted answer",
            "multiple": false,
            "name": "Problem Solver",
            "num_users": 1288,
            "type": "bronze"
        },
        "date": 1264698908,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 8,
            "category": "badgeAnswers",
            "description": "Accept your own answer",
            "multiple": false,
            "name": "Researcher",
            "num_users": 401,
            "type": "bronze"
        },
        "date": 1264698914,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 2,
            "category": "badgeAnswers",
            "description": "Ask first question with an up vote",
            "multiple": false,
            "name": "Student",
            "num_users": 4418,
            "type": "bronze"
        },
        "date": 1264461305,
        "times_earned": 1
    }
]
```
```

### GET /users/{userid}/favorites/guides

List guides the user has favorited.

#### Route Parameters

userid — Required — *integer*
:   User whose favorited guides should be retrieved.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "date": 1371504256,
        "guide": {
            "category": "Xbox 360",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 3550,
            "image": {
                "id": 65243,
                "large": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2",
                "standard": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.thumbnail"
            },
            "locale": "en",
            "modified_date": 1367339896.53,
            "prereq_modified_date": 1370903704.53,
            "public": true,
            "revisionid": 143043,
            "subject": "Red Ring of Death Fix Kit",
            "title": "Installing Xbox 360 Red Ring of Death Fix Kit",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+Xbox+360+Red+Ring+of+Death+Fix+Kit\/3550",
            "userid": 19,
            "username": "Andrew Bookholt"
        }
    },
    {
        "date": 1371504227,
        "guide": {
            "category": "Orange",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 13470,
            "image": {
                "id": 233079,
                "large": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP",
                "standard": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.thumbnail"
            },
            "locale": "en",
            "modified_date": 1365645476.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 140370,
            "subject": "",
            "title": "Orange Teardown",
            "type": "teardown",
            "url": "http:\/\/www.ifixit.com\/Teardown\/Orange+Teardown\/13470",
            "userid": 315778,
            "username": "Jake Devincenzi"
        }
    },
    {
        "date": 1371504192,
        "guide": {
            "category": "Samsung Galaxy S4",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 13947,
            "image": {
                "id": 240275,
                "large": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r",
                "standard": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.thumbnail"
            },
            "locale": "en",
            "modified_date": 1367437017.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 143306,
            "subject": "",
            "title": "Samsung Galaxy S4 Teardown",
            "type": "teardown",
            "url": "http:\/\/www.ifixit.com\/Teardown\/Samsung+Galaxy+S4+Teardown\/13947",
            "userid": 225663,
            "username": "David Hodson"
        }
    },
    {
        "date": 1315709390,
        "guide": {
            "category": "Nerf N-Strike Recon",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 6461,
            "image": {
                "id": 125510,
                "large": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46",
                "standard": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.thumbnail"
            },
            "locale": "en",
            "modified_date": 1315706539.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 74527,
            "subject": "Stage 1 and Stage 2 Performance Kits",
            "title": "Installing Nerf N-Strike Recon Stage 1 and Stage 2 Performance Kits",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+Nerf+N-Strike+Recon+Stage+1+and+Stage+2+Performance+Kits\/6461",
            "userid": 330415,
            "username": "Bob Somers"
        }
    }
]
```
```

### GET /users/{userid}/guides

Lists guides the user has contributed to.

#### Route Parameters

userid — Required — *integer*
:   User whose guides should be retrieved.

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

### GET /users/{userid}/completions

List guides the user has completed.

#### Route Parameters

userid — Required — *integer*
:   User whose completed guides should be retrieved.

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

### GET /user

Returns the authenticated user's information.

#### Response

```
Status: 200 OK
```

```
```
{
    "username": "iRobot",
    "unique_username": "irobot",
    "userid": 1,
    "image": {
        "id": 146016,
        "mini": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.thumbnail",
        "standard": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.standard",
        "medium": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.medium",
        "large": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P.large",
        "original": "https:\/\/www.ifixit.com\/igi\/SdCOHYQlSb3GiH1P"
    },
    "reputation": 0,
    "teams": [
        1
    ],
    "join_date": 1253855471,
    "latitude": "35.2686601076",
    "longitude": "-120.669631958",
    "certification_count": 0,
    "badge_counts": {
        "bronze": 1093,
        "silver": 460,
        "gold": 230,
        "total": 1783
    },
    "summary": "I'm a little robot, short and stout. I own the iFixit repair guides from past years, and negative reputation from flagging and deleting spam posts is assigned to me.",
    "about_raw": "[image|66427|size=medium|align=center]",
    "about_rendered": "<div class=\"imageBox_center\" style=\"width:269px\"><img src=\"https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS.medium\" width=\"267\" height=\"444\" alt=\"Block Image\" onclick=\"window.open('https:\/\/www.ifixit.com\/igi\/CE4caKTjZxtrjMrS', '', 'width=300,height=500')\" class=\"hasLarge\" \/><\/div>",
    "langid": "en",
    "machine_translation": false,
    "authToken": "0123456789abcdef0123456789abcdef"
}
```
```

### GET /user/badges

List badges the current user has earned.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "badge": {
            "badgeid": 12,
            "category": "badgeAnswers",
            "description": "Question with 500 views",
            "multiple": true,
            "name": "Popular Question",
            "num_users": 13146,
            "type": "silver"
        },
        "date": 1304842050,
        "times_earned": 4
    },
    {
        "badge": {
            "badgeid": 10,
            "category": "badgeAnswers",
            "description": "Ask a question that gets no answers within 90 days",
            "multiple": true,
            "name": "Inconceivable",
            "num_users": 1805,
            "type": "bronze"
        },
        "date": 1273665705,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 63,
            "category": "badgeGuide",
            "description": "Successfully follow a guide",
            "multiple": false,
            "name": "Novice Repairman",
            "num_users": 28332,
            "type": "bronze"
        },
        "date": 1271911569,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 6,
            "category": "badgeAnswers",
            "description": "First accepted answer",
            "multiple": false,
            "name": "Problem Solver",
            "num_users": 1288,
            "type": "bronze"
        },
        "date": 1264698908,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 8,
            "category": "badgeAnswers",
            "description": "Accept your own answer",
            "multiple": false,
            "name": "Researcher",
            "num_users": 401,
            "type": "bronze"
        },
        "date": 1264698914,
        "times_earned": 1
    },
    {
        "badge": {
            "badgeid": 2,
            "category": "badgeAnswers",
            "description": "Ask first question with an up vote",
            "multiple": false,
            "name": "Student",
            "num_users": 4418,
            "type": "bronze"
        },
        "date": 1264461305,
        "times_earned": 1
    }
]
```
```

### GET /user/favorites/guides

List guides the currently logged in user has favorited.

#### Route Parameters

machineTranslateLangid — Optional — *string*
:   langid of the language to machine translate guide info into (one of: en,de,it,fr,...). If not provided, the content will not be machine translated.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "date": 1371504256,
        "guide": {
            "category": "Xbox 360",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 3550,
            "image": {
                "id": 65243,
                "large": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2",
                "standard": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/RjZnYscyvWtm2Xk2.thumbnail"
            },
            "locale": "en",
            "modified_date": 1367339896.53,
            "prereq_modified_date": 1370903704.53,
            "public": true,
            "revisionid": 143043,
            "subject": "Red Ring of Death Fix Kit",
            "title": "Installing Xbox 360 Red Ring of Death Fix Kit",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+Xbox+360+Red+Ring+of+Death+Fix+Kit\/3550",
            "userid": 19,
            "username": "Andrew Bookholt"
        }
    },
    {
        "date": 1371504227,
        "guide": {
            "category": "Orange",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 13470,
            "image": {
                "id": 233079,
                "large": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP",
                "standard": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/KRLMkuaBjm5mKDDP.thumbnail"
            },
            "locale": "en",
            "modified_date": 1365645476.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 140370,
            "subject": "",
            "title": "Orange Teardown",
            "type": "teardown",
            "url": "http:\/\/www.ifixit.com\/Teardown\/Orange+Teardown\/13470",
            "userid": 315778,
            "username": "Jake Devincenzi"
        }
    },
    {
        "date": 1371504192,
        "guide": {
            "category": "Samsung Galaxy S4",
            "dataType": "guide",
            "flags": [
                "GUIDE_STARRED"
            ],
            "guideid": 13947,
            "image": {
                "id": 240275,
                "large": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r",
                "standard": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/B1XWSHVhAgfsr41r.thumbnail"
            },
            "locale": "en",
            "modified_date": 1367437017.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 143306,
            "subject": "",
            "title": "Samsung Galaxy S4 Teardown",
            "type": "teardown",
            "url": "http:\/\/www.ifixit.com\/Teardown\/Samsung+Galaxy+S4+Teardown\/13947",
            "userid": 225663,
            "username": "David Hodson"
        }
    },
    {
        "date": 1315709390,
        "guide": {
            "category": "Nerf N-Strike Recon",
            "dataType": "guide",
            "flags": [
                "GUIDE_USER_CONTRIBUTED"
            ],
            "guideid": 6461,
            "image": {
                "id": 125510,
                "large": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.large",
                "medium": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.medium",
                "mini": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.mini",
                "original": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46",
                "standard": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.standard",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/NSdMC2CqRV6r5M46.thumbnail"
            },
            "locale": "en",
            "modified_date": 1315706539.53,
            "prereq_modified_date": 0,
            "public": true,
            "revisionid": 74527,
            "subject": "Stage 1 and Stage 2 Performance Kits",
            "title": "Installing Nerf N-Strike Recon Stage 1 and Stage 2 Performance Kits",
            "type": "installation",
            "url": "http:\/\/www.ifixit.com\/Guide\/Installing+Nerf+N-Strike+Recon+Stage+1+and+Stage+2+Performance+Kits\/6461",
            "userid": 330415,
            "username": "Bob Somers"
        }
    }
]
```
```

### PUT /user/favorites/guides/{guideid}

Favorite a guide

#### Route Parameters

guideid — Required — *integer*
:   Guide to favorite.

#### Request Body

langid — Optional — *string*
:   langid of the guide (defaults to source language), one of: "en", "de", "it", "fr"...)

#### Response

```
Status: 204 No Content
```

### DELETE /user/favorites/guides/{guideid}

Unfavorite a guide

#### Route Parameters

guideid — Required — *integer*
:   Guide to unfavorite.

#### Response

```
Status: 204 No Content
```

### GET /user/guides

List guides the currently logged in user has contributed to.

#### Query Parameters

order — Optional — *enum*
:   Return the guides in ascending or descending guideid order.

    **Possible Values:**

    * ASC
    * DESC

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

### GET /user/flags

List flags the currently logged in user can add and remove from guides.

#### Response

```
Status: 200 OK
```

```
```
{
    "guide": {
        "GUIDE_IN_PROGRESS": {
            "flagid": "GUIDE_IN_PROGRESS",
            "image": "https:\/\/www.ifixit.com\/static\/images\/flags\/PENCIL.png",
            "title": "In Progress",
            "text": "This guide is a work in progress. Reload periodically to see the latest changes!"
        },
        "DANGER": {
            "flagid": "DANGER",
            "image": "https:\/\/www.ifixit.com\/static\/images\/flags\/ALERT_RED.png",
            "title": "Potentially Dangerous",
            "text": "Injury may result if this procedure is not followed properly. Use caution and follow all warnings."
        },
        "DEATH": {
            "flagid": "DEATH",
            "image": "https:\/\/www.ifixit.com\/static\/images\/flags\/ALERT_RED.png",
            "title": "Potentially Deadly",
            "text": "Death or dismemberment may result if this guide is not followed properly. Use extreme caution and follow all warnings!"
        },
        "GUIDE_DELETE": {
            "flagid": "GUIDE_DELETE",
            "image": "https:\/\/www.ifixit.com\/static\/images\/flags\/DELETE.png",
            "title": "Request Guide Deletion",
            "text": "This guide will be reviewed by admins for deletion."
        }
    }
}
```
```

### GET /user/completions

List guides the current user has completed.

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

### GET /user/media/images

List the currently logged in user's images currently in their [media manager](https://support.bondtech.se/Help/Uploading_Media).

#### Query Parameters

ratio — Optional — *enum*
:   Only return images that match the specified ratio. Defaults to ALL.

    **Possible Values:**

    * ALL
    * ONE\_ONE
    * FOUR\_THREE
    * VARIABLE

minHeight — Optional — *integer*
:   Only return images with height >= minHeight. Defaults to 0.

minWidth — Optional — *integer*
:   Only return images with width >= minWidth. Defaults to 0.

offset — Optional — *integer*
:   The number of images to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of images to include in the response. Range: [1, 200]. Defaults to 20.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "exif": {
            "FileName": "Screen shot 2011-07-21 at 10.22.30 AM (2).png"
        },
        "height": 1197,
        "image": {
            "huge": "https:\/\/www.ifixit.com\/igi\/jnFnYWJwGB2XvcN3.huge",
            "id": 114023,
            "large": "https:\/\/www.ifixit.com\/igi\/jnFnYWJwGB2XvcN3.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/jnFnYWJwGB2XvcN3.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/jnFnYWJwGB2XvcN3.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/jnFnYWJwGB2XvcN3",
            "standard": "https:\/\/www.ifixit.com\/igi\/jnFnYWJwGB2XvcN3.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/jnFnYWJwGB2XvcN3.thumbnail"
        },
        "markup": ";crop,159x0,1596x1197;",
        "ratio": "FOUR_THREE",
        "srcid": 114021,
        "width": 1596
    },
    {
        "exif": {
            "FileName": "skylab_1280.jpg"
        },
        "height": 986,
        "image": {
            "id": 121406,
            "large": "https:\/\/www.ifixit.com\/igi\/PQW6Ht4afeHfLxUt.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/PQW6Ht4afeHfLxUt.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/PQW6Ht4afeHfLxUt.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/PQW6Ht4afeHfLxUt",
            "standard": "https:\/\/www.ifixit.com\/igi\/PQW6Ht4afeHfLxUt.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/PQW6Ht4afeHfLxUt.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 1504
    },
    {
        "exif": {
            "ApertureValue": "303104\/65536",
            "BitsPerSample": [
                8,
                8,
                8
            ],
            "COMPUTED": {
                "ApertureFNumber": "f\/5.0",
                "ByteOrderMotorola": 0,
                "CCDWidth": "22mm",
                "FocusDistance": "3.49m",
                "Height": 2592,
                "IsColor": 1,
                "Thumbnail.FileType": 2,
                "Thumbnail.MimeType": "image\/jpeg",
                "UserComment": null,
                "UserCommentEncoding": "UNDEFINED",
                "Width": 3888,
                "html": "width=\"3888\" height=\"2592\""
            },
            "ColorSpace": 1,
            "ComponentsConfiguration": "\u0001\u0002\u0003\u0000",
            "CustomRendered": 0,
            "DateTime": "2011:04:23 14:54:04",
            "DateTimeDigitized": "2011:04:23 10:52:57",
            "DateTimeOriginal": "2011:04:23 10:52:57",
            "ExifImageLength": 2592,
            "ExifImageWidth": 3888,
            "ExifVersion": "0221",
            "Exif_IFD_Pointer": 300,
            "ExposureBiasValue": "0\/1",
            "ExposureMode": 0,
            "ExposureProgram": 2,
            "ExposureTime": "1\/60",
            "FNumber": "5\/1",
            "FileDateTime": 1304793770,
            "FileName": "IMG_0881.jpg",
            "FileSize": 3479604,
            "FileType": 2,
            "Flash": 9,
            "FlashPixVersion": "0100",
            "FocalLength": "44\/1",
            "FocalPlaneResolutionUnit": 2,
            "FocalPlaneXResolution": "3888000\/876",
            "FocalPlaneYResolution": "2592000\/583",
            "ISOSpeedRatings": 400,
            "ImageLength": 2592,
            "ImageWidth": 3888,
            "InterOperabilityIndex": "R98",
            "InterOperabilityVersion": "0100",
            "InteroperabilityOffset": 1076,
            "Make": "Canon",
            "MaxApertureValue": "475\/100",
            "MeteringMode": 5,
            "MimeType": "image\/jpeg",
            "Model": "Canon EOS DIGITAL REBEL XS",
            "Orientation": 1,
            "PhotometricInterpretation": 2,
            "ResolutionUnit": 2,
            "SamplesPerPixel": 3,
            "SceneCaptureType": 0,
            "SectionsFound": "ANY_TAG, IFD0, THUMBNAIL, EXIF, INTEROP",
            "ShutterSpeedValue": "393216\/65536",
            "Software": "Adobe Photoshop CS5 Macintosh",
            "SubSecTime": "02",
            "SubSecTimeDigitized": "02",
            "SubSecTimeOriginal": "02",
            "SubjectDistance": "349\/100",
            "THUMBNAIL": {
                "Compression": 6,
                "JPEGInterchangeFormat": 1202,
                "JPEGInterchangeFormatLength": 2705,
                "ResolutionUnit": 2,
                "XResolution": "72\/1",
                "YResolution": "72\/1"
            },
            "WhiteBalance": 0,
            "XResolution": "720000\/10000",
            "YCbCrPositioning": 2,
            "YResolution": "720000\/10000"
        },
        "height": 2592,
        "image": {
            "huge": "https:\/\/www.ifixit.com\/igi\/WNJBGVdG4Akq1It6.huge",
            "id": 123560,
            "large": "https:\/\/www.ifixit.com\/igi\/WNJBGVdG4Akq1It6.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/WNJBGVdG4Akq1It6.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/WNJBGVdG4Akq1It6.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/WNJBGVdG4Akq1It6",
            "standard": "https:\/\/www.ifixit.com\/igi\/WNJBGVdG4Akq1It6.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/WNJBGVdG4Akq1It6.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 3888
    },
    {
        "exif": {
            "FileName": "Screen shot 2011-08-27 at 9.14.56 PM.png"
        },
        "height": 800,
        "image": {
            "id": 124151,
            "large": "https:\/\/www.ifixit.com\/igi\/6TZTm6EcdGMrIG2Q.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/6TZTm6EcdGMrIG2Q.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/6TZTm6EcdGMrIG2Q.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/6TZTm6EcdGMrIG2Q",
            "standard": "https:\/\/www.ifixit.com\/igi\/6TZTm6EcdGMrIG2Q.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/6TZTm6EcdGMrIG2Q.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 1280
    },
    {
        "exif": {
            "FileName": "Screen shot 2011-08-27 at 9.14.56 PM.png"
        },
        "height": 800,
        "image": {
            "id": 124155,
            "large": "https:\/\/www.ifixit.com\/igi\/5skNDAFoawplHErk.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/5skNDAFoawplHErk.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/5skNDAFoawplHErk.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/5skNDAFoawplHErk",
            "standard": "https:\/\/www.ifixit.com\/igi\/5skNDAFoawplHErk.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/5skNDAFoawplHErk.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 1280
    },
    {
        "exif": {
            "FileName": "Screen shot 2011-08-27 at 9.14.56 PM.png"
        },
        "height": 800,
        "image": {
            "id": 124159,
            "large": "https:\/\/www.ifixit.com\/igi\/T1opCKoukQGSvujM.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/T1opCKoukQGSvujM.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/T1opCKoukQGSvujM.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/T1opCKoukQGSvujM",
            "standard": "https:\/\/www.ifixit.com\/igi\/T1opCKoukQGSvujM.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/T1opCKoukQGSvujM.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 1280
    },
    {
        "exif": {
            "FileName": "Screen shot 2011-10-13 at 5.51.11 PM (2).png"
        },
        "height": 1197,
        "image": {
            "huge": "https:\/\/www.ifixit.com\/igi\/1rKHrfm6ZYtT1Hcu.huge",
            "id": 128365,
            "large": "https:\/\/www.ifixit.com\/igi\/1rKHrfm6ZYtT1Hcu.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/1rKHrfm6ZYtT1Hcu.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/1rKHrfm6ZYtT1Hcu.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/1rKHrfm6ZYtT1Hcu",
            "standard": "https:\/\/www.ifixit.com\/igi\/1rKHrfm6ZYtT1Hcu.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/1rKHrfm6ZYtT1Hcu.thumbnail"
        },
        "markup": ";crop,159x0,1596x1197;",
        "ratio": "FOUR_THREE",
        "srcid": 128364,
        "width": 1596
    },
    {
        "exif": {
            "FileName": "Screen shot 2011-11-08 at 10.28.16 PM.png"
        },
        "height": 800,
        "image": {
            "id": 134965,
            "large": "https:\/\/www.ifixit.com\/igi\/vbsjUENrJUBcSWuW.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/vbsjUENrJUBcSWuW.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/vbsjUENrJUBcSWuW.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/vbsjUENrJUBcSWuW",
            "standard": "https:\/\/www.ifixit.com\/igi\/vbsjUENrJUBcSWuW.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/vbsjUENrJUBcSWuW.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 1280
    },
    {
        "exif": {
            "FileName": "Screen shot 2011-11-08 at 10.28.16 PM.png"
        },
        "height": 800,
        "image": {
            "id": 134971,
            "large": "https:\/\/www.ifixit.com\/igi\/vXKhdZHYjSUQyLVn.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/vXKhdZHYjSUQyLVn.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/vXKhdZHYjSUQyLVn.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/vXKhdZHYjSUQyLVn",
            "standard": "https:\/\/www.ifixit.com\/igi\/vXKhdZHYjSUQyLVn.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/vXKhdZHYjSUQyLVn.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 1280
    },
    {
        "exif": {
            "FileName": "Screen shot 2011-11-08 at 10.28.16 PM.png"
        },
        "height": 800,
        "image": {
            "id": 134974,
            "large": "https:\/\/www.ifixit.com\/igi\/CbDofTEQOXvOIkLF.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/CbDofTEQOXvOIkLF.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/CbDofTEQOXvOIkLF.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/CbDofTEQOXvOIkLF",
            "standard": "https:\/\/www.ifixit.com\/igi\/CbDofTEQOXvOIkLF.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/CbDofTEQOXvOIkLF.thumbnail"
        },
        "markup": null,
        "ratio": "VARIABLE",
        "srcid": null,
        "width": 1280
    }
]
```
```

### POST /user/media/images

Upload an image to the currently logged in user's [media manager](https://support.bondtech.se/Help/Uploading_Media). The body of the request should be an image file of one of the following types: JPEG, JPG, GIF, PNG, BMP, TIFF, TIF. Note: Some of the sizes might be missing from the response because they are still being generated.

#### Query Parameters

file — Required — *string*
:   Filename of the image being uploaded.

cropToRatio — Optional — *enum*
:   If necessary, crops the image to the specified ratio.

    **Possible Values:**

    * ONE\_ONE
    * FOUR\_THREE

#### Response

```
Status: 201 Created
```

```
```
{
    "image": {
        "id": 57167,
        "mini": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.thumbnail",
        "standard": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.standard",
        "medium": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.medium",
        "large": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.large",
        "huge": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.huge",
        "original": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL"
    },
    "srcid": null,
    "width": 2420,
    "height": 1815,
    "ratio": "FOUR_THREE",
    "markup": null,
    "exif": {
        "FileName": "new4iPhone5.jpg",
        "FileDateTime": 1277322245,
        "FileSize": 724904,
        "FileType": 2,
        "MimeType": "image\/jpeg",
        "SectionsFound": "APP12",
        "COMPUTED": {
            "html": "width=\"2420\" height=\"1815\"",
            "Height": 1815,
            "Width": 2420,
            "IsColor": 1
        },
        "Company": "Ducky",
        "Info": "\u0001"
    }
}
```
```

### DELETE /user/media/images/{imageids}

Delete images from the currently logged in user's [media manager](https://support.bondtech.se/Help/Uploading_Media). You can retrieve a list of the user's images by using GET /user/media/images. Imageids not in the currently logged in user's [media manager](https://support.bondtech.se/Help/Uploading_Media) are ignored.

#### Route Parameters

imageids — Required — *string*
:   Comma-separated list of imageids to delete

#### Response

```
Status: 204 No Content
```

### POST /user/media/images/{imageid/guid}

Copies an image to the current user's [media manager](https://support.bondtech.se/Help/Uploading_Media). This is what detach does on the website which is typically followed by saving the guide without that particular image.

#### Route Parameters

imageid — Required — *integer*
:   The imageid of the image to copy. Can also be a string GUID.

#### Response

```
Status: 201 Created
```

```
```
{
    "image": {
        "id": 57167,
        "mini": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.mini",
        "thumbnail": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.thumbnail",
        "standard": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.standard",
        "medium": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.medium",
        "large": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.large",
        "huge": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL.huge",
        "original": "https:\/\/www.ifixit.com\/igi\/xLSDRaSJokjGndFL"
    },
    "srcid": null,
    "width": 2420,
    "height": 1815,
    "ratio": "FOUR_THREE",
    "markup": null,
    "exif": {
        "FileName": "new4iPhone5.jpg",
        "FileDateTime": 1277322245,
        "FileSize": 724904,
        "FileType": 2,
        "MimeType": "image\/jpeg",
        "SectionsFound": "APP12",
        "COMPUTED": {
            "html": "width=\"2420\" height=\"1815\"",
            "Height": 1815,
            "Width": 2420,
            "IsColor": 1
        },
        "Company": "Ducky",
        "Info": "\u0001"
    }
}
```
```

### GET /user/media/videos

List the currently logged in user's videos currently in their [media manager](https://support.bondtech.se/Help/Uploading_Media).

#### Query Parameters

offset — Optional — *integer*
:   The number of videos to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of videos to include in the response. Range: [1, 200]. Defaults to 20.

order — Optional — *enum*
:   Return the videos in ascending or descending order by videoid.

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
    {
        "videoid": 1,
        "srcid": null,
        "image": {
            "image": {
                "id": 226136,
                "guid": "S354ATyDZwHXPyqi",
                "mini": "https:\/\/www.ifixit.com\/igi\/S354ATyDZwHXPyqi.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/S354ATyDZwHXPyqi.thumbnail",
                "standard": "https:\/\/www.ifixit.com\/igi\/S354ATyDZwHXPyqi.standard",
                "medium": "https:\/\/www.ifixit.com\/igi\/S354ATyDZwHXPyqi.medium",
                "large": "https:\/\/www.ifixit.com\/igi\/S354ATyDZwHXPyqi.large",
                "original": "https:\/\/www.ifixit.com\/igi\/S354ATyDZwHXPyqi"
            },
            "srcid": null,
            "width": 1024,
            "height": 576,
            "ratio": "VARIABLE",
            "markup": null,
            "exif": []
        },
        "filename": "clipcanvas_14348_offline.MP4",
        "duration": 8040,
        "width": 1024,
        "height": 576,
        "meta": {
            "video_codec": "h264",
            "frame_rate": 25,
            "audio_codec": "aac",
            "state": "finished",
            "channels": "2",
            "audio_sample_rate": 44100,
            "width": 1024,
            "audio_bitrate_in_kbps": 129,
            "format": "mpeg4",
            "height": 576,
            "duration_in_ms": 8040,
            "md5_checksum": null,
            "file_size_in_bytes": 3144689,
            "video_bitrate_in_kbps": 3009,
            "id": 39391951,
            "total_bitrate_in_kbps": 3138
        },
        "encodings": [
            {
                "width": 720,
                "height": 480,
                "codecs": "avc1.640029, mp4a.40.2",
                "mime": "video\/mp4",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/bqjwlfhej4uZDOBu_MP4_720.mp4",
                "format": "mp4"
            },
            {
                "width": 592,
                "height": 444,
                "max_video_bitrate": 1500,
                "codecs": "avc1.640029, mp4a.40.2",
                "mime": "video\/mp4",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/bqjwlfhej4uZDOBu_MP4_592.mp4",
                "format": "mp4"
            },
            {
                "width": 592,
                "height": 444,
                "codecs": "vp8, vorbis",
                "mime": "video\/webm",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/bqjwlfhej4uZDOBu_WEBM.webm",
                "format": "webm"
            },
            {
                "width": 592,
                "height": 444,
                "codecs": "vp8, vorbis",
                "mime": "video\/ogg",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/bqjwlfhej4uZDOBu_OGG.ogg",
                "format": "ogg"
            }
        ]
    },
    {
        "videoid": 2,
        "srcid": null,
        "image": {
            "image": {
                "id": 226142,
                "guid": "Iw5FnVANM5GNvJPb",
                "mini": "https:\/\/www.ifixit.com\/igi\/Iw5FnVANM5GNvJPb.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/Iw5FnVANM5GNvJPb.thumbnail",
                "standard": "https:\/\/www.ifixit.com\/igi\/Iw5FnVANM5GNvJPb.standard",
                "medium": "https:\/\/www.ifixit.com\/igi\/Iw5FnVANM5GNvJPb.medium",
                "original": "https:\/\/www.ifixit.com\/igi\/Iw5FnVANM5GNvJPb"
            },
            "srcid": null,
            "width": 320,
            "height": 180,
            "ratio": "VARIABLE",
            "markup": null,
            "exif": []
        },
        "filename": "IMG_1184.mov",
        "duration": 15597,
        "width": 320,
        "height": 180,
        "meta": {
            "video_codec": "h264",
            "frame_rate": 30,
            "file_size_in_bytes": 858049,
            "audio_codec": "aac",
            "audio_bitrate_in_kbps": 24,
            "channels": "1",
            "total_bitrate_in_kbps": 436,
            "audio_sample_rate": 22050,
            "width": 320,
            "format": "mpeg4",
            "height": 180,
            "duration_in_ms": 15597,
            "md5_checksum": null,
            "video_bitrate_in_kbps": 412,
            "id": 39402255,
            "state": "finished"
        },
        "encodings": [
            {
                "width": 720,
                "height": 480,
                "codecs": "avc1.640029, mp4a.40.2",
                "mime": "video\/mp4",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/oYNJTk3IASAZf2py_MP4_720.mp4",
                "format": "mp4"
            },
            {
                "width": 592,
                "height": 444,
                "max_video_bitrate": 1500,
                "codecs": "avc1.640029, mp4a.40.2",
                "mime": "video\/mp4",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/oYNJTk3IASAZf2py_MP4_592.mp4",
                "format": "mp4"
            },
            {
                "width": 592,
                "height": 444,
                "codecs": "vp8, vorbis",
                "mime": "video\/webm",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/oYNJTk3IASAZf2py_WEBM.webm",
                "format": "webm"
            },
            {
                "width": 592,
                "height": 444,
                "codecs": "vp8, vorbis",
                "mime": "video\/ogg",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/oYNJTk3IASAZf2py_OGG.ogg",
                "format": "ogg"
            }
        ]
    },
    {
        "videoid": 3,
        "srcid": null,
        "image": {
            "image": {
                "id": 226143,
                "guid": "mYcOtQhhS4YFE5NS",
                "mini": "https:\/\/www.ifixit.com\/igi\/mYcOtQhhS4YFE5NS.mini",
                "thumbnail": "https:\/\/www.ifixit.com\/igi\/mYcOtQhhS4YFE5NS.thumbnail",
                "standard": "https:\/\/www.ifixit.com\/igi\/mYcOtQhhS4YFE5NS.standard",
                "medium": "https:\/\/www.ifixit.com\/igi\/mYcOtQhhS4YFE5NS.medium",
                "original": "https:\/\/www.ifixit.com\/igi\/mYcOtQhhS4YFE5NS"
            },
            "srcid": null,
            "width": 640,
            "height": 480,
            "ratio": "FOUR_THREE",
            "markup": null,
            "exif": []
        },
        "filename": "IMG_0302.MOV",
        "duration": 23087,
        "width": 640,
        "height": 480,
        "meta": {
            "video_codec": "h264",
            "frame_rate": 14.99,
            "audio_codec": "aac",
            "audio_bitrate_in_kbps": 64,
            "channels": "1",
            "audio_sample_rate": 44100,
            "file_size_in_bytes": 10510202,
            "width": 640,
            "format": "mpeg4",
            "total_bitrate_in_kbps": 3633,
            "height": 480,
            "duration_in_ms": 23087,
            "md5_checksum": null,
            "video_bitrate_in_kbps": 3569,
            "id": 39402521,
            "state": "finished"
        },
        "encodings": [
            {
                "width": 720,
                "height": 480,
                "codecs": "avc1.640029, mp4a.40.2",
                "mime": "video\/mp4",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/AdWSvXIFmLGVTBKU_MP4_720.mp4",
                "format": "mp4"
            },
            {
                "width": 592,
                "height": 444,
                "max_video_bitrate": 1500,
                "codecs": "avc1.640029, mp4a.40.2",
                "mime": "video\/mp4",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/AdWSvXIFmLGVTBKU_MP4_592.mp4",
                "format": "mp4"
            },
            {
                "width": 592,
                "height": 444,
                "codecs": "vp8, vorbis",
                "mime": "video\/webm",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/AdWSvXIFmLGVTBKU_WEBM.webm",
                "format": "webm"
            },
            {
                "width": 592,
                "height": 444,
                "codecs": "vp8, vorbis",
                "mime": "video\/ogg",
                "url": "https:\/\/ifixit-guide-objects.s3.amazonaws.com\/igo\/video\/ifixit\/AdWSvXIFmLGVTBKU_OGG.ogg",
                "format": "ogg"
            }
        ]
    }
]
```
```

### PATCH /users/{userid}

Updates only the provided fields of an existing user.

#### Route Parameters

userid — Required — *integer*
:   User to update.

#### Request Body

username — Optional — *string*
:   The username to set for the user.

unique\_username — Optional — *string*
:   The unique username to set for the user. Must be **unique**.

email — Optional — *string*
:   The email address for the user. Must be valid and **unique**.

avatar — Optional — *int*
:   imageid to set as the avatar image for the user.

summary — Optional — *string*
:   About text for the user. Must not exceed 2048 characters in length.

password — Optional — *string*
:   The password for the user.

enabled — Optional — *boolean*
:   The enabled status of the user.

role — Optional — *enum*
:   The role of the user.

    **Possible Values:**

    * user
    * author
    * moderator
    * author+mod
    * admin

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "userid": 1234,
        "username": "myusername",
        "unique_username": "myuniqueusername",
        "summary": "This is about me.",
        "role": "author",
        "enabled": true,
        "email": "[address removed]",
        "avatar": 2031
    }
]
```
```
