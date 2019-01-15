## /login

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