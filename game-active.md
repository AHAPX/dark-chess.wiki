# active games api
## description
If you started game when you were authenticated, you can get list of you active games.

## api
**url:** /v1/game/active

**method:** GET

**response:**
```json
{
  "games": ["bbaqj9v1fn", "s3na7dls7a"],
  "rc": true,
}
```

You can get [games info](game-info) using responsed tokens.
