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
- [moves](game-moves)
- [draw](game-draw)
- [resign](game-resign)
- [games](game-games)

### chat
- [messages](chat-messages)
