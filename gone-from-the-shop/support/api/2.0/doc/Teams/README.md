<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200810075751/https://support.bondtech.se/api/2.0/doc/Teams from 2020-08-10. Text and pictures belong to Bondtech AB.

# API v2.0 - Teams Documentation - Step By Step Guides

# Teams

Teams are collections of people with similar interests. You can learn more about Teams and what you can do with them via [our Teams help documentation.](../../../../Help/Teams/README.md)

### GET /teams

List teams including aggregated reputation for the members on that team. Note: "owner" field in the response is the userid of the owner/manager of that team.

#### Query Parameters

offset — Optional — *integer*
:   The number of teams to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of teams to include in the response. Range: [1, 200]. Defaults to 20.

order — Optional — *enum*
:   Return the teams in ascending or descending order by teamid.

    **Possible Values:**

    * ASC
    * DESC

newMemberSince — Optional — *integer*
:   Only return teams where a user has recently joined on or after the provided date.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "description": "We're just some folks with repair on our minds...",
        "image": {
            "id": 214359,
            "large": "https:\/\/www.ifixit.com\/igi\/PFtj5kAZBg6V5mD2.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/PFtj5kAZBg6V5mD2.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/PFtj5kAZBg6V5mD2.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/PFtj5kAZBg6V5mD2",
            "standard": "https:\/\/www.ifixit.com\/igi\/PFtj5kAZBg6V5mD2.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/PFtj5kAZBg6V5mD2.thumbnail"
        },
        "latitude": "35.2686601076",
        "longitude": "-120.669631958",
        "member_count": 68,
        "name": "iFixit",
        "owner": 239706,
        "reputation": 619653,
        "teamid": 1
    },
    {
        "description": "Working to save the public money and time. \r\n\r\n\r\n\r\n",
        "image": {
            "id": 64814,
            "large": "https:\/\/www.ifixit.com\/igi\/oDKDYrDOXVPTVuYU.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/oDKDYrDOXVPTVuYU.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/oDKDYrDOXVPTVuYU.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/oDKDYrDOXVPTVuYU",
            "standard": "https:\/\/www.ifixit.com\/igi\/oDKDYrDOXVPTVuYU.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/oDKDYrDOXVPTVuYU.thumbnail"
        },
        "latitude": null,
        "longitude": null,
        "member_count": 109,
        "name": "Master Techs",
        "owner": 68386,
        "reputation": 494275,
        "teamid": 271
    },
    {
        "description": "Anyone who isn't already on a team (or if you are switch if you want), join this team. This team is for anyone who just wants to be on a team and loves the idea of Openess (open-source software and hardware, open-source repair, DIY everything, and open-source everything). This isn't really going to be a serious team, but if you want to join a team just join this one.",
        "image": null,
        "latitude": null,
        "longitude": null,
        "member_count": 10,
        "name": "OPEN",
        "owner": 102027,
        "reputation": 17524,
        "teamid": 273
    },
    {
        "description": "This is a team for those strictly interested in everything iPod; ways to use iPods, fix iPods, modify iPods, and know just about all there is to know about iPods.  As a team, we strive to know all there is to know about Apple's wonderful little gadget, the iPod.",
        "image": {
            "id": 112148,
            "large": "https:\/\/www.ifixit.com\/igi\/rEsaFPhGMTxPFY2p.large",
            "medium": "https:\/\/www.ifixit.com\/igi\/rEsaFPhGMTxPFY2p.medium",
            "mini": "https:\/\/www.ifixit.com\/igi\/rEsaFPhGMTxPFY2p.mini",
            "original": "https:\/\/www.ifixit.com\/igi\/rEsaFPhGMTxPFY2p",
            "standard": "https:\/\/www.ifixit.com\/igi\/rEsaFPhGMTxPFY2p.standard",
            "thumbnail": "https:\/\/www.ifixit.com\/igi\/rEsaFPhGMTxPFY2p.thumbnail"
        },
        "latitude": null,
        "longitude": null,
        "member_count": 16,
        "name": "Everything iPod",
        "owner": 52517,
        "reputation": 1474,
        "teamid": 443
    },
    {
        "description": "",
        "image": null,
        "latitude": null,
        "longitude": null,
        "member_count": 1,
        "name": "iTweakTech Fixers",
        "owner": 445698,
        "reputation": 961,
        "teamid": 936
    }
]
```
```

### GET /teams/{teamid}

Get a list of team members.

#### Query Parameters

order — Optional — *enum*
:   Return the users in ascending or descending order by userid.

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

### PUT /teams/{teamid}/users/{userid}

Add a user to a team.

#### Query Parameters

join\_code — Optional — *string*
:   Code required to join a private team.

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

### DELETE /teams/{teamid}/users/{userid}

Remove a user from a team.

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
