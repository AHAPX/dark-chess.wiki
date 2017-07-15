# game moves list api
## description
Response has array of moves, each move format is like "Ke1-e2", short castling is "0-0", long castling is "0-0-0".

## api
**url:** /v1/game/\<token\>/moves

**method:** GET

**response:**
```json
{
  "moves": [
    "e2-e4",
    "e7-e5",
    "Ng1-f3",
    "Bf8-c5"
  ],
  "rc": true
}
```
