# game invite api
## description
If you'd like to play with your friend, you can create private game and send your game token to your friend.

## api
### create new private game
**url:** /v1/game/invite

**method:** POST

**arguments:**
- type (default="no limit")
- limit (required if type in ("slow", "fast")) 

**response:**
```json
{
  "game": "bbaq4hi9s6",
  "invite": "dfasj4wyew",
  "rc": true
}
```

### accept invitation
**url:** /v1/game/invite/\<token\>

**method:** GET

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
