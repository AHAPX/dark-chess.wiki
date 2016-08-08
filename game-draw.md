# game draw api
## description
Players can finish game by draw. For that both of them must [accept draw](#request-and-accept).
Player can cancel his request of draw if he [refuse draw](#refuse).

## cases
- player1 accepts, player2 accepts - **game is over**
- player1 accepts, player2 refuses, player2 accepts - **game is not over**
- player1 accepts, player1 refuses, player2 accepts - **game is not over**


## api
### request and accept
**url:** /v1/game/\<token\>/draw/accept

**method:** GET

**response:**
```json
{
  "rc": true
}
```
or
```json
{
  "message": "game over",
  "rc": true
}
```

### refuse
**url:** /v1/game/\<token\>/draw/refuse

**method:** GET

**response:**
```json
{
  "rc": true
}
```
