# active games api
## description
If you started game when you were authenticated, you can get list of you active games.

## api
**url:** /v2/game/active/

**method:** GET

**response:**
```json
{
  "games": ["bbaqj9v2fn", "s3na7dls7a"]
}
```

You can get [games info](game-info) using responsed tokens.
