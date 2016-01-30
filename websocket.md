# websocket

dark-chess has owned websocket service, which can be used to get game events immidiately.

## connect
Send "ping" to websocket and you will receive "pong" in answer if connection is fine

## subscribe
When you established connection to websocket you should subscribe events using game token as tag, i.e.
```json
{
  "tags": ["fd5hs2g7zg"]
}
```

After that you will receive [game events](#examples-of-events). Event is JSON data with attributes:
- message - dictionary with data or text of event
- [signal](#signals)

## signals

|  code  |           event         |
|:------:|-------------------------|
| 0x0000 | unknown                 |
| 0x0001 | game started            |
| 0x0002 | opponent did move       |
| 0x0010 | game over by any reason |
| 0x0011 | you won                 |
| 0x0012 | you lost                |
| 0x0013 | draw                    |
| 0x0021 | draw request            |

## examples of events
### start game
message has the same format as [game info](game-info)

```json
{
  "message": {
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
    "next_turn": "white"
  },
  "signal": 1,
}
```

## opponent's move
message has the same format as [game info](game-info) with extra fields:
- number
- move

```json
{
  "message": {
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
    "enemy_time_left": 590,
    "next_turn": "black",
    "number": 1,
    "move": "e2-e4",
  },
  "signal": 1,
}
```

## winning
```json
{
  "message": "you win",
  "signal": 17
}
```
or
```json
{
  "message": "you win by time",
  "signal": 17
}
```

## losing
```json
{
  "message": "you lose",
  "signal": 18
}
```
or
```json
{
  "message": "you lose by time",
  "signal": 18
}
```

## draw
```json
{
  "message": "game over",
  "signal": 19
}
```

## draw request
```json
{
  "message": "opponent offered draw",
  "signal": 33
}
```
