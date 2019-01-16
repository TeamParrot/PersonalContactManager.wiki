## /api/login

POST

**Expects** a json body containing the login credentials.

```json
{
  "username": "leinecker01",
  "password": "foobar"
}
```

**Returns** a json body which contains the login token.

```json
{
  "token": "eyJhbGc...5CSpyHI"
}
```

## /api/add

POST

**Expects** a json body containing a single new contact for the logged in user.

```json
{
  "token": "eyJhbGc...5CSpyHI",
  "contact": {
    "firstname": "bob",
    "lastname": "dole",
    "phonenumber": "4075559999",
    "address": "123 fake st"
  }
}