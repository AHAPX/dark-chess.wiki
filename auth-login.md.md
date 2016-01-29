# login api
## description
Response has cookie with auth token for browsers, but you can use auth token from response as url or json parameter, for example: `/game/new?auth=4c3b84b24b04430ead628f1608e79da9`. Even if cookie auth token exists token in url or json parameter will be in priority.

## api
### request verification email
**url:** /auth/login/

**method:** POST

**arguments:**
- username (required)
- password (required)

**response:**
```
{
  "auth": "4c3b84b24b04430ead628f1608e79da9",
  "rc": true
}
```
