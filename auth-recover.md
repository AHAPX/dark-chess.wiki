# recovery password api
## description
If you registered with email you can reset your password.

## api
### get reset token
**url:** /v1/auth/reset/

**method:** POST

**arguments:**
- email (required) 

**response:**
```json
  "rc": true
```
You will receive email with secret token.

### set new password
**url:** /v1/auth/recover/\<token\>

**method:** POST

**arguments:**
- password (required)

**response:**
```json
  "rc": true
```
