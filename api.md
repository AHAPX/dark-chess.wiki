# API

any response has 'rc' element, for examples:
```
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
all failure request has 'error' element with description of fail

## applications

### main
- [welcome](main-welcome.md)

### auth
- [registration](auth-register.md)
- [verification](auth-verification.md)
- [login](auth-login.md)
- [logout](auth-logout.md)
 
### game
- [types](game-types.md)
- [new game](game-new.md)
- [game info](game-info.md)
- [do move](game-move.md)
- [draw](game-draw.md)
- [resign](game-resign.md)
- [moves list](game-moves.md)