# API

Every response can have http status codes:

- 200 request success, return data in json format
- 400 bad request, returns text of error
- 401 you have to be logged in to commit action
- 403 actoin is forbidden
- 404 object not found
- 500 critical server error

> **please raise issue if you get 500 code**

Read [game constants](data) page first

## applications

### main
- [welcome](v2-main-welcome)

### auth
- [registration](v2-auth-register)
- [verification](v2-auth-verification)
- [recovery password](v2-auth-recover)
- [login](v2-auth-login)
- [logout](v2-auth-logout)
 
### game
- [types](v2-game-types)
- [new game](v2-game-new)
- [private game](v2-game-invite)
- [game info](v2-game-info)
- [moves](v2-game-moves)
- [draw](v2-game-draw)
- [resign](v2-game-resign)
- [games](v2-game-games)

### chat
- [messages](v2-chat-messages)
