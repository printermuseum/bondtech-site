<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200810080834/https://support.bondtech.se/api/2.0/doc/Work_Log from 2020-08-10. Text and pictures belong to Bondtech AB.

# API v2.0 - Work Log Documentation - Step By Step Guides

# Work Log

A Work Log Entry represents a single run-through of a guide. This is used with the data-entry feature to record timing information on guide completions. For metadata about the step forms into which data is entered, see the Step Forms section.

### GET /work\_log

List of work log entries. See GET /work\_log/{entryid} for a description of the work\_data field.

#### Query Parameters

offset — Optional — *integer*
:   The number of entries to skip from the beginning. Range: [0, infinity). Defaults to 0.

limit — Optional — *integer*
:   The number of entries to include in the response. Range: [1, 200]. Defaults to 20.

guideid — Optional — *integer*
:   Limit results to entries attached to a specific guide.

userid — Optional — *integer*
:   Limit results to entries started by a specific user.

workorderid — Optional — *string*
:   Limit results to entries attached to a specific work order.

order — Optional — *string*
:   Possible values: ASC, or DESC. Returns the work log entries in ascending or descending order by entryid. Defaults to ASC.

#### Response

```
Status: 200 OK
```

```
```
{
    "totalMatches": 4,
    "offset": 1,
    "limit": 2,
    "results": [
        {
            "entryid": 2,
            "guideid": 4,
            "userid": 20,
            "workorderid": "A123",
            "starttime": 1367449489,
            "endtime": 1367452071,
            "duration": 2582,
            "status": "complete",
            "guide_revisionid": 321,
            "max_form_revisionid": 654,
            "work_data": [
                {
                    "label": "Manager Approval",
                    "value": "example",
                    "field_revisionid": 123,
                    "stepid": 345
                },
                {
                    "label": "Work Complete",
                    "value": "1",
                    "field_revisionid": 124,
                    "stepid": 346
                }
            ]
        },
        {
            "entryid": 3,
            "guideid": 6,
            "userid": 16,
            "workorderid": "A123",
            "starttime": 1367449517,
            "endtime": null,
            "duration": 439,
            "status": "started",
            "guide_revisionid": 321,
            "max_form_revisionid": 654,
            "work_data": [
                {
                    "label": "Another Input",
                    "value": "example2",
                    "field_revisionid": 125,
                    "stepid": 347
                },
                {
                    "label": "Runout Length",
                    "value": "1.5",
                    "field_revisionid": 126,
                    "stepid": 348
                }
            ]
        }
    ]
}
```
```

### GET /work\_log/{entryid}

Get all information about an entry with a known entryid. Work data is presented as a list of values keyed on field\_revisionid from Step Forms. In the example below, the field with field\_revisionid '123' has received input from the user of string 'example', and the field with field\_revisionid '124' has received input of a checked checkbox. Note that all output will be as strings, regardless of input type. Boolean values from checkboxes will be converted to '1' or '0'.

#### Response

```
Status: 200 OK
```

```
```
{
    "entryid": 9,
    "guideid": 4,
    "userid": 20,
    "workorderid": "work1",
    "starttime": 1367452660,
    "endtime": 1367452663,
    "timingid": 123,
    "duration": 3,
    "status": "complete",
    "guide_revisionid": 321,
    "max_form_revisionid": 654,
    "work_data": [
        {
            "label": "Manager Approval",
            "value": "example",
            "field_revisionid": 123,
            "stepid": 345
        },
        {
            "label": "Work Complete",
            "value": "1",
            "field_revisionid": 124,
            "stepid": 346
        }
    ]
}
```
```

### POST /work\_log

Create a new entry with the current logged in userid and a given guideid, and workorderid. The work\_data field is included for consistency, though it will always be empty upon creation.

#### Request Body

guideid — Required — *integer*
:   Guide to start an entry for.

workorderid — Required — *string*
:   Work order number to tie multiple entries together, potentially across guides.

#### Response

```
Status: 201 Created
```

```
```
{
    "entryid": "24",
    "guideid": 4,
    "userid": 20,
    "workorderid": "work1",
    "starttime": 1367556503,
    "endtime": null,
    "timingid": 123,
    "duration": 0,
    "status": "started",
    "guide_revisionid": 456,
    "max_form_revisionid": 789,
    "work_data": []
}
```
```

### POST /work\_log/{entryid}/finish

Set the endtime of an entry to the current time, marking the entry as complete. The guide\_revisionid represents the current version of the guide. If this value changes, it means the guide has been edited.

#### Response

```
Status: 200 OK
```

```
```
{
    "endtime": 1367556505,
    "max_form_revisionid": 25,
    "lastTimingid": 123,
    "guide_revisionid": 12345
}
```
```

### POST /work\_log/{entryid}/cancel

Set the endtime of an entry to the current time, marking the entry as cancelled.

#### Response

```
Status: 200 OK
```

```
```
{
    "endtime": 1367556505,
    "max_form_revisionid": 25,
    "timingid": 123,
    "guide_revisionid": 12345
}
```
```

### POST /work\_log/{entryid}/pause

Pause the timing on an entry. Whatever step was active before will become inactive, and pause time will start counting up.

#### Request Body

lastTimingid — Optional — *integer*
:   The most recent timingid from a previous request. This prevents multiple sessions from getting out of sync.

    Example

    ```
    ```
    {
        "lastTimingid": 123
    }
    ```
    ```

#### Response

```
Status: 200 OK
```

```
```
{
    "timingid": 31230,
    "entryid": 13308,
    "stepid": null,
    "date_start": 1489523400,
    "date_end": null
}
```
```

### POST /work\_log/{entryid}/resume

Resume a paused entry. The previous step that was active will resume.

#### Request Body

lastTimingid — Optional — *integer*
:   The most recent timingid from a previous request. This prevents multiple sessions from getting out of sync.

    Example

    ```
    ```
    {
        "lastTimingid": 123
    }
    ```
    ```

#### Response

```
Status: 200 OK
```

```
```
{
    "timingid": 31230,
    "entryid": 13308,
    "stepid": 1897,
    "date_start": 1489523400,
    "date_end": null
}
```
```

### PUT /work\_log/{entryid}/stepData

Save data from a step form for a specific work log entry.

#### Request Body

fields — Required — *object*
:   List of values keyed on field\_revisionid from the Step Form. In the example below, the field with field\_revisionid '123' has received input from the user of string 'example', and the field with field\_revisionid '124' has received input of a checked checkbox.

    Example

    ```
    ```
    {
        "fields": {
            "123": "example",
            "124": true
        }
    }
    ```
    ```

lastTimingid — Optional — *integer*
:   The most recent timingid from a previous request. This prevents multiple sessions from getting out of sync.

    Example

    ```
    ```
    {
        "lastTimingid": 123
    }
    ```
    ```

#### Response

```
Status: 200 OK
```

```
```
{
    "timingid": 31230,
    "entryid": 13308,
    "stepid": 1897,
    "date_start": 1489523400,
    "date_end": null
}
```
```

### DELETE /work\_log/{entryid}

Delete a work log entry and all associated data.

#### Response

```
Status: 200 OK
```

### GET /work\_log/{guideid}/suspended

Get the suspended work log sessions for the specified guide. Caller must be able to view the guide.

#### Response

```
Status: 200 OK
```

```
```
[
    {
        "entryid": 123,
        "guideid": 456,
        "userid": 789,
        "workorderid": "oil_change_001",
        "starttime": 1489523400,
        "endtime": null,
        "max_form_revisionid": 1274,
        "cancelled": 0,
        "guide_revisionid": 16359,
        "handoffid": null
    }
]
```
```

### POST /work\_log/{entryid}/suspend

Suspend an in progress work order. Suspended work orders can be assumed by another user.

#### Route Parameters

entryid — Required — *integer*
:   Unique identifier of the work log entry to suspend.

#### Response

```
Status: 200 OK
```

```
```
{
    "handoffid": 123,
    "entryid": 456,
    "status": "limbo",
    "userid": 789,
    "date": 1489523400,
    "stepid": 12354
}
```
```

### POST /work\_log/{entryid}/assume

Assume a suspended work order. Caller must be able to view the guide.

#### Route Parameters

entryid — Required — *integer*
:   Unique identifier of the work log entry to assume.

#### Response

```
Status: 200 OK
```

```
```
{
    "handoffid": 123,
    "entryid": 456,
    "status": "assumed",
    "userid": 789,
    "date": 1489523400,
    "stepid": 12354
}
```
```
