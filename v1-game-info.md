# game info api
## description
When you [started game](game-new), you can request game status using game token. Response consists:
- board - dictionary of visible cells. cell is empty if it equals {}, otherwise is has [description of figure](data#figures) and list of killed figures in cuts
- started_at - datetime of started game
- ended_at - datetime of ended game, null if game is not ended
- time_left - how many seconds you have for game or move
- enemy_left - how many seconds your opponent has for game or move
- next_turn - who must do move next ("white" or "black")

Not ended game is invisible for everyone except players.


## api
**url:** /v1/game/\<token\>/info

**method:** GET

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
    },
    "cuts": [{"color": "white", "kind": "pawn"}],
  },
  "time_left": 600,
  "enemy_time_left": 600,
  "next_turn": "white",
  "rc": true
}
```
