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

## /api/contact

POST

Creates a new contact in the database for the user corresponding to the given login token.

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

## /api/contact/\<id\>

DELETE

Deletes a contact with the given _id_.

**Expects** a json body containing the session token.

```json
{
  "token": "eyJhbGc...5CSpyHI"
}
```

**Returns** 200 OK on successful deletion.

**Returns** 401 Unauthorized if the login token is malformed or expired.

**Returns** 404 Not Found if no contact exists with the given _id_ for the logged in user.

## /api/contact/\<id\>

PUT

Updates a contact with given _id_.

**Expects** a json body containing the contact's updated details.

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

**Returns** 200 OK on successful update.

**Returns** 401 Unauthorized if the login token is malformed or expired.

**Returns** 404 Not Found if no contact exists with the given _id_ for the logged in user.