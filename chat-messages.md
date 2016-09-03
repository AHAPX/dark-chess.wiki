# chat messages
## description
Chat is useful for user who wants to find an opponent right on the website.

## api
**url:** /v1/chat/messages

### add new message

**method:** POST

**arguments:**
- text (required, no more than 100 symbols)

**response:**
```json
{
  "message": {
      "created_at": "2016-09-03T13:48:23.800763",
      "text": "hi there",
      "user": "alice"
  },
  "rc": true
}
```

### get messages

**method:** GET

**arguments:**
- limit - count of messages
- offset - skip offset count messages

**response:**
```json
{
  "messages": [
    {
      "created_at": "2016-09-03T13:48:23.800763",
      "text": "hi, alice",
      "user": "bob"
    },
    {
      "created_at": "2016-09-03T13:43:37.489549",
      "text": "hi there",
      "user": "alice"
    }
  ],
  "rc": true
}
```