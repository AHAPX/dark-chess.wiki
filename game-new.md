# new game api
## description
Read [types api](game-types) first. If you got response like in first example, you have to wait when someone starts new game with the same type and the same time limit or any limits. You should use game token as tag to subscribe to [websocket](websocket)
server events. Or you can get [game info](game-info) manually.

## api
**url:** /game/new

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
or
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
