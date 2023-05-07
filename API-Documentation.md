Base API url: `http://bc.talpa-world.com:3000`

# GET /schedule

This endpoint will return an array of all the upcoming scheduled events. Scheduled events can have a static media to be played, or just information of what's planned, with an EPG (Electronic Program Guide).

Check out [ScheduledEvent entity](https://github.com/selfdevs/selfdev-tv/blob/main/server/src/entities/ScheduledEvent.ts), [Media entity](https://github.com/selfdevs/selfdev-tv/blob/main/server/src/entities/Media.ts) and [EPG entity](https://github.com/selfdevs/selfdev-tv/blob/main/server/src/entities/Epg.ts) for more info.

[200] Example response:
```json
[
    {
        "id": 5,
        "startTime": "2023-05-07T07:35:00.000Z",
        "duration": null,
        "media": {
            "id": 1,
            "name": "Ocean",
            "filename": "4f4acc0a63bf4e5b07173b3cf044fc8f",
            "length": 20
        }
    }
]
```