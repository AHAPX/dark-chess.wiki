# verification api

## description:

Verification is required to confirm your email address. This feature is for future, not usable for a while. You may request verification email not often than once in 10 minutes (`config.VERIFICATION_PERIOD`).

## api
### request verification email
**url:** /auth/verification/

**method:** GET

**response:**
```
{
  "rc": true
}
```

### confirm verification
**url:** /auth/verification/\<token\>

**method:** GET

**response:**
```
{
  "rc": true
}
```
or
```
{
  "error": "token not found",
  "rc": false
}
```