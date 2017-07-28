# Version 1

## /v1/api/game
### /v1/api/game/all
#### GET:
**Permissions**:

**Query:**

**Result**: All games will be returned sorted by their start dates

**Result Format**:
```js
[
    {
        name: String,
        description: String,
        signUpDates: [ISODateString],
        signUpLocations: [String],
        startDate: ISODateString,
        endDate: ISODateString,
        moderators: [ObjectId],
        zombies: [ObjectId],
        humans: [ObjectId],
        spectators: [ObjectId],
        originalZombies: [ObjectId],
        suppliedValue: Integer,
        railPassValue: Integer,
        minorPassValue: Integer,
        majorPassValue: Integer,
        officerValue: Integer,
        isStarted: Boolean
    }
]
```
### /v1/api/game/lists
### /v1/api/game/next
### /v1/api/game/players
### /v1/api/game/signups
### /v1/api/game/start
### /v1/api/game/unsupplied
## /v1/api/graphs
## /v1/api/map
## /v1/api/message
## /v1/api/report
## /v1/api/supply
## /v1/api/user