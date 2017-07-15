# game draw api
## description
Players can finish game by draw. For that both of them must [accept draw](#request-and-accept).
Player can cancel his request of draw if he [refuse draw](#refuse).

## cases
- player1 accepts, player2 accepts - **game is over**
- player1 accepts, player2 refuses, player2 accepts - **game is not over**
- player1 accepts, player1 refuses, player2 accepts - **game is not over**


## api
**url:** /v2/game/\<token\>/draw/

### request and accept

**method:** POST

### refuse

**method:** DELETE
