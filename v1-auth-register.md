# registration api
## description
Registration is not required for playing, but registration gives you possibility to watch your old games and many another things in future.
If you sent valid email, you will get mail for [verification](auth-verification) your email address.
After registration you should [login](auth-login)

## api
**url:** /v1/auth/register

**method:** POST

**arguments:**
- username (required, no less than 4 symbols)
- password (required, no less than 8 symbols)
- email

**response:**
```json
{
  "message": "registration successful",
  "rc": true
}
```
