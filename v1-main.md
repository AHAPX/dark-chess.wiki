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
- [registration](v1-auth-register)
- [verification](v1-auth-verification)
- [recovery password](v1-auth-recover)
- [login](v1-auth-login)
- [logout](v1-auth-logout)
 
### game
- [types](v1-game-types)
- [new game](v1-game-new)
- [private game](v1-game-invite)
- [game info](v1-game-info)
- [do move](v1-game-move)
- [draw](v1-game-draw)
- [resign](v1-game-resign)
- [moves list](v1-game-moves)
- [games](v1-game-games)

### chat
- [messages](v1-chat-messages)
