# verification api
## description
Verification is required to confirm your email address after [registration](auth-register). This feature is for future, not usable for a while. You may request verification email not often than once in 10 minutes (`config.VERIFICATION_PERIOD`).

## api
### request verification email
**url:** /v1/auth/verification/

**method:** GET

**response:**
```json
{
  "rc": true
}
```
You will receive email with secret token.

### confirm verification
**url:** /v1/auth/verification/\<token\>

**method:** GET

**response:**
```json
{
  "rc": true
}
```
