# Version 1

## /v1/api/game
### /v1/api/game/all
#### GET:
**Permissions**:

**Query:**

**Result**: All games will be returned sorted by their start dates

**Result Format**:
```js
[Game]
```
### /v1/api/game/lists
#### GET:
**Permissions**:
* `userId` is a Moderator, Zombie, Spectator, or SuperUser then `O` will be returned
* `userId` is not null|undefined then `P` will be returned

**Query:**
* `userId`: `ObjectId`
* `gameId`: `gameId`

**Result**: Information about the players and the player counts for the current or next game

**Result Format**:
```js
{
    gameMods: [{
        playerName: String, //R
        email: String, //RO
    }],
    gamePlayers: [{
        playerName: String, //R
        score: Integer|'Hidden', //R,
        team: 'Human'|'Zombie'|'Spectator', //R ('Zombie' is P)
    }],
    zombieCount: Integer, //R
    stunCount: Integer //R
}
```
### /v1/api/game/lists/mods
#### GET:
**Permissions**:
* `userId` is a Moderator for `gameId`

**Query:**
* `userId`: `ObjectId`
* `gameId`: `gameId`

**Result**: A list of all users of that game and their respective `playerCode`s

**Result Format**:
```js
[{
    playerName: String, //R
    playerCode: String, //R
}]
```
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