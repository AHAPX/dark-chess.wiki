# game types api 
## description
Read [about types](data#types-of-games). Use response data to [start new game](game-new)

## api
**url:** /v1/game/types/

**method:** GET

**response:**
```json
{
  "rc": true,
  "types": {
    "fast": {
      "description": "short game, time limit for game",
      "periods": {
        "10m": [
          "10 minutes",
          600
        ],
        "1h": [
          "1 hour",
          3600
        ],
        "1m": [
          "1 minute",
          60
        ],
        "30m": [
          "30 minutes",
          1800
        ],
        "3h": [
          "3 hours",
          10800
        ],
        "5m": [
          "5 minutes",
          300
        ]
      }
    },
    "no limit": {
      "description": "no time limits",
      "periods": {}
    },
    "slow": {
      "description": "long game, time limit for each move, no limit for game",
      "periods": {
        "15d": [
          "15 days",
          1296000
        ],
        "1d": [
          "1 day",
          86400
        ],
        "3d": [
          "3 days",
          259200
        ],
        "7d": [
          "7 days",
          604800
        ]
      }
    }
  }
}
```
