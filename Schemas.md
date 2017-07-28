# Schemas

**Notes:** Date objects are transmitted as ISO8601 format with timezone

## Game
```js
{
    name: String,
    description: String,
    signUpDates: [Date],
    signUpLocations: [String],
    startDate: Date,
    endDate: Date,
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
```