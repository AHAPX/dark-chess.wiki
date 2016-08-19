# game move api
## description
Format of move argument must be like "e2-e4". If you want to do castling, you should send "e1-g1", but no "0-0".
Successful response has the same format with [game info](game-info)

## api
**url:** /v1/game/\<token\>/move

**method:** POST

**arguments:**
- move (required, i.e. "e2-e4")

**response:**
```json
{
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
