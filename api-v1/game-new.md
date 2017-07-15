# new game api
## description
Read [types api](game-types) first.
You should get game token in response.
You can use this token as tag to subscribe to [websocket](websocket).
Or you can get [game info](game-info) manually.

## api
### send new game request
**url:** /v1/game/new

**method:** POST

**arguments:**
- type (default="no limit")
- limit (required if type in ("slow", "fast"))

**response:**
```json
{
  "game": "bbaq4hi9s6",
  "rc": true
}
```

### get list of waited game requests
it hides your own requests if you are logged in

**method:** GET

**response:**
```json
{
  "games": [
    {
      "date_created": "2017-07-08T09:50:44.111264",
      "id": 7,
      "limit": 259200,
      "type": "slow",
      "user": null
    }
  ],
  "rc": true
}
```
Use **id** to accept game

### accept the game
**url:** /v1/game/new/{gameID}

**method:** POST

**response:**
```json
{
  "game": "bbaq4hi9s6",
  "started_at": "2015-01-29 23:01:43",
  "ended_at": null,
  "board": {
    "e6": {},
    "e7": {},
    "e8": {
        "kind": "king",
        "position": "e8",
        "color": "black",
        "moves": ["d7", "f7", "f8", "d8", "e7"]
    }
  },
  "time_left": 600,
  "enemy_time_left": 600,
  "next_turn": "white",
  "rc": true
}
```
