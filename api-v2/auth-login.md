# login api
## description
Response has cookie with auth token for browsers, but you can use auth token from response as url or json parameter, for example: `/game/new?auth=4c3b84b24b04430ead628f1608e79da9`. Even if cookie auth token exists token in url or json parameter will be in priority.

## api
**url:** /v2/auth/login/

### check if user logged in

**method:** GET

**response:**
```json
{
    "username": "user1",
}
```
or http error 401

### try to login

**method:** POST

**arguments:**
- username (required)
- password (required)

**response:**
```json
{
  "auth": "4c3b84b24b04430ead628f1608e79da9",
}
```
