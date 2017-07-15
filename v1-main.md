# API

Any response has 'rc' element, for examples:
```json
# success
{
    "rc": true,
    "message": "welcome to dark-chess"
}

# failure
{
    "rc": false,
    "error": "wrong move"
}
```
All failure request has 'error' element with description of fail.

- [game constants](data)
- [websocket api](websocket)

## applications

### main
- [welcome](v1-main-welcome)

### auth
- [registration](auth-register)
- [verification](auth-verification)
- [recovery password](auth-recover)
- [login](auth-login)
- [logout](auth-logout)
 
### game
- [types](game-types)
- [new game](game-new)
- [private game](game-invite)
- [game info](game-info)
- [do move](game-move)
- [draw](game-draw)
- [resign](game-resign)
- [moves list](game-moves)
- [games](game-games)

### chat
- [messages](chat-messages)
