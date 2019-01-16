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
```

**Returns** a json body containing the _id_ of the created contact.

```json
{
  "id": "1j4Fqp"
}
```

## /api/delete

POST

**Expects** a json body containing the _id_ of a contact to delete.

```json
{
  "token": "eyJhbGc...5CSpyHI",
  "id": "1j4Fqp"
}
```

**Returns** ok status code on successful deletion.

**Errors** otherwise.

## /api/update

POST

**Expects** a json body containing the _id_ of a contact to update and the updated details.

```json
{
  "token": "eyJhbGc...5CSpyHI",
  "id": "1j4Fqp",
  "contact": {
    "firstname": "bob",
    "lastname": "dole",
    "phonenumber": "4075559999",
    "address": "123 fake st"
  }
}
```

**Returns** ok status code on successful update.

**Errors** otherwise.