<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200920224913/https://support.bondtech.se/api/2.0/doc/Badges from 2020-09-20. Text and pictures belong to Bondtech AB.

# API v2.0 - Badges Documentation - Step By Step Guides

# Badges

[Badges](https://support.bondtech.se/Badges) are awarded to users for performing specific actions on the site. Some badges can be earned twice while others can only be earned once.

### GET /badges

List badges alphabetically.

#### Query Parameters

offset — Optional — *integer*
:   The number of badges to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The maximum number of badges to include in the response. Range: [1, 200]. Defaults to 20.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "badgeid": 63,
        "category": "badgeGuide",
        "description": "Successfully follow a guide",
        "multiple": false,
        "name": "Novice Repairman",
        "num_users": 28332,
        "type": "bronze"
    },
    {
        "badgeid": 12,
        "category": "badgeAnswers",
        "description": "Question with 500 views",
        "multiple": true,
        "name": "Popular Question",
        "num_users": 13146,
        "type": "silver"
    },
    {
        "badgeid": 37,
        "category": "badgeGuide",
        "description": "Start a guide that gets 500 views",
        "multiple": true,
        "name": "Initiator",
        "num_users": 5536,
        "type": "bronze"
    },
    {
        "badgeid": 73,
        "category": "badgeGeneral",
        "description": "Write a story",
        "multiple": false,
        "name": "Storyteller",
        "num_users": 5161,
        "type": "bronze"
    },
    {
        "badgeid": 2,
        "category": "badgeAnswers",
        "description": "Ask first question with an up vote",
        "multiple": false,
        "name": "Student",
        "num_users": 4418,
        "type": "bronze"
    }
]
```
```

### GET /badges/{badgeid}

Returns detailed information about the requested badge and a list of users who have earned that badge.

#### Route Parameters

badgeid — Required — *integer*
:   The badgeid of the badge to return. Can be obtained from a call to /api/badges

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
    "badge": {
        "badgeid": 73,
        "category": "badgeGeneral",
        "description": "Write a story",
        "multiple": false,
        "name": "Storyteller",
        "num_users": 5161,
        "type": "bronze"
    },
    "users": [
        {
            "date": 1326914829,
            "times_earned": 1,
            "userid": 4,
            "username": "Luke Soules"
        },
        {
            "date": 1323199850,
            "times_earned": 1,
            "userid": 303,
            "username": "jonathanbruck"
        },
        {
            "date": 1340739054,
            "times_earned": 1,
            "userid": 528,
            "username": "Kenny"
        },
        {
            "date": 1318274646,
            "times_earned": 1,
            "userid": 777,
            "username": "dangold"
        },
        {
            "date": 1313177027,
            "times_earned": 1,
            "userid": 1564,
            "username": "ptrillides"
        }
    ]
}
```
```
